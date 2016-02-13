This wiki page discusses the details of the inputs for the LMSDataHarvester.
The input data discussed here includes the format of the main configuration file
and the CSV files containing the registration data.

#Harvester Configuration format
The Harvester configuration specifies the locations of the programs inputs and
outputs, along with the course to process.  A harvester configuration is loaded
using a validating XML parser.  An XML schema stored in "Harvester.xsd" in the
resources is used to validate the XML.

##harvester
The **harvester** tag functions as the root tag, enclosing the harvester
configuration.  It consists of exactly three **datastore** tags, one of each
type, followed by a **course** block.

###datastore
The **datastore** tag contains a URI pointing to the
[[profile configuration|Configuring Profiles]] for the specified data-store.
There are three types of data-stores for which a profile must be specified:

* *input*:  The data-store from which the course data is loaded
* *output*:  The data-store to which the processed course data is written
* *scratch*:  An data-store used to hold a working copy of the data during
  conversion

The **datastore** tag has one required attribute:

* **type**: The type of the data-store

###course
A **course** block specifies the course in the input database to process.  It
contains zero or more **registration** tags, listing the registrations to be
associated with the course.  Multiple **registration** tags can exist for a
role, as registrations are processed cumulatively.

The **course** tag has one required attribute:

* **id**:  The database identifier of the course to process.

####registration
A **registration** tag contains a URI pointing to a registration file that is to
be loaded and associated with the course using the specified role.  The format
of the registration file is documented in the section below.

The **registration** tag has one required attribute:

* **role**: The name of the role to be associated with the registrations

#Registration Data format
All of the registrations are contained in a CSV file.  The CSV file is formatted
in the excel CSV dialect, with the following fields: username, final grade, and
consent.  For each record the fields are expected to occur in the order in which
they have been listed.  Of the three fields, only the username is required.  The
other fields may be either null, or missing.  However, if the consent field is
to be specified then the final grade field must also be present.

The username field is used to make the association between the registration and
the user in the Moodle database.  As such, the username specified in the
registration must match the username in the Moodle database exactly.  Any
registrations which are specified in the CSV file for which there are no
associated users in the Moodle database are silently ignored.  If a user exists
in a course but there is no registration then an enrolment is created for the
user in the destination database with a role of "UNKNOWN" with a null final
grade and consent set to false.

The final grade field is an integer value between 0 and 100.  It may be
specified as a floating point value.  In that case the value specified will be
rounded up to the next integer.  A null value for the final grade may be
specified using the string "#N/A" (without the quotes).  An
IllegalStateException with be thrown, terminating the program, if the value of
the final grade is is outside of the range [0, 100].

The consent field is a boolean value which indicates of the student has agreed
to allow their data to be used for research.  A value of "yes" (without the
quotes) indicates that the student has given consent.  Any other value indicates
that the student has not given consent.  If the consent field is missing then it
will default to false.

The following is an example of a valid registration file with all of the fields
specified:

```
    student1,#N/A,#N/A
    student2,#N/A,yes
    student3,80.0,#N/A
    student4,80.0,yes
```
