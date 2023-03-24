During Milestone four, this project’s client Course Land requested four significant feature changes to the DimSpace LMS. These changes are:
1. Add a feature to toggle on dark-mode UI
2. Add a user customizability feature that allows for the modification of fonts, site colours, and themes
3. Add a feature that allows users to add a profile picture to your account
4. Add a feature that adds a Kanban for assignment and task organization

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

After employing RCM, the DimSpaces developers determined that user experience and accessibility are the primary reasons for requesting a dark mode feature. Following the GQM approach, the team now understands the metrics required to assess the effectiveness of this feature's implementation.

# User Customizability

This section applies RCA and GQM methods to examine the request for a new user customizability feature in the LMS.

## RCA

The second feature requested by the client involves incorporating a user site customization option. The development team pinpointed four primary areas responsible for this request through RCA: competitive advantage, marketing and branding, accessibility, and user preferences. The FBD provides a visualization of these domains and the underlying reasons driving the demand for the feature.

![fish-bone-diagrams-user-customizability-fbd drawio (1)](https://user-images.githubusercontent.com/54053006/227100385-9678fc52-a8f0-467e-b6fe-2cdc4b0579b8.png)

This feature, since this mainly deals with website appearance, has similar root causes as the dark mode feature in this document's previous feature request. Although there are many other causes, the DimSpaces team identified preference and accessibility as the domain for the root causes. Overall this feature request has nothing to do with the performance or quality of the website but is an essential feature that the team overlooked in the initial design.

## GQM

Upon determining the primary reasons for this feature request, which include user preference and accessibility akin to dark mode, DimSpace needs to establish a quantifiable goal for implementing this feature. The following GQM outlines the process for incorporating the requested user customizability feature by the client.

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

## Profile Picture
![fish-bone-diagrams-profile-picture-fbd drawio](https://user-images.githubusercontent.com/54053006/227099562-e21c9adb-0b96-4940-aa90-cbf0653d4002.png)

## Kanban Board
![fish-bone-diagrams-kanban-board-fbd drawio (1)](https://user-images.githubusercontent.com/54053006/227100284-dcfbfc66-f7e1-49ce-a2d2-30bb7252ff49.png)
