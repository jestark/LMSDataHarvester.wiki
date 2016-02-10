Synchronization is the process of deep copying an element between two domain
models.  The synchronization process occurs in two stages:  adding elements to
the synchronizer, and copying the elements to be synchronized into the
destination domain model.  When an element is added to the synchronizer, all of
its relationships are recursively processed to add the associated elements to
the synchronizer.  For the second stage, the elements in the synchronizer are
sorted then copied into the destination domain model.  This wiki page discusses
the details of the sorting algorithm, and some of the performance considerations
for the copy operation.

#Sorting elements
The *Element* class implements the *Comparable* interface and is responsible for
sorting its instances.  Element instances of the same type are sorted based upon
their instance data, while elements of different types are sorted based upon
inter-class dependencies.  For elements of the same type, the table below shows
the fields which are used to sort the instances, in the order in which they are
applied to the sort.  Where a relationship is used as a sort criteria, the name
of the class is specified.

Class             | Sorted by
----------------- | -------------
Action            | name
Activity          | ActivityRTeference
ActivityReference | id
ActivitySource    | name
ActivityType      | ActivitySource, name
Course            | year, Semester, name
Enrolment         | id
Grade             | Enrolement, ActivityReference
LogEntry          | id
LogReference      | LogEntry
Network           | name
Role              | name
SubActivity       | id
User              | last name, first name, username

Elements of different types need to be sorted based upon their dependencies.
All instances of a given element class must sort ahead of all of the instances
of any element classes for which it is a dependency.  The comparisons used in
the sort must work when there is no direct relationship between the classes
which are being compared.  Otherwise, a class could potentially interfere with
the dependency sort of another unrelated class.  To produce the correct result,
each comparison needs to consider the entire dependency graph.

The relationships between all of the element classes can be viewed as a directed
acyclic graph of the dependencies, as shown in the diagram below.  Each
relationship has an independent side and a dependent side.  In the case where
both elements would be independent, one of the elements is arbitrarily chosen to
be the dependent element.  The dependent element is responsible for creating
the relationship between the two elements.

![Dependency Graph](https://github.com/jestark/LMSDataHarvester/blob/master/doc/Dependency%20Graph.png)

A level ordering of the dependency graph is used to determine the sort order of
the element classes.  Within a level, the classes are sorted by name.  Since the
dependencies are static, the level of a given element class is determined when
that element class is initialized.  The initializers for the element classes are
designed to ensure that a given element class is initialized after all of its
dependencies have been fully initialized.  To determine the level of a given
element class in the dependency graph, the initializer adds one to the level of
its highest dependency.

#Synchronization performance
The process of synchronization exposes a significant performance issue with the
Java Persistence API.  All of the elements which have been loaded into memory
from a given database are stored in the persistence context for the associated
JPA entity-manager.  Query performance is directly affected by the number of
element instances in the persistence context.  With a larger persistence context
queries take longer to execute.  The query performance appears to have
polynomial time complexity relative to the number of elements in the persistence
context.  For a large dataset (about a million elements) synchronization would
take at least a week to complete.

To address the JPA query performance issue, the recommended approach is to break
large operations into a series of small batches, with batch being executed by a
new instance of the JPA entity-manager.  Due to the interconnected nature of the
domain model and the need to track the associations between elements in the
source and destination domain models, the recommended approach is not feasible.
The following sections discuss the strategies used address the JPA performance
issues, including reducing the number of queries sent to JPA, and pruning the
persistence context.

##Reducing the number of Queries
During the synchronization process an element instance may be encountered
multiple times.  The first time that an element instance from the source domain
model is encountered is when it is to be added to the destination domain model.
On this first encounter the builder must resolve the element instance to
determine if a corresponding element instance already exists in the destination
domain model.  If there is no corresponding element instance in the destination
domain model, then a new instance will be created.  Subsequent encounters occur
when another element instance references the first element instance as a
dependency.  To maintain the integrity of the destination domain model the
builder must substitute the corresponding instance in the destination domain
model for the supplied element instance from the source domain model.  The
method used to resolve the element instance in the source domain model to the
corresponding instance in the destination domain model is determined by the
element class.

For most of the element classes, the instances must be unique within the domain
model.  A query can be used to resolve an instance of one of these element
classes across the source and destination domain models.  The remaining element
classes (including: Activity, Enrolment and LogEntry) do not require their
instances to be unique within the domain model.  As a result, there is no query
that can be used to resolve instances across domain models.  Instead, the
association between the element instance in the source domain model and the
instance in the destination domain model must be tracked.  When a non-unique
element instance is first encountered, it is assumed that there is no
pre-existing instance in the destination domain model (see [[Limitations]] for
the details), and a new instance is created.  The JPA query performance issue
only affects the element classes for which the instances must be unique within
the domain model.

To reduce the impact of the JPA query performance, the number of queries issued
for an instance of an element class which is unique within a domain model can be
reduced to one.  When an instance of an element class which must be unique
within the domain model is encountered for the first time during synchronization
the builder must issue a query to determine if an instance already exists in the
database.  An association is created between the instance in the source domain
model and the new, or pre-existing, instance in the destination domain model.
The association is tracked the same way as an association for an element class
for which the instances are not unique within the domain model.  For all future
resolutions of that element instance, the association between the instance and
the corresponding instance in the source domain model is used, removing the need
to issue a query.

##Pruning the persistence context
During synchronization, the persistence context for the destination database is
periodically pruned to reduce its size.  The synchronization process is broken
into a series of batches, with each batch corresponding to a database
transaction.  Once a batch has been processed, the database transaction is
committed and any unneeded element instances are evicted from the persistence
context.  A reference counter is used to determine when an element can be safely
evicted from the persistence context.

Associated with each element instance in the synchronizer is a reference
counter.  When an element is added to the synchronizer the reference counters
associated with all of its dependencies are incremented.  The reference counters
for an elements dependencies are decremented once the element has been added to
the destination domain model.  Once the reference counter for an element reaches
zero, the element is added to an eviction queue.  At the end of the batch, once
the transaction has been committed, the eviction queue is processed.

Two competing goals need to be balanced when choosing the size of the batch.
Keeping the size of the persistence context as small as possible favours smaller
batches and larger batches are favoured for better database I/O performance.
The interconnected nature of the dataset produces a situation where at some
points in the processing there are only a few elements that can be evicted from
the persistence context, while at other points in the processing there are a
very large number of elements which could be evicted.  Due to the interconnected
nature of the dataset, dynamically sized batches provide better performance than
statically sized batches.

The constants *EVICT\_FACTOR* and *EVICT\_MIN* are used th control the size of
each batch.  *EVICT\_FACTOR* is a value between zero and one.  It specifies the
size of the evict queue relative to the estimated size of the persistence
context at which the current batch should end.  *EVICT\_MIN* specifies the
minimum length of the evict queue for which a batch can end.  In situations
where the estimated size of the persistence context is small, *EVICT\_MIN* acts
as the minimum batch size.  Both of these constants have their values hard-coded
into the *Synchronizer*.  The current values yield reasonable performance, but
could probably benefit from some tuning.
