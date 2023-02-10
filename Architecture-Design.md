The architecture diagram is as follows:

![architecture_dg_seng371](https://user-images.githubusercontent.com/50898635/218205686-64f7f026-ed58-4eb9-b821-4c337b9bd30e.jpg)

The architecture follows that users (mainly instructors and students) will access the page through the web client. By logging in, they will be requesting data related to their specific case.

A _Filtered features_ service will adapt the UI on their end so that they only see features that make sense.

The cross-referencing of data and what features are available will come from the LMS; the database will contain course/student/instructor information and each service can be called to generate the necessary UIs depending on each use case.