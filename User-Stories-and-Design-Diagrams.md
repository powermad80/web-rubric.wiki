# User Stories and Design Diagrams

### User Stories
*As a professor, I want to upload my student lists to the website so that I can easily manage info related to them and their projects.
* As a professor, I want to log into the website from any computer and see the info pertaining to my class and students, so that I can securely manage their info.
* As a professor, I want to upload my project rubric to the website so that I can interact with and make changes to it.
* As a professor, I want to fill out and assign scores based on the rubric I have uploaded to students, based on the criteria in the rubric.
* As a student, I want to log into the website from any computer and see the info pertaining to myself and my group (if applicable) so that I can manage my assignments and grades, if given.
* As a student, I want to upload my project and any related notes to the website so that submitted materials are clear and accessible to the professor
* As a student, I want to be able to view my graded rubric for a given project submission, to review and learn from how my work was judged.

### Design Diagrams

Level 0
![](https://github.com/powermad80/web-rubric/blob/master/Design%20Diagrams/User%20Diagrams-D0.png)
Level 0 diagram shows how the user(Instructor/Student) will be able to access the of the web application portal and all the available actions they'll be able to perform.

Level 1
![](https://github.com/powermad80/web-rubric/blob/master/Design%20Diagrams/User%20Diagrams-D1.png)
Level 1 diagram shows how user' data will be stored based on the user profile. For example, in the above diagram we can see how the instructor and student data have different datastores.

Level 2
![](https://github.com/powermad80/web-rubric/blob/master/Design%20Diagrams/User%20Diagrams-D2.png)
Level 2 diagram shows a couple of different things listed below:
1. First diagram shows how the application will make use of the UC Canvas API to authenticate users and store their data in a relational database.
2. Second diagram shows how the Rubric will be extracted into a database and stored as an object.
3. Last two diagrams show how student' senior design projects will be made available to the instructor on the application portal, a way to grade them and upload scores on the portal.