#MentorMe

##Project Overview

Mobile application CSUMB students can use to find mentors for specific course topics. MentorMe will allow students to mentor one another on different topics (e.g. Algorithms). A student taking an Algorithms class will be able to log in to MentorMe and find a mentor for Algorithms. By clicking on the mentor’s name, the student will be able to see the mentor’s contact info, and time’s available.

##Approvers/Team members: <br>

bensanchez@csumb.edu <br>
elgandara@csumb.edu <br>
jocortez@csumb.edu <br>
salramirez@csumb.edu <br>

##Project Description

MentorMe is broken down into four development phases: *staging phase*, *base phase*, *augmentation phase*, and  *monitoring phase*. The decision to split this project into four different stages is due to time constriction that we have in order to meet the project requirements. 

The main goal is to finish *base phase* because it meets all the requirements for this project assignment. If the *base phase* is concluded before semester is over, the team will proceed to the *augmentation phase*. If the *augmentation phase* is met before semester is over, the team will proceed to implement the *monitoring phase*.



###Staging phase:

#####Description: 

The *staging phase* consists of setting up the ground for our coding environment. During this phase the team will take the time to set up the tools listed under Tool set up. 

#####Tool set up:

* AWS
  * Elastic Beanstalk
  * DynamoDB
* Jenkins
  * Provide continues integration. As soon as we create a new diff in Phabricator, we want to run our unit tests. 
* Fabric
  * Provides the number of users on MentorMe as well as the number of crashes and the reason for those crashes.
* Charles Proxy
    * Provides insight in network call and responses. 

###Base phase:

#####Description:

The *base phase* will introduce main features of MentorMe. At the end of this stage the user should be able to login to the app using their @csumb.edu email and with their csumb password. Once logged in the user should be able to view a list of topics available. When the user clicks on a topic (e.g. Algorithms), the user should be able to see a list of mentor available for that topic (in this case Algorithms). When the user clicks on a mentor (e.g. Bob) the user will be able to see the mentor's contact info (in this case Bob's email address and hours available).


######User Features

* Login with CSUMB student email and password
* Save name, last name, contact info
* Add topics/course to mentor
* View a list of topics
* View list of mentor for topic
* View mentor’s contact info
* Ability to search by topics on the list of topics page
* Ability to search by mentors on the list of mentors page.

######Weakness / mitigation

A weakness of *base phase* is that students are able to edit their own topic titles, there is a possibility for inappropriate comment on the app. As a mitigation plan for this phase we are planning on adding a feature that will enable students to report inappropriate contents. 

###Augmentation phase:

#####Description: 

The *augmentation phase* will expand on the *base phase* by introducing more features to the app. By the end of this phase the topics will be categorized in terms of the most searched topic by the user. For example, if Bob is always searching of Algorithms then it would be best to put Algorithms at the top of the topics listed. Another feature that will be available by the end of this phase is allowing the user's to edit their account. Furthermore, enabling students and mentors to rate one another is another ambitious goal. Rating and ranking will allow the best mentors and students to stay on the app. Adding analytics to MentorMe will also enable for system monitoring and decide by data that we gather from users, which features are been used the most and judge by our data, if our changes are of any success.

######User Features

* Categorize
* edit profile
* rate mentor/student
* ranking
* Analytics

######Weakness / mitigation

A huge weakness of this phase is the amount of time that each feature would take from start to finish. Due to this problem the team will only work on one feature at a time and release the feature only if it is done. All team members will focus on one feature at a time.

##Midpoint Milestone Goals (10/27)
* The application is flowing with AWS 
* Database saves information and data is retrieved to display on the mobile screen.
* Jenkins starts running as soon as a new diff is created 
* Login screen that enables users to sign in with CSUMB credentials.

If project runs behind schedule, the size of the *base phase* will be increased and so will the size of the *augmentation phase*. <br>
If project runs ahead of schedule, the team will begin working on the *base phase*.


##Final Goals (12/1)
* User is able to view topics. 
* User is able to add topics. 
* User is able to search by topics.
* User is able to search for mentor.
* User is able to view mentor contact info.

If project runs behind schedule, then the ability to search by topics and mentor will be reduced. <br>
If project runs ahead of schedule, then the team will begin working on the *augmentation phase*
