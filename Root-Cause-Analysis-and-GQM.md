During Milestone four, this project’s client Course Land requested four significant feature changes to the DimSpace LMS. These changes are:
1. Add a feature to toggle on dark-mode UI
2. Add a user customizability feature that allows for the modification of fonts, site colours, and themes
3. Add a feature that allows users to add a profile picture to your account
4. Add a feature that adds a Kanban for assignment and task organization
5. Adds a feature for frequent actions that shows a user's most done actions in the front page
6. Add a feature to allow for exporting a calendar with a user's courses' due dates

Since these features are not trivial, performing a proper Root Cause Analysis (RCA) is essential to understand the underlying causes of why the client wants the developing team to implement these features. The following section outlines in detail the RCA for each of the new features the client requests and, additionally, performs GQM to define an appropriate measure for the success of completing each request.

# Dark Mode

This section performs RCA and GQM for the new dark mode feature request of the LMS system.

## RCA

The first new feature the client requested is adding a Dark mode feature. Performing RCA, the developers identified five domains for the causes. These domains include aesthetics, marketing and branding, accessibility, performance, and user preference. Below is a fishbone diagram (FBD) visualizing these domains with the underlying causes for the feature request.

![fish-bone-diagrams-dark-mode-fbd drawio (1)](https://user-images.githubusercontent.com/54053006/227100165-535c07c6-497c-4d97-9a1f-29b8f2cc76aa.png)

On the surface, the dark mode feature mainly improves the website's aesthetics; however, the FBD shows that accessibility is also a significant cause for this request. Concerning DimSpace's software, the client requests this change, not due to the software's quality or performance but more for the user experience and accessibility.

## GQM
After identifying the root cause of this feature request, mainly user preference and accessibility, DimSpace must identify an objective measure for implementing this feature. Below is the GQM for implementing the dark mode feature that the client requested.

**Goal**: Successfully implement a dark mode feature to enhance user experience and accessibility.

**Question**: What percentage of users prefer a dark mode UI?
    
- **Metrics**:

    - Results of user polls indicating that they prefer dark mode before development
    - Record the number of users that toggle on dark mode

**Question**: How can DimSpace effectively implement dark mode without affecting the existing website's performance?

- **Metrics**:
    - Measure the website's load times, memory, and latency, before implementation and then measure the same metrics after implementation
    - Record the number of bugs encountered during the testing of this feature change

**Question**: Dose dark mode helps people who have light sensitivity and colour blindness?

- **Metrics**:
    - Poll users who identify as visually impaired and ask if dark mode helps

**Question**: Dose dark mode improve user engagement and satisfaction?

- **Metrics**:
    - Poll users on their user satisfaction after the feature is implemented
    - Observe the websites engagement metrics after the feature is implemented

After employing RCM, the DimSpaces developers determined that user experience and accessibility are the primary reasons for requesting a dark mode feature. Following the GQM approach, the team now understands the metrics required to assess the effectiveness of this feature's implementation.

# User Customizability

This section applies RCA and GQM methods to examine the request for a new user customizability feature in the LMS.

## RCA

The second feature requested by the client involves incorporating a user site customization option. The development team pinpointed four primary areas responsible for this request through RCA: competitive advantage, marketing and branding, accessibility, and user preferences. The FBD provides a visualization of these domains and the underlying reasons driving the demand for the feature.

![fish-bone-diagrams-user-customizability-fbd drawio (1)](https://user-images.githubusercontent.com/54053006/227100385-9678fc52-a8f0-467e-b6fe-2cdc4b0579b8.png)

This feature, since this mainly deals with website appearance, has similar root causes as the dark mode feature in this document's previous feature request. Although there are many other causes, the DimSpaces team identified preference and accessibility as the domain for the root causes. Overall this feature request has nothing to do with the performance or quality of the website but is an essential feature that the team overlooked in the initial design.

## GQM

Upon determining the primary reasons for this feature request, which include user preference and accessibility akin to dark mode, DimSpace needs to establish a quantifiable goal for implementing this feature. The following GQM outlines the process for incorporating the requested user customizability feature by the client.

**Goal**: Successfully implement a user customizability feature that allows users to modify a website's font size, appearance, and colour to enhance user experience and accessibility.

**Question**: What percentage of users use this user customizability feature?
    
- **Metrics**:

    - Results of user polls indicating that they prefer this feature before development
    - Record the number of users that use the user customizability section in the user settings

**Question**: What are the specific customization options DimSpace should offer to the users?

- **Metrics**:
    - Determine what competitors or similar sites offer customizability and build a checklist to check off the most important settings
    - Poll the users before deployment on which aspects of the website they would like to modify

**Question**: Dose the user customization feature help impaired or disabled people?

- **Metrics**:
    - Poll users who identify as visually impaired and or disabled and ask if this feature helps them

**Question**: Dose the user customization feature improve user engagement and satisfaction?

- **Metrics**:
    - Poll users on their user satisfaction after the user customization feature is implemented
    - Observe the websites engagement metrics after the user customization feature is implemented

Upon utilizing RCM, the DimSpaces developers ascertained that the main drivers for requesting a user customizability feature are user experience and accessibility. By adopting the GQM methodology, the team has now identified the necessary metrics to evaluate the success of this feature's implementation.

# Profile Picture
In this section, RCA and GQM approaches are utilized to investigate the request for incorporating a new feature that allows adding a profile picture to the account within the LMS.

## RCA

The client's third requested feature entails the integration of an option enabling users to add a profile picture to their accounts in the LMS. Through RCA, the development team identified six key aspects underlying this request: security and verification, marketing and branding, user identification, compliance, engagement, and user preferences. The FBD offers a visual representation of these areas and the underlying motivations fueling the need for this feature.

![fish-bone-diagrams-profile-picture-fbd drawio](https://user-images.githubusercontent.com/54053006/227099562-e21c9adb-0b96-4940-aa90-cbf0653d4002.png)

The DimSpace team identifies that this feature mainly deals with user identification and engagement. DimSpace must be competitive compared to other LMS systems, so it must provide a sense of community. For that to be possible, users must have a better way of identifying each other than just their names. Once again, this feature request has nothing to do with the website's performance or quality; however, it is essential for building a community on the platform.

## GQM

Upon determining the primary reasons for this feature request, which include user identification and engagement, the following GQM outlines the process for incorporating this feature.

**Goal**: Successfully implement a feature that allows users to upload a profile picture on a website to enhance user experience and engagement.

**Question**: What percentage of users will upload a profile picture to their account?
    
- **Metrics**:

    - Results of the number of users that want this feature through the use of polls
    - Record the number of users that use this feature after deployment

**Question**: How can DimSpace ensure that uploading a profile picture is intuitive?

- **Metrics**:
    - Measure the number of clicks from login to uploading a profile picture to the account page
    - Poll the users about how intuitive and easy the upload process is

**Question**: How has the implementation increased user engagement on the platform?

- **Metrics**:
    - Poll users who how uploading a profile picture to personalize their account helps them use the platform
    - Observe the engagement metrics on the website and determine if they increase after the implementation of the feature

**Question**: Dose having a profile picture help users identify each other?

- **Metrics**:
    - Poll users who how uploading a profile picture helps identify each other on the platform
    - Observe the number of users connections with their friends on the LMS

After employing RCM, the DimSpaces developers determined that the primary reasons for requesting a feature that enables users to add a profile picture to their account are user experience and engagement. By embracing the GQM approach, the team has now pinpointed the essential metrics to assess the effectiveness of this feature's implementation.

# Kanban Board
This section applies RCA and GQM methods to examine the request for a kanban feature to help students organize their assignments and tasks in the LMS.

## RCA
The final feature requested by the client involves adding a kanban board to assist students in organizing their assignments and tasks. Using RCA, the development team pinpointed four crucial factors driving this request: efficiency, task management, performance, and user experience. The FBD illustrates these elements and the foundational reasons contributing to this feature's demand.

![fish-bone-diagrams-kanban-board-fbd drawio (1)](https://user-images.githubusercontent.com/54053006/227100284-dcfbfc66-f7e1-49ce-a2d2-30bb7252ff49.png)

The DimSpace team identifies that this feature mainly deals with user experience, task management, and efficiency. This feature is not standard for most LMS; however, a kanban board is beneficial in engineering and other fields that require task management. This tool could help students manage their tasks and improve their work efficiency. Like the previous feature changes, this one is not in response to poor performance and quality and is mainly in place to merge task management techniques in other fields into the LMS space.

## GQM

Upon determining the primary reasons for this feature request, which include user experience, task management, and efficiency, the following GQM outlines the process for incorporating this feature.

**Goal**: Successfully implement a kanban board feature in DimSpace to help students organize their assignments and tasks, enhancing user experience, task management, and efficiency.

**Question**: What is the demand for a kanban board feature?
    
- **Metrics**:
    - Results of the number of users that want this feature through the use of polls
    - Record the number of users that use this feature after deployment

**Question**: How will this feature improve students' efficiency in completing their tasks?
    
- **Metrics**:
    - Poll users if this feature helps them complete work faster
    - During the beta phase, record the average time it takes to complete an assignment and determine if it increases

**Question**: How has implementing the kanban board feature affected user satisfaction, engagement, and task management?

- **Metrics**:
    - Poll users measuring satisfaction with the kanban board feature
    - Observe the engagement metrics on the website and determine if they increase after the implementation of the feature

**Question**: How can Dimspace ensure that a kanban board will not affect the performance of the rest of the website?
- **Metrics**:
   - Create a rigorous test suit to test constantly the existing functionality of the website
   - Constantly reference the performance, load, and spike tests of the website and determine if there is a significant change

By adopting the GQM methodology, the team has successfully identified the crucial metrics necessary to evaluate the success of this feature's implementation.

# Frequent Actions
This section runs root cause analysis and applies GQM methods on the frequent actions feature, which displays a user's most frequent actions on their homepage, as well as on each course's page.

## RCA
Using RCA, the development team found four areas driving this request: efficiency, accessibility, personalization, and user experience. The fish bone diagram below illustrates these categories and the reasons behind it.

![fish-bone-diagrams-frequent-actions-fbd drawio](https://user-images.githubusercontent.com/50898635/227743021-604e0514-f507-4d7c-bf9b-c54bf83fea1f.png)

The team notices that this feature deals heavily with user experience, personalization, and efficiency when using the learning management system. This feature seems very beneficial in helping students jump right back into their tasks and improve their work efficiency. Another pro is the ability to make it more accessible, reducing the number of menus, and making the experience for screen readers easier. Overall this is a feature that is mainly worried about user experience and efficiency, and not related to DimSpace's appearance or security.

## GQM

After identifying the primary reasons for this feature request, including user experience, personalization, and efficiency, the following GQM outlines the process for incorporating this feature.

**Goal**: Successfully implement a frequent actions feature in DimSpace to help users access their most frequent actions efficiently, enhancing user experience, personalization, and efficiency.

**Question**: What is the demand for a frequent actions feature?

- **Metrics**:
    - Results of the number of users that want this feature through the use of polls
    - Record the number of users that use this feature after deployment

**Question**: How will this feature improve users' efficiency in accessing their frequent actions?

- **Metrics**:
    - Poll users if this feature helps them access their frequent actions faster
    - During the beta phase, record the average time it takes for users to access their frequent actions and determine if it decreases

**Question**: How has implementing the frequent actions feature affected user satisfaction, engagement, and personalization?

- **Metrics**:
    - Poll users measuring satisfaction with the frequent actions feature
    - Observe the engagement metrics on the website and determine if they increase after the implementation of the feature

**Question**: How can DimSpace ensure that the frequent actions feature will not affect the performance of the rest of the website?

- **Metrics**:
   - Create a rigorous test suite to test constantly the existing functionality of the website
   - Constantly reference the performance, load, and spike tests of the website and determine if there is a significant change

By adopting the GQM methodology, the team has successfully identified the crucial metrics necessary to evaluate the success of this feature's implementation.

Overall this section demonstrates RCA and GQM for all four new feature changes requested by the CourseLand client.

# Calendar Export

This section performs RCA and GQM for the calendar export feature of the LMS system.

## RCA

The feature specified is the ability to export the calendar of coursework from the LMS. Performing RCA, the developers identified four domains for the causes. These domains include efficiency, obligation management, accessibility, and user preference. Below is a fishbone diagram (FBD) visualizing these domains with the underlying causes for the feature request.

![FBDiagramCalendar](https://user-images.githubusercontent.com/74076959/227806638-4e79da51-dde5-4cc7-b010-2077cfaee9d5.PNG)

This feature is highly tied to user experience and DimSpace's compatibility with external tools. This is important not only for user experience but for accessibility, as it allows anyone who requires an external tool to use it.

## GQM
After identifying the root cause of this feature request, mainly user preference and accessibility, DimSpace must identify an objective measure for implementing this feature. Below is the GQM for implementing the dark mode feature that the client requested.

**Goal**: Successfully implement an export to .ics file option for the calendar feature.

**Question**: What percentage of students use a calendar application to manage their obligations?
    
- **Metrics**:

    - Results of user polls stating what percentage of students use an external application for a calendar
    - Record the number of users that download the .ics file

**Question**: Does an export feature help students manage their obligations?

- **Metrics**:
    - Record the number of users that download the .ics file
    - Poll users who use already use an external tool on whether this streamlines the process

**Question**: Dose this help people with accessibility issues to use an external calendar application?

- **Metrics**:
    - Poll users who identify as disabled on what systems they use to manage their coursework

**Question**: Dose the export feature improve user satisfaction?

- **Metrics**:
    - Poll users on their user satisfaction after the feature is implemented

After employing RCM, the DimSpaces developers determined that user experience and accessibility are the primary reasons for requesting the calendar export feature. Following the GQM approach, the team now understands the metrics required to assess the effectiveness of this feature's implementation.
