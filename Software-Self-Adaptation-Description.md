This project creatively applies software self-adaptation primarily through the Frequent Actions feature. The following is a description of how this feature appears on the website and enhances user experience:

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