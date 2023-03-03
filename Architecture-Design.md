# Architecture Design

## Initial Archtecture

Below is the architectural diagram of the initial requirements for this project.

![M1_Architecture_Diagram-Page-2](https://user-images.githubusercontent.com/54053006/222802917-78e9000f-4614-4bfe-974d-8e3327463d15.jpg)

The architecture follows that users (mainly instructors and students) will access the page through the web client. By logging in, they will request data related to their specific case.

A _Filtered features_ service will adapt the UI on their end so that they only see parts that make sense.

The cross-referencing of data and what features are available will come from the LMS; the database will contain course/student/instructor information. Each service can be called to generate the necessary UIs depending on each use case.

## Adjusted Architecture

Below is the new architectural diagram that supports the new requirements.

![M1_Architecture_Diagram](https://user-images.githubusercontent.com/54053006/222802459-2bd2ad64-65d4-4069-a854-043f76f54c40.jpg)

In the project's second stage, the diagram supports the option for a dark mode and additional customization available with the account settings service. Also, using this service, users may customize their profile by adding a profile picture. And lastly, the new requirements expand on the existing architecture by including an Assignment Management service which allows students to manage their course load with a built-in kanban board.