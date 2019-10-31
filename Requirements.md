# Glossary
 - **Basic User**: A person who is signed into system. Basic user can view communities, send a request to join one or they can create new community.
 - **Member User**: A member of Purposeful Community. In addition to basic user rights, member user can create, edit community specific data and also make comments to community specific data.
 - **Community Builder**: Community builders have all the rights given to the member users and also they can create community specific data template.
 - **Purposeful Community**: A purposeful group that serves for common goal.
 - **Community Specific Data Template**: A template for Community Specific Data, created by a community builder. A template consists of a general header and at least 1 property name and type pair.
 - **Community Specific Data**: Created from a template by filling property values corresponding to template property names.
 - **Property Type**: String, Integer, Float, Date are default and user defined types.
 - **Account**: Each user has an account in the system.
 - **Comment**: User statements under community specific data in the community.
 - **Sign-up**: Users can register with boun email address and a password.

*** 
# Project Requirements
## 1. Functional Requirements
### 1.1. User Requirements
#### 1.1.1. User Types
##### 1.1.1.1 Basic User
- **1.1.1.1.1.** The system shall allow the basic user to view community name and description.
- **1.1.1.1.2.** The system shall allow the basic user to send a request to join a community.
- **1.1.1.1.3.** The system shall allow the basic user to create new community.
##### 1.1.1.2. Member User
- **1.1.1.2.1.** The system shall allow the member user to make, read, and edit community specific data.
- **1.1.1.2.2.** The system shall allow the member user to make, read, and edit comments for the community specific data.
##### 1.1.1.3. Community Builder
- **1.1.1.3.1.** The system shall allow the community builder to create and edit community specific data template.

#### 1.1.2. User Authentication and Account Management
##### 1.1.2.1. Sign Up
- **1.1.2.1.1.** The system shall require the user to provide their name, surname, and eduroam email address to be able to create a **basic** account.
- **1.1.2.1.2.** The system shall obtain the necessary sign up information using text inputs, unless otherwise specified.

##### 1.1.2.2. Sign In
- **1.1.2.2.1.** The system shall allow users to sign in only using their eduroam-university email address and password.

#### 1.1.3. Community Data
- **1.1.3.1.** The system shall allow that each community data is created from a template that has been created already in the community

#### 1.1.4. Comments
- **1.1.4.1.** The system shall allow all users except basic to comment on community specific data.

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