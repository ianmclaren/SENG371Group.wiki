This project creatively applies software self-adaptation primarily through the Frequent Actions and Adaptive Header feature. The following is a description of how these appear on the website and enhances user experience:

# Frequent Actions

<img width="958" alt="Screenshot 2023-04-07 at 8 01 19 PM" src="https://user-images.githubusercontent.com/54053006/230700475-ea07077b-d7b1-47ff-9f03-ee75598fe18b.png">

On DimSpace, the Frequent Actions feature lets users quickly return to the pages they visit most often, streamlining their experience on the platform. The website maintains a counter for each user's most visited pages, storing this information in the student/instructor database. Here's an example of one frequent action data for a particular user:

```json

{
  "topic": "Assignment 1",
  "accessCount": 8,
  "timeRange": "48h",
  "linkTo": "/course/1/assignments"
}

```
In this example, the user accessed Assignment 1 page 8 times in the previous sessions. If this is the most viewed page for them, then this will appear on the front page in the frequent actions section.

By tracking and analyzing the frequency of specific actions, the system generates tailored shortcuts on the course homepage, making it easier for students to access the resources they need most often. This adaptive feature enhances the user experience and contributes to a more efficient learning environment.

# Adaptive UI

The Adaptive UI feature ensures that the header of each course page is customized based on the available features and tools for that specific course. By analyzing the course's structure and content, the header will automatically display the only relevant navigation options for students, streamlining the user experience.

For instance, if a course offers quizzes and discussion boards, the header will adapt to include direct links to these features. On the other hand, if a course doesn't have any, the header will exclude those option, making it easier for users to navigate the site without any unnecessary clutter.

<img width="1128" alt="Screenshot 2023-04-11 at 10 08 20 AM" src="https://user-images.githubusercontent.com/50898635/231237838-c2d399d3-02d7-4ff8-ab87-2c6221110d41.png">

<img width="1124" alt="Screenshot 2023-04-11 at 10 07 48 AM" src="https://user-images.githubusercontent.com/50898635/231237728-f9ce1f08-e83e-4f64-8c50-0610e4a32010.png">

Notice how the header for BIO150 only offers Assignments, Discussions, and Grades - as those are the only features being used by the professor. On the other hand, CSC110 includes Contents, Quizzes, and even Groups.

The feature works by querying all data available for a course and only rendering the buttons if there is any data to be displayed (i.e. only render "Quizzes" button if there is _at least one_ quiz available in the course.