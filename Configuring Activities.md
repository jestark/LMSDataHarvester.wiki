# Adding a simple activity

1. Create the _Activity_ implementation class
1. Create a table to the destination database to hold the activity data
1. Create JPA a mapping between the class and the database table

## Creating the activity class

```xml
    <activity name="Assign" type="assign"/>
```

## Updating the database schema

```sql
    create table if not exists activity_moodle_assign (
        id bigint primary key references activity (id) on delete restrict on update cascade,
        name text not null
    );
```

## Updating the JPA mapping

```xml
	<entity name="Assign" class="Assign" metadata-complete="true">
		<table name="activity_moodle_assign"/>
		<attributes>
			<basic name="name">
				<column name="name"/>
			</basic>
			<transient name="id"/>
			<transient name="grades"/>
			<transient name="subActivities"/>
		</attributes>
	</entity>
```

# Adding a simple activity with sub-activities

1. Create the _Activity_, _SubActivity_, and _LogReference_ implementation
   classes
1. Create tables in the destination database to hold the activity, and
   sub-activity data, as well as the relationship table between the log and
   sub-activity
1. Create JPA mappings for the _Activity_, _SubActivity_ and _LogReference_
1. Update the Matcher configuration

## Creating the activity and sub-activity classes

```xml
    <activity name="Book" type="book">
        <subactivity name="BookChapter">
            <log name="BookChapterLog"/>
        </subactivity>
    </activity>
```

## Updating the database schema

```sql
    create table if not exists activity_moodle_book (
        id bigint primary key references activity (id) on delete restrict on update cascade,
        name text not null
    );

    create table if not exists activity_moodle_book_chapter (
        id bigserial primary key,
        book_id bigint not null references activity_moodle_book (id) on delete restrict on update cascade,
        name text not null
    );

    create table if not exists log_moodle_book_chapter (
        log_id bigint primary key references log (id) on delete cascade on update cascade,
        chapter_id bigint references activity_moodle_book_chapter (id) on delete restrict on update cascade
    );
```

## Updating the JPA mappings

```xml
	<entity name="Book" class="Book" metadata-complete="true">
		<table name="activity_moodle_book"/>
		<attributes>
			<basic name="name">
				<column name="name"/>
			</basic>
			<one-to-many name="subActivities" target-entity="BookChapter" mapped-by="parent"/>
			<transient name="id"/>
			<transient name="grades"/>
		</attributes>
	</entity>

	<entity name="BookChapter" class="BookChapter" metadata-complete="true">
		<table name="activity_moodle_book_chapter"/>
		<attributes>
			<id name="id">
				<column name="id" nullable="false" unique="true"/>
				<generated-value strategy="SEQUENCE" generator="activity_moodle_book_chapter_id_seq"/>
				<sequence-generator name="activity_moodle_book_chapter_id_seq" sequence-name="activity_moodle_book_chapter_id_seq" initial-value="1" allocation-size="1"/>
			</id>
			<basic name="name">
				<column name="name"/>
			</basic>
			<many-to-one name="parent" target-entity="Book" optional="false">
				<join-column name="book_id" referenced-column-name="id" nullable="false" updatable="false"/>
			</many-to-one>
			<one-to-many name="references" target-entity="BookChapterLog" mapped-by="subActivity"/>
			<transient name="subActivities"/>
		</attributes>
	</entity>

	<entity name="BookChapterLog" class="BookChapterLog" metadata-complete="true">
		<table name="log_moodle_book_chapter"/>
		<attributes>
			<many-to-one name="subActivity" target-entity="BookChapter">
				<join-column name="chapter_id" nullable="false" referenced-column-name="id"/>
			</many-to-one>
		</attributes>
	</entity>
```

## Updating the Matcher configuration

# extending an activity
