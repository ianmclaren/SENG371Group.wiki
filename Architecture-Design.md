# Architecture Design

## Inital Archtecture

Below is the architectural diagram of the initial requirements for this project.

![architecture_dg_seng371_version_1](https://user-images.githubusercontent.com/50898635/218205686-64f7f026-ed58-4eb9-b821-4c337b9bd30e.jpg)

The architecture follows that users (mainly instructors and students) will access the page through the web client. By logging in, they will request data related to their specific case.

A _Filtered features_ service will adapt the UI on their end so that they only see features that make sense.

The cross-referencing of data and what features are available will come from the LMS; the database will contain course/student/instructor information. Each service can be called to generate the necessary UIs depending on each use case.

## Adjusted Architecture

Below is the new architectural diagram that supports the new requirements.

![M1_Architecture_Diagram](https://user-images.githubusercontent.com/54053006/222631335-bf9cc1fa-dcde-480a-8635-1bf9a686aea3.jpg)

In the project's second stage, the diagram supports the option for a dark mode and additional customization available with the settings service. Also, users may customize their profile by adding a profile picture using the account service. And lastly, the new requirements expand on the existing architecture by including an Assignment Management service which allows students to manage their course load with a built-in kanban board.