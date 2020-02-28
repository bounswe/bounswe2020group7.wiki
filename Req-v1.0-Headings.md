## Glossary

**1. User:** a registered person who uses the application

**2. Guest:** an unregistered person who uses the application

**3. Admin:** a user who is capable of managing the whole application.

**4. Research Paper:** a document which contains information about user's research

**5. Tags of contents:** A label attached to someone or something for the identification or to give other information.

**6. Recommendation System:** A subclass of an information filtering system that seeks to predict the preferences and interests of a person.

**7. Search Engine:** A tool that enables users to locate information in the application or web.

**8. API:** A set of routines, protocols, and tools for building software applications.

**9. Terms of Use:** The legal agreements between a service provider and a person who wants to use that service.

**10. Privacy Policy:** A statement or a legal document (in privacy law) that discloses some or all of the ways a party gathers, uses, discloses, and manages a customer or client's data.

**11. Saved:** A section of the platform where users can save the sharings they want.

* **

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Guests

#### 1.1.2. Registration & Login
* 1.1.2.1 User shall provide his/her full name while registering.
* 1.1.2.2 User shall provide a unique email address while registering.
* 1.1.2.3 User shall provide a password while registering.
* 1.1.2.4 User shall provide his/her institutions while registering.
* 1.1.2.5 User shall provide his/her while registering.
* 1.1.2.6 User should provide his/her expertise while registering.
* 1.1.2.7 User shall be able to login by providing his/her e-mail and password.

#### 1.1.3. User Follow System

* 1.1.1.6 Users can comment on other users' ideas.


#### 1.1.4. Permissions in Projects

* 1.1.1.2 User shall be able to create a project.
* 1.1.1.3 User shall be able to invite other users and create a team.
* 1.1.1.4 User shall be able to research paper.
* 1.1.4.1 A project proposal should be public or private.
* 1.1.4.2 A project should have a deadline for the submission.
* 1.1.4.3 A project should be shared.
* 1.1.4.4 A project should be monitored.
* 1.1.4.5 A project's milestones throughout the collaboration should exist, be shared and monitored.
* 1.1.4.6 A project's submission document should exist, be shared and monitored.
* 1.1.4.7 A project's codes should exist, be shared and monitored.
* 1.1.4.8 A project's related materials should be shared and monitored.
* 1.1.1.7 Users can specify the requirements of the project.


#### 1.1.5. Profile Page

* 1.1.5.1 User shall have a profile page.
* 1.1.5.2 The profile page shall provide information about the research area.
* 1.1.5.3 The profile page shall provide information about recent publications.
* 1.1.5.4 The profile page shall provide information about affiliation.
* 1.1.5.5 The profile page shall provide information about any other related content.
* 1.1.5.6 The profile page should be fetched from the users' accounts of other related sites.
* 1.1.5.7 The profile page should have a comments and rating section.
* 1.1.1.8 Users can link his/her other related accounts.

#### 1.1.6. Search


### 1.2. System Requirements


#### 1.2.1. Upcoming Events

* 1.1.1.9 There will be a calendar that shows upcoming events.



#### 1.2.2. Home Page


#### 1.2.3. Search Engine

* 1.2.1.1 The platform shall support a search engine which can use a set of basic keywords.
* 1.2.1.2 Search engine shall search content concerning the research area, topic, scope, and difficulty.
* 1.2.1.3 There should be tags of contents to improve the functionality of the search engine.
* 1.2.1.4 Recent searches should appear when the user clicks on the search engine.

#### 1.2.4. Recommendation

* 1.2.4.1 The platform must have a history section to keep user activity.
* 1.2.4.2 The platform should assign labels according to the user's skills.
* 1.2.4.3 The platform shall support a recommendation system.
* 1.2.4.4 The recommendation system shall work according to the old project or paper preferences of the user.

#### 1.2.5. Notification

#### 1.2.6. Project/Issue Management System

* 1.2.6.1 The platform must have deadlines and milestone mechanisms for project management.
* 1.1.1.4 Users can upload the research paper.
* 1.1.5.1 A public research paper can be seen by all users and guests.
* 1.1.5.2 A private research paper can be seen by only the owner of the research paper and people who have the permission given by the owner of the research paper.

## 2. Non-Functional Requirements

### 2.1. Performance

* 2.1.1 Both web platform and Android application should be user-friendly.

### 2.2. Security

### 2.3. Portability

* 2.3.1 There shall be a web platform and a native Android application that supports the same functionalities.

### 2.4. Ethical Issues and Legal Constraints

* 2.4.1 In this application "personal information", "contact information", "copyrighted contents", etc. shall be used according to the rules of [GDPR](https://github.com/bounswe/bounswe2020group7/wiki/GDPR-Research) and [KVKK](https://github.com/bounswe/bounswe2020group7/wiki/GDPR-Research).

* 2.4.2 In this project, ethical constraints shall be complied according to [ACM Code of Ethics and Professional Conduct](< https://ethics.acm.org/>) document.

* 2.4.3 New users should accept the "Terms of Use" and "Privacy Policy" of the platform which are prepared according to relevant regulations.

### 2.5. Implementation

* 2.5.1 The application shall be deployable on a remote and manually configurable remote server.

* 2.5.2 The application should be dockerized.

* 2.5.2 The application shall include necessary API implementations.

* 2.1.4 There must be a "Saved" section for users to use when they are not online.

## References :
* https://en.wikipedia.org/wiki/Privacy_policy
* https://en.wikipedia.org/wiki/Terms_of_service