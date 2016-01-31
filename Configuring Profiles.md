# Configuring Profiles
The profile configures the behaviour of the _DomainModel_ and its associated
_DataStore_.  A profile configuration is loaded using a validating XML parser.
The XML is validated against the XML schema stored in "Profile.xsd" in the
resources.

A profile configuration file has the following tag structure:

## profile
The **profile** tag functions as the root tag, enclosing the profile
configuration.  It consists of a **name** tag, an optional **mutable** tag, zero
or more **parameter** tags, followed by one or more **element** tags.

### name
The **name** tag contains the name of the profile and the associated
_DataStore_.  For a JPA based _DataStore_ the name of the profile must match the
name of the JPA unit as defined in persistence.xml for the associated database.

### mutable
The **mutable** tag is a boolean value which determines if the associated
_DataStore_ is writable.  If the value for the mutable tag is **false** then any
attempt to get a transaction, or builder on the associated _DataStore_ will
cause the program to abort with an _IllegalStateException_.  If it is not
specified, then the mutable flag is assumed to be **false**.

### parameter
Parameters for the JPA based _DataStore_ are specified by the **parameter** tag.
While **parameter** tags are intended to be used for providing the database
connection details, any parameter recognized by the JPA implementation can be
specified.  All of the parameters will be passed to the JPA
_EntityManagerFactory_ when it is created.

The **parameter** tag has one required attribute:

* **name**: The name of the parameter.

### element
An **element** block defines the default configuration of the _DataStore_ with
respect to the specified _Element_ class.  The **element** block consists of an
options **generator** tag followed by an optional **implementation** tag.

The **element** tag has one required attribute:

* **class**: The fully qualified name of the element class.  The specified class
  must be a subclass of _Element_.

#### generator
The **generator** tag contains the fully qualified name of the _IdGenerator_
implementation class to be used for the element class specified in the enclosing
**element** tag.  _IdGenerator_ implementations contain the algorithm used to
determine the id number for a new element instance, prior to inserting it into
the _DataStore_.  All of the _IdGenerator_ implementation are contained in the
_ca.uoguelph.socs.icc.edm.domain.datastore.idgenerator_ package.  The
_IdGenerator_ implementations are listed in the following table.

Class                 | Description
--------------------- | -----------
NullIdGenerator       | Assigns the value null to the id number
RandomIdGenerator     | Assigns a unique, 40 bit random value to the id number
SequentialIdGenerator | Assigns a monotonically increasing sequential id number

The _NullIdGenerator_ is intended to be used in cases where the database (or JPA
implementation) will be assigning the id number.  Using the _NullIdGenerator_ in
other situations will result in data loss or corruption.

Within the profile, the _IdGenerator_ specifications are organized
hierarchically.  An _IdGenerator_ implementation must be specified for the class
_Element_, as that implementation acts as the default.  Specifying an
_IdGenerator_ implementation for any other element class acts to override the
default _IdGenenerator_ for that class and its subclasses.  One instance of the
specified is shared among all of the subclasses of the element class specified
in the enclosing **element** tag.

#### implementation
The **implementation** tag contains the fully qualified name of the default
implementation class for the element.  As the default implementation, the class
specified here must be a subclass of the class specified in the enclosing
**element** tag.  For most of the _Element_ interface classes the default
implementation class is used when executing queries and creating new instances
of the element.  The classes: _Element_, _Activity_, _SubActivity_, and
_LogReference_ are exceptions and should not have default implementations
specified.  Since it is the root class, _Element_ does not have a reasonable
default implementation.  _Activity_, _SubActivity_, and _LogReference_ have
their implementations determined by the value of the associated _ActivityType_,
_Activity_ and _SubActivity_ respectively.
