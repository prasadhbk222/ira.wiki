![database-design](https://user-images.githubusercontent.com/89497585/163488870-e0f4040a-de25-4529-af7f-084e4fec8236.png)

***

* The main tables of the database are the students and instructors.
  * Instructors can create courses
    * Courses can have multiple modules
    * Modules can be either a quiz or video module
    * Quiz Module have multiple questions
    * Each Question has multiple Options
  * Students have enrollments into the courses
    * After enrollment they will have access to course modules.
    * They can watch videos or attempt a quiz.
    * After attempting quiz their scores are stored into the Score table


