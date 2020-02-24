# Glossary

**1. Search Engine:** A tool that enables users to locate information in the application or web.

**2. Tags of contents:** A label attached to someone or something for the purpose of identification or to give other information.

**3. Recommendation System:** A subclass of information filtering system that seeks to predict the preferences and interests of a person.

**4. API:** A set of routines, protocols, and tools for building software applications.

**5. Terms of Use:** The legal agreements between a service provider and a person who wants to use that service.

**6. Privacy Policy:** A statement or a legal document (in privacy law) that discloses some or all of the ways a party gathers, uses, discloses, and manages a customer or client's data.

**7. Saved:** A section of the platform where users can save the sharings they want.

**8. User:** a registered person who uses the application

**9. Guest:** an unregistered person who uses the application

**10. Admin:** a user who is capable of managing the whole application.

**11. Research Paper:** a document which contains information about user's research

* **

## 1. Funtional Requirements

### 1.1 User Requirements

#### 1.1.1 User

* 1.1.1.1 User shall have a profile page.
* 1.1.1.2 User can create a project.
* 1.1.1.3 User can invite other users and create a team.
* 1.1.1.4 User can upload the research paper.
* 1.1.1.5 User can post his/her idea.
* 1.1.1.6 User can comment on other users' ideas.
* 1.1.1.7 User can specify the requirements about the project. 
* 1.1.1.8 User can link his/her other related accounts.

#### 1.1.2 Register 

* 1.1.2.1 User shall provide his/her full name while registering.
* 1.1.2.2 User shall provide a unique email address 
* 1.1.2.3 User shall provide a password while registering.
* 1.1.2.4 User shall provide his/her institutions while registering.
* 1.1.2.5 User shall provide his/her while registering.
* 1.1.2.6 User should provide his/her expertise while registering.

#### 1.1.3 Login

* 1.1.3.1 User shall be able to login by providing his/her e-mail and password.

#### 1.1.4 Project

* 1.1.4.1 A project proposal should be public or private.
* 1.1.4.2 A project should have a deadline for the submission.
* 1.1.4.3 A project should be shared.
* 1.1.4.4 A project should be monitored.
* 1.1.4.5 A project's milestones throughout the collaboration should exist, be shared and monitored.
* 1.1.4.6 A project's submission document should exist, be shared and monitored.
* 1.1.4.7 A project's codes should exist, be shared and monitored.
* 1.1.4.8 A project's related materials should be shared and monitored.

#### 1.1.5 Research Paper

* 1.1.5.1 A public research paper can be seen by all users and guests.
* 1.1.5.2 A private research paper can be seen by only the owner of the research paper and people who have the permission given by the owner of the research paper.

#### 1.1.6 Profile Page

* 1.1.6.1 The profile page shall provide information about the research area.
* 1.1.6.2 The profile page shall provide information about recent publications.
* 1.1.6.3 The profile page shall provide information about affiliation.
* 1.1.6.4 The profile page shall provide information about any other related content.
* 1.1.6.5 The profile page should be fetched from the users' accounts of other related sites.

### 1.2 System Requirements

#### 1.2.1 Search Meachanism

* 1.2.1.1 The platform shall support a search engine which can use a set of basic keywords.
* 1.2.1.2 Search engine shall search content concerning the research area, topic, scope and difficulty.
* 1.2.1.3 There should be tags of contents to improve the functionality of the search engine.
* 1.2.1.4 Recent searches should appear when the user clicks on the search engine.

#### 1.2.2 Recommendation Mechanism

* 1.2.2.1 The platform must have a history section to keep user activity.
* 1.2.2.2 The platform should assign labels according to the user's skills.
* 1.2.2.3 The platform shall support a recommendation system.
* 1.2.2.4 The recommendation system shall work according to the old project or paper preferences of the user.

## 2. Non-Functional Requirements

### 2.1 Design of the Project

* 2.1.1 The design project shall include necessary API implementations.
* 2.1.2 There shall be a web platform and a native Android application that supports same functionalities.
* 2.1.3 Both web platform and Android application should be user friendly.
* 2.1.4 There must be a "Saved" section for users to use when they are not online.

### 2.2 Implementation

* 2.2.1 The application shall be deployable on a remote and manually configurable remate server.

* 2.2.2 The application shoul be dockerized.

### 2.3 Annotations

* 2.3.1 The implementation of the system should follow W3C standards which can be found [here](<https://www.w3.org/standards/>)


### 2.4 Legal and Ethical Issues

* 2.4.1 In this application "personal information", "contact information", "copyrighted contents", etc. shall be used according to the rules of [GDPR and KVKK](https://github.com/bounswe/bounswe2020group7/wiki/GDPR-Research).

* 2.4.2 In this project, ethical constraints shall be complied according to [this document](< https://ethics.acm.org/>)

* 2.4.3 New users sholud accept the "Terms of Use" and "Privacy Policy" of the platform which are prepared according to relevant regulations. 

# Questions

* Is there also public/private academician accounts? If so, which properties will private accounts have?

* Is there a way to search academician accounts in the search engine?

* Should recommendation system work for the guests?

* In which versions of Android or browsers is the product used?

* When users post their ideas is specifying requirements an obligation or not?

* What is managing all of the platform? Is there an issue management system etc.?


References : 
* https://en.wikipedia.org/wiki/Privacy_policy
* https://en.wikipedia.org/wiki/Terms_of_service