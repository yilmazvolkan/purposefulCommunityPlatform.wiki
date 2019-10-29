# Glossary
 - **Basic User**: A person who is signed into system. Basic user can view communities and send a request to join one. Basic user can view community data if the community is not private. 
 - **Member User**: A member of "Purposeful Community". In addition to basic user rights, member user can create, edit, and delete community data.
 - **Community Builder**: A member of "Purposeful Community", who created the community. Community builders have all the rights given to the member users.
 - **Admin**: A member who controls all actions in system.
 - **Community**: A purposeful group that serves for common goal and created by a community builder. It might be either private or public.
 - **Account**: Each user has an account in the system.
 - **Comment**: Users can comment events in a community if they are member of the community.
 - **Sign-up**: Users can register with boun email address and a password.

*** 
# Project Requirements
## 1. Functional Requirements
### 1.1. User Requirements
#### 1.1.1. Basic User
- **1.1.1.1.** The system shall allow the basic user to create and edit a post for the activity.
- **1.1.1.2.** The system shall allow the basic user to make and read comments for the post.
- **1.1.1.3.** The system shall allow the basic user which creates post to approve other user's request to join the activity.
- **1.1.1.4.** The system shall allow the basic user to make and read comments for the post.
- **1.1.1.5.** The system shall allow the basic user to create a data.
#### 1.1.1. Community Builder
- **1.1.1.1.** Community Builder can create a community specific data types.
- **1.1.1.2.** Community Builder can block community members.
#### 1.1.2. Admin
- **1.1.1.1.** The system shall allow the admin user to delete a post for the activity.
- **1.1.1.2.** The system shall allow the admin user to delete a community.
#### 1.1.2. User Authentication and Account Management
##### 1.1.2.1. Sign Up
- **1.1.2.1.1.** The system shall allow the user accounts to be only "basic" type.
- **1.1.2.1.2.** The system shall require the user to provide their name, surname, and eduroam e-mail address to be able to create a **basic** account.
- **1.1.2.1.3.** The system shall obtain the necessary sign up information using text inputs, unless otherwise specified.

##### 1.1.2.2. Sign In
- **1.1.2.2.1.** The system shall allow users to sign in only using their eduroam-university e-mail address.

#### 1.1.5. Comments
- **1.1.5.1.** The system shall allow users to comment on posts.

### 1.2. System Requirements

#### 1.2.1. Notifications
-  **1.2.1.1.** The system shall notify users in accordance with alerts.
#### 1.2.2. Searching
- **1.2.2.2.** The application shall allow semantic search.

## 2. Non-Functional Requirements
## 2.1. Security and Privacy
   * **2.1.1.** E-mails for registration shall be valid and unique for each user.
   * **2.1.2.** Passwords shall be 8 characters long at least and contain at least one uppercase letter, one lower case letter and a digit.
 * **2.1.3.** All passwords shall be encrypted using [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) and stored in the database.
   * **2.1.4.** Data of the users shall be protected according to Law on the Protection of Personal Data.
## 2.2. Performance
   * **2.2.1.** Response time for any request shall be 5 seconds at most.
## 2.3. Availability
   * **2.3.1.** The application shall have web and mobile (Android) versions.
 * **2.3.2.** The language of the system shall be English but it shall also support Turkish 
characters.

## 2.4. Annotations
   * **2.5.1.** The application shall support  W3C Web Annotation Data Model and follow       
W3C Web Annotation Protocol.

## 2.5. Database 
   * **2.5.1.** System shall store user information, community information, follower relations, events in the database.
   * **2.5.2.** Information in the database shall be able to be updated.
   * **2.5.3.** Database structure shall be as efficient as possible, avoiding unnecessary tables and duplicate columns.