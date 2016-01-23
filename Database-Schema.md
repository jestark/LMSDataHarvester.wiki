Once the data has been extracted from the moodle database, it needs to be stored in two separate databases.  All of the actual data will be anonymized and stored in the "Course" database.  The user database keeps the information needed to identify a student in the "Course" database.  Since the data stored in the course database comes from sources other than the moodle, the identifying data needs to be kept until all of the data from the various sources involved has been entered into the "Course" database.  Once all of the data for a given student has been entered, the identifying data should be purged from the user database.

# Database Schema Design

![Entity-Relationship Diagram](https://github.com/jestark/LMSDataHarvester/blob/master/doc/ER-Diagram.png)

 1. Complete referential integrity
 1. Fully normalized
 1. Self-documenting
 1. Independent of any applications used to operate on the database
 1. Able to handle changes gracefully

# Database Element Naming Conventions 

The initial schema for the course database includes 35 tables.  Ten of these tables contain core elements and the remaining 25 tables contain activity data and log references.  With a large number of tables a few naming conventions are required to make sure that the table and field names are readable, and to make sure that a user can find the relevant table in a listing.  Since table and field names in relational databases are not case sensitive, the naming convention must be able to work will names that are lower case only.

## Fields

Most field names should be a single word that describes the contents of the field.  In cases where multiple words are required, the words must be separated by a single underscore.  Field names should be chosen to be consistent with the names of similar fields in other (pre-existing) tables.  Identifier fields should be named "id" and foreign key fields should be named "\<table name\>_id."  In cases where the referenced table has a multi-word name, the <table name> component of the field name should be shortened to the last word of the name of the referenced table.  A few examples are:

 * **An identifier field for a table:** id
 * **A foreign key to the "activity" table:** activity_id
 * **A foreign key to the "activity_instance": table:** instance_id
 * **A foreign key to the "activity_moodle_book" table:** book_id

## Tables

Table names should follow the same convention as field names:  either one word describing the table, are multiple words separated by underscores.  However, given the large number of tables, the names need to be chosen in such a way that they group related tables together.  Since the tables in the database divide into four groups, each group name (activity, course, enrolment, and log) should be used to prefix the table name.  For example:

 * activity
 * activity_instance

### Activity data tables

Most of the tables in the database are the activity data tables.  These tables should follow the following naming convention:
 * activity_\<source\>_\<activity name\>
where <source> of the source of the data (ie. moodle), and \<activity name\> is the name of the activity.  The value chosen for \<source\> must match the corresponding value in the Activity_Source table and the value chosen for \<activity name\> must match the corresponding entry in the Activity table.

For activities which have a primary table and one or more child-tables, the primary table should follow the convention outlined above, which child-tables are named as follows:
 * activity\_\<source\>\_\<activity name\>\_\<child-table name\>
where \<source\> and \<activity name\> are the same are for the primary table and \<child-table name\> identifies the contents of the table.  A few examples are:

 * **A primary table:** activity\_moodle\_forum
 * **A child-table:** activity\_moodle\_forum\_post

### Log reference tables

All of the activity child-tables will need a corresponding log reference table.  It should be named as follows:

 * log\_\<source\>\_\<activity_name\>\_\<child-table name\>

where \<source\>, \<activity name\>, and \<child-table name\> match the corresponding elements of the child-table.  For example:

 * log_moodle_forum_post

# User Database

Information that identifies a particular participant in a course is stored in the user database.  In the Entity-Relationship diagram the entity sets which are stored in the user database are highlighted in red.  To protect the privacy of the students enrolled in the course, the user identifying information is kept in a separate database.  The tables mapping the user-identifying information to the enrolment are designed to ensure that there is no dependency between the user information and the enrolment.  Once all of the data for a particular course has been loaded into the course database, the user identifying information can be safely purged.

## User
Identifying student information.

**Field**   | **Type** | **Description**
----------- | -------- | --------------------
ID          | Integer  | Auto-incrementing Primary Key
Username    | Char[8]  | Student's Login ID
First_Name  | String   | Student's Given (First) name
Last_Name   | String   | Student's surname

## User_Enrolment
Mappings between the identifying student information and the anonymized enrolment information in the public database.  Enrolment ID is a pseudo Foreign Key since it is not possible to specify foreign key constraints across databases.

**Field**    | **Type** | **Description**
------------ | -------- | ---------------
User_ID      | Integer  | Foreign Key to the ID field of the users table
Enrolment_ID | Integer  | "Foreign Key" to the ID field of the enrolment table

# Course Database
## Core Tables
### Course
Information on the course offerings.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Auto-incrementing Primary Key
Name      | String   | Name of the course
Semester  | ENUM     | Semester in which the course was offered (F, S, W)
Year      | Integer  | Year in which the course was offered

**Note:** __Semester__ is implemented as an ENUM type with the values ('WINTER', 'SPRING', 'FALL'). 

### Activity
All of the components that can make up a course.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Auto-incrementing Primary Key
Source_ID | Integer  | Foreign key to the ID field of the Activity_Source table
Name      | String   | Name of the item (i.e. the corresponding moodle module)

**Note:** For data coming from moodle the Activity name must match the moodle module name.

### Activity_Source
The list of sources for activity data.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Auto-incrementing Primary Key
Name      | String   | The name of the source of the activity data

### Activity_Action
The list of actions that can be performed, with the corresponding module.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Auto-incrementing Primary Key
Name      | String   | Name of the action (corresponding to the moodle log)

### Activity_Action_Map
Relationship table for the many-to-many mapping between Activity and Activity_Action

**Field**   | **Type** | **Description**
----------- | -------- | ---------------
Activity_ID | Integer  | Foreign Key to the ID field of the Activity table
Action_ID   | Integer  | Foreign Key to the ID field of the Activity_Action table

**Note:** As a relationship table, both Activity_ID and Action_ID will form a composite primary key

### Activity_Instance
All of the components of a particular course.

**Field**   | **Type** | **Description**
----------- | -------- | ---------------
ID          | Integer  | Auto-Incrementing Primary Key
Course_ID   | Integer  | Foreign Key to the ID field of the Course table
Instance_ID | Integer  | Foreign Key to the ID field of the Activity_Instance table
Stealth     | Boolean  | Is this activity on that was added automatically by moodle

Most of the components will have additional information stored in the relevant activity data table.  A few components (usually moodle internal components), will not have extra data.  In most cases these extra components will be flagged as __stealth__.

### Enrolment
The list of participants in a course.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Random integer value, Primary Key
Course_ID | Integer  | Foreign Key to the ID field of the Course table
Role_ID   | Integer  | Foreign Key to the ID field of the Enrolment_Role table
Usable    | Boolean  | Indicator if the student has given permission to use their data

**Note:** The ID field of the enrolment table must be randomly generated with a large range in order to obscure the identity of the participant represented by the enrolment.

### Enrolment_Role
The list of roles that a participant can have in a course.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Auto-incrementing Primary Key
Name      | String   | Name of the Role (instructor, TA, Student, etc.)

### Enrolment_Activity_Grade
Grades recorded for individual activities completed by each student.

**Field**    | **Type** | **Description**
------------ | -------- | ---------------
Enrolment_ID | Integer  | Foreign Key to the ID field of the Enrolment table
Instance_ID  | Integer  | Foreign Key to the ID field of the Activity_Instance table
Grade        | Integer  | The students grade for the item

**Note:** The enrolment id and the instance id form a composite primary key for this table.

### Enrolment_Final_Grade
Final grades for all of the students in each of the courses.

**Field**    | **Type** | **Description**
------------ | -------- | ---------------
Enrolment_ID | Integer  | Foreign Key to the ID field of the Enrolments table
Grade        | Integer  | The student's final grade in the course

### Log
All actions recorded for a particular participant and an instance of an activity.

**Field**    | **Type** | **Description**
------------ | -------- | ---------------
ID           | Integer  | Auto-incrementing Primary Key
Enrolment_ID | Integer  | Foreign Key to the ID field of the Enrolment table
Instance_ID  | Integer  | Foreign Key to the ID field of the Activity_Instance table
Action_ID    | Integer  | Foreign Key to the ID field of the Activity_Action table
Time         | Time     | Time (including the date) at which the action was performed

### Log_IP
The IP address associated with a log entry (where relevant).

**Field** | **Type** | **Description**
--------- | -------- | ---------------
Log_ID    | Integer  | Foreign Key to the ID field of the Log table (Primary Key)
IPAddress | String   | IP address from the moodle log for the action

## Activity Data Tables

Data specific to a particular instance of a given activity within a course is stored in the activity data tables.  In the Entity-Relationship diagram the activity data tables are represented in blue.  The individual tables, by default, all have the same structure:  A foreign key to the Activity Instance table and a text field for the name of the entry.  Since the activity data table is dependent on the activity instance, and has a one-to-one relationship with the activity instance, the foreign key to the activity instance table serves as the primary key for the activity data tables.  For simplicity, template tables are used to represent the activity data and sub-activity data tables in the Entity-Relationship diagram.

Some of the activities will have sub-activity data associated with the activity data.  For the activities that have sub-activities, the activity data tables are the same as for activities that do not have sub-activities.  Separate tables which are dependant on the activity data tables are used to store the data for the sub-activities, as shown by the dashed blue entity sets in the Entity-Relationship diagram.  The sub-activity tables are structured like the activity data tables.  They have a foreign key to the activity relevant activity data table, and a text field to store the name of the entry, but they also have an id field that acts as a discriminator since the sub-activity tables have a many-to-one relationship with the activity data tables.

By default, the activity data tables and the sub-activity data tables only store the name of the activity.  The name of the activity is the minimum amount for activity data which is required for the user to be able to discriminate between multiple instances of a given activity in the same course.  It is expected that additional activities will be added to the database, and some of the activity data tables will eventually be expanded to include additional information.  Storing the data for each activity or sub-activity in its own table allows for any of the activity data tables to be expanded to contain additional information without affecting the rest of the database.

### Activity_Moodle_Assign
Data from the moodle assign module.

**Field**   | **Type** | **Description**
----------- | -------- | ---------------
Instance_ID | Integer  | Foreign Key to the ID field of the Activity_Instance table (Primary Key)
Name        | String   | Name of the Assignment

### Activity_Moodle_Book
Data from the moodle book module.

**Field**   | **Type** | **Description**
----------- | -------- | ---------------
Instance_ID | Integer  | Foreign Key to the ID field of the Activity_Instance table (Primary Key)
Name        | String   | Name of the Book

#### Activity_Moodle_Book_Chapter
Data for chapters in the moodle book module.

**Field** | **Type** | **Description**
--------- | -------- | ---------------
ID        | Integer  | Auto-incrementing Discriminator (Primary Key)
Book_ID   | Integer  | Foreign Key to the ID field of the Activity_Moodle_Book table
Title     | String   | Title of the chapter

**Note:** To simplify the implementation of the sub-activity data tables the ID field is specified as the primary key, rather than as discriminator coupled with the instance ID to form a composite primary key.  Since PostgreSQL (and some other databases) have facilities to generate table unique primary keys, it is simpler to use that facility for the ID field rather than using ID field as a true discriminator (which would involve keeping a new count for each instance).