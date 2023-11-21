# Audience Application 

This project is to build a web application which is an audience application for olympic games. This application is an Audience Application which is for inspecting and following olympic matches. It contains many features to help users customize for their experience.

# Home Page Demo
Picture Here

# Domain Model
Picture Here

# Stakeholders
Audience

# User Story
| Title  | User Stories | Acceptance Criteria | Priority | Estimate |
| :---: | ------------- | ---- | :---: | :---: |

|Recent Scoreboard Table|**As** an audience, <br> **I want** a recent scoreboard table <br> **so that** I can see the total medal ranking.|**Given** that I am an audience member on the platform <br> **When** I access the scoreboard page, <br> **Then** I expect to see a recent   scoreboard table that shows total medals.|1|4|

|Recent Scoreboard Table|**As** an audience, <br> **I want** a recent scoreboard table <br> **so that** I can see the total medal ranking.
|**Given** that I am an audience member on the platform <br> **When** I access the scoreboard page, <br> **Then** I expect to see a recent   scoreboard table that shows total medals.|1|4|

|Sport Detail|**As** an audience, <br> **I want** to see the detail of each sport <br> **so that** I can follow the game.|
**Given** that a registered audience is logged in <br> **When** I select the specific sport <br> **Then** I expect to see matches and standing
|2|6|

|Sign Up System|**As** an audience, <br> **I want** to create an account <br> **so that** I can use all features of the web.|
**Given** user first time using the website <br> **When** they Enters thier informations , name , password , address etc <br> **Then** the user account with their username and password for signing in is added to the website
|3|4|

|Sign In System|**As** an audience, <br> **I want** a recent match homepage feed containing a time table <br> **so that** I can see the total medal ranking.|
**Given** a audience signed up <br> **When** the audience put in their username and password <br> **Then** the audience able to access pages in the website
|4|4|

|Favorite (Subscribed) Sports|**As** an audience, <br> **I want** to make favorite sport <br> **so that** I can follow what is going on of this sport|
**Given** a registered audience is logged in <br> **When** subscribed their favorite sports <br> **Then** the site shows the information of their favorite sports or countries
|5|5|




# Feature

**Feature 1: Enrollment**
This feature is to let students enroll courses that they want. The students who have already enrolled, can access provided information for those courses.

**Feature 2: Courses**
This feature is to let academies create and sell their courses.

**Feature 3: Syllabus**
This feature is to let academies create the path of learning for students who are interested.

**Feature 4: Streaming**
This feature is the way of online teaching and learning between students and teachers.

**Feature 5: Note**
This feature is for people who want to take notes. This feature can be used while Streaming is on.

**Feature 6: Blog**
This feature is for people who want to share or post their thoughts on social media. This feature also lets people comment in blogs.

**Feature 7: Chat**
This feature is for people who want to talk to each other. They can send messages to anyone who they want to talk with.

Optional Feature

Use Case

UC1: Enrollment
Actor: Student
Basic Flow:
Student: Choose for enrollment.
System: Show all available courses.
Student: Select a course that you are interested in.
System: Show detail of the course.
Student: Do the payment.
System: Show the available way to pay for the course.
Student: Select a payment method.
System: Make a payment transaction.
Student: Fill in some information for the payment and confirm the process.
System: authenticate the information.
System: If the information is right, then show the successful payment and unlock the course for the student. But if not, remake the payment transaction.

UC2: Courses
Actor: Student
Basic Flow:
Student: Choose course list.
System: Show all courses that the student has already applied to.
Student:  Click to any course.
System: Show all information about the course and the video for learning.
Student: Choose some video. 
System: Play the video.

UC3: Syllabus
Actor: Student
Basic Flow:
Student: Select a syllabus.
System: Show all the syllabus that was created by someone.
Student: Decide to follow the syllabus.
System: Connect the student with the syllabus.
Student: Open the details of my syllabus.
System: Show the progress the student made in the syllabus, and show the courses which are the one of the syllabus to let students make the progress.

UC4: Streaming
Actor: Teacher
Basic Flow:
Teacher: Teacher chose to create a new video for the course.
System: Show options which are upload or streaming.
Teacher: Choose streaming options.
System: The system lets the teacher set the setting for the streaming.
Teacher: Teacher starts to live.
System: enables the streaming and recording of the video, also anyone related to the course can watch this live.
Teacher: end the live streaming.
System: Set the video to the course.

UC5: Note
Actor: Students
Basic Flow:
Students: When they are watching the video or live, pick the note feature.
System: enable the note feature that lets students write anything on the transparent screen, and provide any tools.
Students: They can save or select the old note to write, anything that the note can do.
System: response to the action of the students.

UC6: Blog
Actor: Students
Basic Flow:
Students: Select the post option.
System: Show the template to write.
Students: Click post.
System: Show the post in the blog.

UC7: Chat
Actor: Persons
Basic Flow:
Person: Select a person to chat with.
System: Show the chat box with the history of the chat.
Person: Typing the text
System: Show the text that person have typed
Person: Click send.
System: send the text to the chat box and show the text.

