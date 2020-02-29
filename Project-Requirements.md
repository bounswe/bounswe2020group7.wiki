## Glossary

**1. User:** A person who uses the application

**2. Guest:** An unregistered person who uses the application

**3. Admin:** A user who is capable of managing the whole application.

**4. Research Paper:** A document which contains information about user's research

**5. Tags of contents:** A label attached to someone or something for the identification or to give other information.

**6. Recommendation System:** A subclass of an information filtering system that seeks to predict the preferences and interests of a person.

**7. Search Engine:** A tool that enables users to locate information in the application or web.

**8. API:** A set of routines, protocols, and tools for building software applications.

**9. Terms of Use:** The legal agreements between a service provider and a person who wants to use that service.

**10. Privacy Policy:** A statement or a legal document (in privacy law) that discloses some or all of the ways a party gathers, uses, discloses, and manages a customer or client's data.

**11. Workspace:** A storage area for a group of users to develop their project/paper proposal collaboratively.

**12. Deadline and Milestone Mechanism:** A mechanism to add deadlines for some tasks of the projects on a timeline.

**13. Registered User:** A user who is registered to system.

**14. Login Page:** 

**15. Registration Page:**

**16. Project Header:**

**17. Search Result:**

**18. Project Offer:**

**19. Accept/Reject Project:**

**20. Password:**

**21. Comment:**

**22. Rate:**

**23. Follow:**

**24. Report:**

**25. Project:**

**26. Follow Request:**

**27. Deadline:**

**28. Title:**

**29. Label:**

**30. Long Description:**

**31. Short Description:**

**32. Collaborator:**

**33. Issue:**

**34. Milestone:**

**35. Calendar:**

**36. Upcoming Events:**

**37. Project Timeline:**

**38. Account Information:**

**39. Keyword:**

**40. Filter ( search ):**




* **

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Guests
* 1.1.1.1 Guests shall be able to enter login&registration page.
* 1.1.1.2 Guests shall be able to do basic&advanced search.
* 1.1.1.3 Guests shall only be able to see headers of search results.
* 1.1.1.4 Guests shall be able to see upcoming events and calendar. 
* 1.1.1.5 Guests shall be see recommended project/paper offers.



#### 1.1.2. Registration & Login
* 1.1.2.1 Users shall be able to switch between Registration and Login pages.
* 1.1.2.2 Guests shall provide his/her name, surname, email, and password while registering.
* 1.1.2.3 Guests shall provide his/her institutions while registering.
* 1.1.2.4 Guests should provide his/her expertise while registering.
* 1.1.2.5 Registered Users shall be able to login by providing his/her e-mail and password.
* 1.1.2.6 Users shall be able to register/login by using his/her Google account.
* 1.1.2.7 Guests shall accept the Terms of Use and Privacy Policy in order to register. 

#### 1.1.3. User Follow & Rating System

* 1.1.3.1 Registered users shall be able to follow Registered Users with public accounts.
* 1.1.3.2 Registered users shall be able to comment & rate Registered users if they worked together with.
* 1.1.3.3 Registered Users shall be able to report Registered Users.
* 1.1.3.4 Registered Users shall be able to send follow request to Registered Users with private accounts.
* 1.1.3.5 Registered Users with private accounts shall be able to accept/reject follow requests.

#### 1.1.4. Permissions in Projects

* 1.1.4.1 Registered users shall be able to create public/private project/paper workspace.
* 1.1.4.2 Registered users shall be able to invite Registered Users and create a team.
* 1.1.4.3 Registered users shall set short&long description, title, deadline, labels and the field of studies for the creation of a workspace.
* 1.1.4.4 Registered users shall be able to upload the codes, documents, plots and images about project/paper to workspace.
* 1.1.4.5 Registered Users shall be able to see the contents of the public workspaces when the project is in the published state.
* 1.1.4.6 Registered users and his/her team for a project shall be able to see the contents of this private workspace.
* 1.1.4.7 Collaborators shall be able to abandon project/paper intentionally.
* 1.1.4.8 Collaborators shall be able to create issues.
* 1.1.4.9 Collaborators shall be able to create milestones and add it to project timeline.

#### 1.1.5. Profile Management
* 1.1.5.1 Registered Users shall be able to edit profile photo, password, institutions and expertise. 
* 1.1.5.2 Registered Users shall be able to choose privacy of his/her profile.
* 1.1.5.3 Registered users shall be able to link his/her Google Scholar & ResearchGate.
* 1.1.5.4 Users shall be able to see public profile pages.
* 1.1.5.5 Registered Users shall be able to see private profiles that they are following.
* 1.1.5.6 Registered Users shall be able to access account information of his/her followings.

#### 1.1.6. Search
* 1.1.6.1 Users shall be able to search projects/papers/profiles using keywords.
* 1.1.6.2 Users shall be able to do extended search on projects/papers/profiles by specifying filters.
* 1.1.6.3 Users shall be able to sort search results according to date, collaborator number and alphabetical order.

### 1.2. System Requirements

#### 1.2.1. Upcoming Events

* 1.2.1.1 The system shall provide a calendar that shows upcoming events.
* 1.2.1.1 There shall be additional information about that event in a tab or a page.

#### 1.2.2. Home Page

* 1.2.2.1 The home page shall have a navigation bar to aid the users.
* 1.2.2.2 The home page shall have an activity stream that shows what the user's followers have been doing.
* 1.2.2.3 The home page shall have a calendar like bar which has information about upcoming events.
* 1.2.2.4 The home page shall have a bar which users can use to search.
* 1.2.2.5 The home page shall have a bar which shows recommendations for new people to follow for the user.

#### 1.2.3. Search Engine

* 1.2.3.1 The platform shall support a search engine which can use a set of basic keywords.
* 1.2.3.2 Search engine shall search content concerning the research area, topic, scope, and difficulty.
* 1.2.3.3 Search engine shall provide recent search history of the registered user.
* 1.2.3.4 Search engine shall have filters which can narrow down the search for the user.
* 1.2.3.5 Search engine shall support semantic search.
* 1.2.3.6 Search engine shall be able to list the findings according to the match rate, most recent added etc. with the choice of the user.

#### 1.2.4. Recommendation

* 1.2.4.1 The platform shall provide a history section to keep user activity.
* 1.2.4.2 The platform shall provide labels according to the user's skills.
* 1.2.4.3 The platform shall support a recommendation system.
* 1.2.4.4 The recommendation system shall work according to the old projects or paper preferences of the user.

#### 1.2.5. Notification
* 1.2.5.1 The system should send notifications to registered users when new conferences have been added.
* 1.2.5.2 The system should send notifications when the registered user have new followers or follow requests.
* 1.2.5.3 The system should send notifications when a user gets a new comment or rating.
* 1.2.5.4 The system should send notifications to the user when he/she gets accepted from a project.
* 1.2.5.5 The system should send notifications according to the user's preferences, notifications shall be mutable.
* 1.2.5.3 The system shall send notifications via e-mail or the website or the application according to the user's preferences.

#### 1.2.6. Project/Issue Management System

* 1.2.6.1 The platform shall provide a deadline and milestone mechanism for project management.
* 1.2.6.2 A project's milestones throughout the collaboration should exist, be shared and monitored.
* 1.2.6.3 A project's submission document should exist, be shared and monitored.
* 1.2.6.4 A project's codes should exist, be shared and monitored.
* 1.2.6.5 Any project related materials should be shared and monitored.

### 1.2.7. Profile Page

* 1.2.7.1 The system shall provide a profile page for all registered users.
* 1.2.7.2 The profile page shall provide information about the research area.
* 1.2.7.3 The profile page shall provide information about recent publications.
* 1.2.7.4 The profile page shall provide information about affiliation.
* 1.2.7.5 The profile page should be fetched from the users' accounts of other related sites.
* 1.2.7.6 The profile page should have a comments and rating section.

## 2. Non-Functional Requirements

### 2.1. Performance

* 2.1.1 System shall respond in at most 3 seconds.
* 2.1.2 Search shall give result in at most 5 seconds.

### 2.2. Security

* 2.2.1 Passwords shall be encrypted with SHA-256.
* 2.2.2 System shall use HTTPS Protocol.
* 2.2.3 System objects shall be encrypted with MD5.
* 2.2.4 System shall be backed up to AWS at the end of each day.

### 2.3. Portability

* 2.3.1 Mobile Application shall support Android version 7.1.2 or later.
* 2.3.2 Web Application shall support Chrome version 79.0.3945.130 or later.
* 2.3.3 Web Application shall support Firefox version 73.0.1 or later.
* 2.3.4 Web Application shall support Safari version 13.0.5 or later.
* 2.3.5 Web Application shall support Opera version 66.0.3515.115 or later.
* 2.3.6 Mobile Browsers shall redirect to mobile application.

### 2.4. Ethical Issues and Legal Constraints

* 2.4.1 In this application "personal information", "contact information", "copyrighted contents", etc. shall be used according to the rules of [GDPR](https://github.com/bounswe/bounswe2020group7/wiki/GDPR-Research) and [KVKK](https://github.com/bounswe/bounswe2020group7/wiki/GDPR-Research).

* 2.4.2 In this project, ethical constraints shall be complied according to [ACM Code of Ethics and Professional Conduct](< https://ethics.acm.org/>) document.

* 2.4.3 New users should accept the "Terms of Use" and "Privacy Policy" of the platform which are prepared according to relevant regulations.

### 2.5. Implementation

* 2.5.1 The application shall be deployable on a remote and manually configurable remote server.

* 2.5.2 The application should be dockerized.

* 2.5.2 The application shall include necessary API implementations.

* 2.5.3 Both web platform and Android application should be user-friendly.

* 2.5.4 There shall be a web platform and a native Android application that supports the same functionalities.

## References :
* https://en.wikipedia.org/wiki/Privacy_policy
* https://en.wikipedia.org/wiki/Terms_of_service
