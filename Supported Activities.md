# Activities

Activity Source | Activity Type | Activity class
--------------- | ------------- | --------------
moodle          | assign        | Assign
                | book          | Book
                | checklist     | Checklist
                | choise        | Choice
                | feedback      | Feedback
                | folder        | Folder
                | forum         | Forum
                | label         | Label
                | lesson        | Lesson
                | page          | Page
                | quiz          | Quiz
                | resource      | Resource
                | scheduler     | Scheduler
                | url           | URL
                | wiki          | Wiki
                | workshop      | Workshop

# Sub-activities

Activity class | SubActivity class | LogReference class
-------------- | ----------------- | ------------------
Book           | BookChapter       | BookChapterLog
Forum          | ForumDiscussion   | ForumDiscussionLog
               | ForumPost         | ForumPostLog
Lesson         | LessonPage        | LessonPageLog
Wiki           | WikiPage          | WikiPageLog
Workshop       | WokshopSubmission | WorkshopSubmissionLog

**Note**: ForumPost is a sub-activity of ForumDiscussion

# Actions Mappings

Activity class | SubActivity class | Action
-------------- | ----------------- | ------
Book           | BookChapter       | add chapter
               |                   | print chapter
               |                   | update chapter
               |                   | view chapter
Forum          | ForumDiscussion   | add discussion
               |                   | move discussion
               |                   | update discussion
               |                   | view discussion
               | ForumPost         | add post
               |                   | update post
               |                   | delete post
Lesson         | LessonPage        | view
Workshop       | WokshopSubmission | add assessment
               |                   | add example
               |                   | add example assessment
               |                   | add references assessment
               |                   | add submission
               |                   | update assessment
               |                   | update example
               |                   | update example assessment
               |                   | update submission
               |                   | view example
               |                   | view submssion

# URL Mappings

Activity class | SubActivity class | URL pattern
-------------- | ----------------- | -----------
Wiki           | WikiPage          | pageid
