


## Introduction
A To-Do checklist application, mainly for daily tasks which gets refreshed every day. You can tick off a task that gets unticked the next morning. This is useful when you have to do mandatory tasks or work that repeats every day which keeps you on track. The application also has another section called the general tasks section which is a normal checklist (won’t get refreshed).


***


## About Application
* Application is divided into two microservices (server-side) and a user interface.
  * User Interface
  * Authentication server
  * Task Management server
* Application is role-based application admins and users. 
  * Admins have privilege access to managing the users and grant admin access. 
  * Admins can see the feedback given by the users.
* There are two sections in To-Do tasks
  * Daily Tasks (gets refreshed every day)
  * General Tasks
* Tasks can be ticked off and unticked.
* Tasks can be deleted irrespective of ticked or unticked.
  * Note: Tasks under the daily tasks section should be deleted if you don't want a task to be refreshed again the next day.


***

## Architecture Diagram
![Architecture Diagram](https://github.com/sngrmvj/todo-ui/blob/41cd34d0d7444984ccc341702f0479915845c809/src/assets/To%20Do%20Tasks%20architecture%20diagram.png)

***

## Technical Features
* Rest API architecture is used for communication.

### User Interface (todo-ui)
* Developed using Angular framework.
* Views in User Interface 
  * Splashscreen | Introduction page | Login | About | Planners | Profile
* Password
  * Password can be viewed while typing
  * Password strength
  * Form validation
* Refresh Token and access token are stored as HTTP only cookies. Client-side applications can't access them but they can allow accessing them by the server (to be set in the HTTP request to an API). 
  * Note - For local we need to use proxy config to avoid CORS error to allow access of the token by the task management server. The token is set by the authentication server. 
* Two sections of tasks
    * Daily tasks (Cronjob is set which refreshes the tasks)
    * General tasks
* Personal profile view for each individual.
    * Admins can make the users admin.
    * Admins can view the submitted feedback.
* Anybody can submit feedback



### Authentication Server
* Application is built using the Django framework of Python and DB is Postgres.
* It takes care of admin's and user's details and issues tokens.
* Passwords safeguarding - 
  * Passwords are not stored in plain text. Password obtained during account creation is encrypted using hashing and the result is saved in DB.
  * When user logins, the entered password is hashed and verified using the hashed password from DB.
* JWT Tokens 
  * Once the user logins, the server sets two httponly cookies in the browser using the HTTP response of the Login API. 
     * One is for refresh token (lasts for 90 days) and access token (lasts for 10 minutes)
  * Using the refresh token we get the access token (if it expires) for accessing the tasks rather than asking the user to log in again (Token refreshing).
  * We blacklist tokens if there is any error or expiration of refresh token and makes sure no one use that refreshes token to get access token.
* CRUD operations are available for users and admins.
* DB (Postgres DB only for the authentication server)
   * To store user credentials.
      * User details are stored with roles. 
      * Admins can make users admins.
   * To store refresh tokens
   * To store blacklisted tokens
* Secrets are provided as environmental variables.


### Task management Server
* Application is built using Python Flask Framework. DB is MongoDB
* Since the database used is MongoDB (the tasks are not consistent and for array-based structure document-based database suits). 
   * Querying of database happens using the name of the individual (decoded from access token)
* User verification is done by decoding the JWT token (httponly access token). 
   * The token is kept as a cookie in the browser by the authentication server and the frontend cannot access it.
* The APIs are categorized into daily_tasks and general_tasks APIs.
* Secrets are provided as environmental variables.


***

## Repo Links
* User Interface
  * Link - https://github.com/sngrmvj/todo-ui
* Authentication Server
  * Link - https://github.com/sngrmvj/todo-auth
* Task Management Server
  * Link - https://github.com/sngrmvj/todo-lists


***

## Snapshots
![Splash screen](https://github.com/sngrmvj/todo-ui/blob/0de4db9eacb3f5c0c494e637a32acc947cca5494/src/assets/Splashscreen.png)
![Main Page](https://github.com/sngrmvj/todo-ui/blob/0de4db9eacb3f5c0c494e637a32acc947cca5494/src/assets/Intro.png)
![Sign Up](https://github.com/sngrmvj/todo-ui/blob/0de4db9eacb3f5c0c494e637a32acc947cca5494/src/assets/signup.png)
![Log In](https://github.com/sngrmvj/todo-ui/blob/0de4db9eacb3f5c0c494e637a32acc947cca5494/src/assets/Sign_in.png)
![Planners](https://github.com/sngrmvj/todo-ui/blob/0de4db9eacb3f5c0c494e637a32acc947cca5494/src/assets/planners.png)
![My Profile](https://github.com/sngrmvj/todo-ui/blob/0de4db9eacb3f5c0c494e637a32acc947cca5494/src/assets/My%20profile.jpg)
![Feedback](https://github.com/sngrmvj/todo-ui/blob/master/src/assets/feedback.png)


***

## Thank You
