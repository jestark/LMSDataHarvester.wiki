# Configuring Matchers
Moodle log entries do not directly reference sub-activities.  When a Moodle log
entries refers a sub-activity the id number of the sub-activity is placed in the
_info_ field.  The _info_ field in the Moodle log entry is a text field which is
used to store miscellaneous information related to the log entry.  For any given
activity the _SubActivityConverter_ needs to determine if a sub-activity is
being referenced base on the contents of the _action_ or _url_ fields.

The file "Matchers.xml" which is in the resources contains the data used to
determine if a Moodle log entry for a given activity is referencing a
sub-activity.  When it initializes, the _SubActivityConverter_ class loads the
matchers using a validating XML parser.  An XML Schema, stored in "Matchers.xsd"
in the resources is used to validate the matcher configuration.

The matchers file uses the following tag structure:

## subActivityConverter

The **subActivityConverter** tag functions as the root tag, enclosing the
contents of the matchers file.  It contains one of more **matchers** blocks.

### matchers
A **matchers** block is a collection of one or more **matcher** blocks for
activity and sub-activity classes within the specified package.

The **matchers** tag contains one optional attribute:

* **package**: The fully qualified name of the package which contains the
  activity and sub-activity classes specified in the following matcher blocks.

#### matcher
A **matcher** block defines the conditions under which a Moodle log entry for
the specified activity class is referencing the specified sub-activity class.  A
**matcher** block consists of zero or more **action** tags followed by zero or
more **url** tags.  When the contents of an **action** or **url** tag match an
_action_ or _url_ field, the Moodle log entry is determined to be referencing
the specified sub-activity.

It is preferred to match Moodle log entries to sub-activities by **action**
rather than by **url**.

The **matcher** tag has two required attributes:

* **activity**: The name of the activity class.  The class specified here must
  be a subclass of _Activity_.
* **subactivity**: The name of the sub-activity class.  The class specified here
  must be a subclass of _SubActivity_.

The name of the package specified in the enclosing **matchers** block will be
prepended to the name of the class, if the class name is unqualified (does not
contain any dots).  With the package names prepended the fully qualified names
of the activity and sub-activity classes would be "**package**.**activity**" and
"**package**.**subactivity**" respectively.

##### action
The **action** tag contains a string that will be compared to the _action_ field
in the Moodle log entry.  The string is tested against the _action_ field using
a equals operation.

##### url
The **url** tag contains a regular expression which must be found in the _url_
field of the Moodle log entry.  The regular expression is tested against the
_url_ using a find operation.
