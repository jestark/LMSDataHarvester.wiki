This page lists all of the _Activity_ implementations along with any associated
_SubActivity_ and _LogReference_ implementations.

# Activities
The following table lists the _Activity_ class associated with the specified
activity source and activity type.

Activity Source | Activity Type | Activity class
--------------- | ------------- | --------------
moodle          | assign        | Assign
moodle          | book          | Book
moodle          | checklist     | Checklist
moodle          | choise        | Choice
moodle          | feedback      | Feedback
moodle          | folder        | Folder
moodle          | forum         | Forum
moodle          | label         | Label
moodle          | lesson        | Lesson
moodle          | page          | Page
moodle          | quiz          | Quiz
moodle          | resource      | Resource
moodle          | scheduler     | Scheduler
moodle          | url           | URL
moodle          | wiki          | Wiki
moodle          | workshop      | Workshop

# Sub-activities
For the _Activity_ implementations which have an associated _SubActivity_
implementation, the following table lists the associated _SubActivity_ and
_LogReference_ classes.

Activity class | SubActivity class | LogReference class
-------------- | ----------------- | ------------------
Book           | BookChapter       | BookChapterLog
Forum          | ForumDiscussion   | ForumDiscussionLog
Forum          | ForumPost         | ForumPostLog
Lesson         | LessonPage        | LessonPageLog
Wiki           | WikiPage          | WikiPageLog
Workshop       | WokshopSubmission | WorkshopSubmissionLog

**Note**: ForumPost is a sub-activity of ForumDiscussion

# Actions Mappings
The following table lists the _Activity_ to _SubActivity_ relations which are
mapped based upon the contents of the "action" field of the Moodle log entry.

Activity class | SubActivity class  | Action
-------------- | ------------------ | ------
Book           | BookChapter        | add chapter
Book           | BookChapter        | print chapter
Book           | BookChapter        | update chapter
Book           | BookChapter        | view chapter
Forum          | ForumDiscussion    | add discussion
Forum          | ForumDiscussion    | move discussion
Forum          | ForumDiscussion    | update discussion
Forum          | ForumDiscussion    | view discussion
Forum          | ForumPost          | add post
Forum          | ForumPost          | update post
Forum          | ForumPost          | delete post
Lesson         | LessonPage         | view
Workshop       | WorkshopSubmission | add assessment
Workshop       | WorkshopSubmission | add example
Workshop       | WorkshopSubmission | add example assessment
Workshop       | WorkshopSubmission | add references assessment
Workshop       | WorkshopSubmission | add submission
Workshop       | WorkshopSubmission | update assessment
Workshop       | WorkshopSubmission | update example
Workshop       | WorkshopSubmission | update example assessment
Workshop       | WorkshopSubmission | update submission
Workshop       | WorkshopSubmission | view example
Workshop       | WorkshopSubmission | view submission

# URL Mappings
The following table lists the _Activity_ to _SubActivity_ relations which are
mapped based upon a pattern found in the "url" field of the Moodle log entry.

Activity class | SubActivity class | URL pattern
-------------- | ----------------- | -----------
Wiki           | WikiPage          | pageid
