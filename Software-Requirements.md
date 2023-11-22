# Audience Application 

This project is to build a web application which is an audience application for olympic games. This application is an Audience Application which is for inspecting and following olympic matches. It contains many features to help users customize for their experience.

# Home Page Demo
Picture Here

# Domain Model
Picture Here

# Stakeholders
Audience

# User Stories
| Title  | User Stories | Acceptance Criteria | Priority | Estimate |
| :---: | ------------- | ---- | :---: | :---: |
|**Recent Scoreboard Table**|**As** an audience, <br> **I want** a recent scoreboard table <br> **so that** I can see the total medal ranking.|**Given** that I am an audience member on the platform <br> **When** I access the scoreboard page, <br> **Then** I expect to see a recent scoreboard table that shows total medals.|1|4|
|**Sport Detail**|**As** an audience, <br> **I want** to see the detail of each sport <br> **so that** I can follow the game.|**Given** that a registered audience is logged in <br> **When** I select the specific sport <br> **Then** I expect to see matches and standing.|2|6|
|**Sign Up System**|**As** an audience, <br> **I want** to create an account <br> **so that** I can use all features of the web.|**Given** user first time using the website <br> **When** they Enters thier informations , name , password , address etc <br> **Then** the user account with their username and password for signing in is added to the website.|3|4|
|**Sign In System**|**As** an audience, <br> **I want** a recent match homepage feed containing a time table <br> **so that** I can see the total medal ranking.|**Given** a audience signed up <br> **When** the audience put in their username and password <br> **Then** the audience able to access pages in the website.|4|4|
|**Favorite (Subscribed) Sports**|**As** an audience, <br> **I want** to make favorite sport <br> **so that** I can follow what is going on of this sport.|**Given** a registered audience is logged in <br> **When** subscribed their favorite sports <br> **Then** the site shows the information of their favorite sports or countries.|5|5|

# Features
| Number | Features | Detail | 
| :----: | :------: | ------ | 
|**1**|**Enrollment**|This feature is to let students enroll courses that they want. The students who have already enrolled, can access provided information for those courses.|
|**2**|**Courses**|This feature is to let academies create and sell their courses.|
|**3**|**Syllabus**|This feature is to let academies create the path of learning for students who are interested.|
|**4**|**Streaming**|This feature is the way of online teaching and learning between students and teachers.|
|**5**|**Note**|This feature is for people who want to take notes. This feature can be used while Streaming is on.|
|**6**|**Blog**|This feature is for people who want to share or post their thoughts on social media. This feature also lets people comment in blogs.|
|**7**|**Chat**|This feature is for people who want to talk to each other. They can send messages to anyone who they want to talk with.|

# Use Case

**UC1:** Enrollment <br>
**Actor:** Student <br>
**Basic Flow:**
> Student: Choose for enrollment. <br> <br/> System:  Show all available courses. <br> <br/> Student: Select a course that you are interested in. <br> <br/> System:  Show detail of the course. <br> <br/> Student: Do the payment. <br> <br/> System:  Show the available way to pay for the course. <br> <br/> Student: Select a payment method. <br> <br/> System:  Make a payment transaction. <br> <br/> Student: Fill in some information for the payment and confirm the process. <br> <br/> System: authenticate the information. <br> <br/> System:  If the information is right, then show the successful payment and unlock the course for the student. But if not, remake the payment transaction.

**UC2:** Courses <br>
**Actor:** Student <br>
**Basic Flow:**
> Student: Choose course list. <br> <br/> System: Show all courses that the student has already applied to. <br> <br/> Student:  Click to any course. <br> <br/> System: Show all information about the course and the video for learning. <br> <br/> Student: Choose some video. 
<br> <br/> System: Play the video.

**UC3:** Syllabus <br>
**Actor:** Student <br>
**Basic Flow:** <br>
> Student: Select a syllabus. <br> <br/> System: Show all the syllabus that was created by someone. <br> <br/> Student: Decide to follow the syllabus. <br> <br/> System: Connect the student with the syllabus. <br> <br/> Student: Open the details of my syllabus. <br> <br/> System: Show the progress the student made in the syllabus, and show the courses which are the one of the syllabus to let students make the progress.

**UC4:** Streaming <br>
**Actor:** Teacher <br>
**Basic Flow:**
> Teacher: Teacher chose to create a new video for the course. <br> <br/> System: Show options which are upload or streaming. <br> <br/> Teacher: Choose streaming options. <br> <br/> System: The system lets the teacher set the setting for the streaming. <br> <br/> Teacher: Teacher starts to live. <br> <br/> System: enables the streaming and recording of the video, also anyone related to the course can watch this live. <br> <br/> Teacher: end the live streaming. <br> <br/> System: Set the video to the course.

**UC5:** Note <br>
**Actor:** Students <br>
**Basic Flow:**
> Students: When they are watching the video or live, pick the note feature. <br> <br/> System: enable the note feature that lets students write anything on the transparent screen, and provide any tools. <br> <br/> Students: They can save or select the old note to write, anything that the note can do. <br> <br/> System: response to the action of the students.

**UC6:** Blog <br>
**Actor:** Students <br>
**Basic Flow:**
> Students: Select the post option. <br> <br/> System: Show the template to write. <br> <br/> Students: Click post. <br> <br/> System: Show the post in the blog.

**UC7:** Chat <br>
**Actor:** Persons <br>
**Basic Flow:**
> Person: Select a person to chat with. <br> <br/> System: Show the chat box with the history of the chat. <br> <br/> Person: Typing the text <br> <br/> System: Show the text that person have typed <br> <br/> Person: Click send. <br> <br/> System: send the text to the chat box and show the text.

