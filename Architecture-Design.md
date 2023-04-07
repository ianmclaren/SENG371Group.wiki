# Architecture Design

## Initial Archtecture

Below is the architectural diagram of the initial requirements for this project.

![M1_Architecture_Diagram-Page-2 drawio](https://user-images.githubusercontent.com/54053006/230681838-b222713c-fd68-4d4d-ac90-cc5500a703c6.png)

The architecture follows that users (mainly instructors and students) will access the page through the web client. By logging in, they will request data related to their specific case.

A _Filtered features_ service will adapt the UI on their end so that they only see parts that make sense.

The cross-referencing of data and what features are available will come from the LMS; the database will contain course/student/instructor information. Each service can be called to generate the necessary UIs depending on each use case.

## Adjusted Architecture Milestone 2

Below is the new architectural diagram that supports the new requirements.
![M1_Architecture_Diagram-Page-3 drawio](https://user-images.githubusercontent.com/54053006/230681714-ffc5a9e1-b9b1-435e-9ef2-bd1ea4178190.png)

In the project's second stage, the diagram supports the option for a dark mode and additional customization available with the account settings service. Also, using this service, users may customize their profile by adding a profile picture. And lastly, the new requirements expand on the existing architecture by including an Assignment Management service which allows students to manage their course load with a built-in Kanban board.

## Adjusted Architecture Milestone 4

In the project's final stage, the diagram reflects the changes requested by the client; this includes a new integrated calendar that contains all the assignments, classes, and events a student may have during the school term. Next, the client also requested an expanded feature for the Kanban board that automatically adds the assignments assigned by the teacher and allows students to prioritize their tasks dynamically. 

![M1_Architecture_Diagram](https://user-images.githubusercontent.com/54053006/222802459-2bd2ad64-65d4-4069-a854-043f76f54c40.jpg)