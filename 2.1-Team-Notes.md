#Notes:


###9/7/16
Eliazar created the Mentor Me repository

###9/19/16
#####Organizing Team Tasks 
- Eliazar: Working on AWS technology in order to allow all team members to collaborate under the same EC2 instances.
- Salvador: Need to setup Jenkins
- Benito: Working on Login Screen
- Jozy: Investigating aws technology and which database suits are project best


###9/26/16
- Eliazar: Has finished setting up the AWS technology
- Working on creating ec2 instance in order  to host jenkins there rather than Salvador’s laptop
- Salvador: Running Jenkins on local machine
Working on incorporating it with github
- Benito: Has allowed users to log in
Working on incorporating the google log in
- Jozy: Decided on DynamoDB, setting it up as IAM user in our aws account

###10/3/16
- Eliazar: Created Ec2 instance in order to host Jenkins
Working on the endpoints
- Salvador: 
Created Ec2 instance in order to host phabricator because the phabricator accounts hoster by Facebook did not allow admin accounts.
- Benito: Has allowed users to log in
Allowed users to log in with csumb gmail account.
- Jozy: Working on what database schema suits are project best


###10/17/16
- Eliazar: Setup example endpoints with Google App Engine
- Salvador & Benito: Organized the classes and refactored the front end code
- Jozy: Remodeled our database schema to allow for multiple school compatibility.

###10/10/16
- Salvador: Started working with Benito on the front end
- Benito: Allowed users to sign in with csumb account (using using google sign-in)
Working on refactoring the front end code
- Jozy: Created the database connection file and a junit test to test the connectivity.


###10/24/16
- Salvador & Benito: Created Homescreen toolbar and Navigation Menu
- Salvador: Working on creating the Navigation Menu Button
- Jozy: Created Database connection file and table creation files


###10/31/16
- Eliazar:
Implemented the structure of the MentorMe endpoints
Created mock data in the decided format that is returned through the endpoints
- Salvador: 
Working on Navigation Menu Button and logout button inside the Navigation menu
- Benito: 
    - Fixed CircleCi Configuration
    - Imported Dagger 2 Library for dependency injection
    - Successfully hit an endpoint and display response on Subjects screen.
    - Importing Retrofit Library in order to refactor code for hitting an endpoint.
- Jozy: Pushing the databaseWrapper file and the a couple of unit tests to test our dynamoDB interactions
