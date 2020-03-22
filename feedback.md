•	How can I register to the system? By providing what kind of information? 
•	1.1.2.2 — again, what kind of information is necessary?

It is explained in the glossary part under the word “account information”. But added in the requirements part anyway. 
Registration part is moved under the guest part. 

•	I think instead of “registered users”, we can just refer them as “users” since there are “guests” and “users”, still they are different concepts. You can define “users” as the one that is registered to the system in the glossary part.

Actually, we use "users" to refer both "guests" and "registered users". We changed "registered users" to "users" and "users" to "guests and users" to give same meaning in the document.

•	1.1.2.1 can be decomposed into two separate requirements (one is for created account, one is for Google account) 

Done

•	1.1.2.4 — I think restoring password is resetting a password if a user forgets it, right?

Changed the  explanation

•	1.1.3.1 — “without sending request” is not necessary here. “Shall be able to follow” is enough… 

Done

•	1.1.3.4 — instead of “if they worked together in a workspace”, we can rewrite this requirement as “Registered users shall be able to add comment to and rate users that are collaborated with, or being followed.” You can write something like that… 

Only added ‘rate users that are collaborated with’ because users cannot comment to or rate other users if they did not collaborate before, even if they are following each other. We decided that in the customer meeting

•	1.1.3.5 — (1) “to the admins” can be deleted. (2) There should be a more detailed information about the reporting like “users shall be able to report another user in case of an inappropriate behavior or content”. 

(1) done and (2) done

•	In 1.1.4, some functionalities can be done only by the creator of the project/post. Therefore, writing the requirements as “registered users shall be able to…” does not fit well. Instead, we can express the main idea as “The project owner” or something like that. 

Again, in the customer meeting we decided that every collaborator have the same abilities in a workspace. 

•	1.1.4.3 — instead of applying, “sending a request for collaboration” may be better. 

Done

•	1.1.4.5 — all collaborators can do that or only the owner?

All collaborators can do that as we discussed in the customer meeting

•	1.1.4.6 — what is the “workspace information”? You should provide more detailed information

Detailed information can be found in our glossary. But we added the description to requirements too.

•	1.1.4.6 — instead of “while”, “during the project creation phase” could be written. 

Done

•	Even though you have mentioned in the glossary, it would be better to specify the related materials in 1.1.4.7 too. 

Done 

•	1.1.4.9 and 1.1.4.10 — instead of “monitor”, we can use “view” or “inspect”.

Done

•	1.1.4.10, “only the collaborators” is not necessary, “collaborators” is ok, since we are writing this requirement only for the collaborators. 

done

•	1.1.4.11 — “intentionally” can be deleted, and instead of “abandon”, “leave the workspace” fits better. 

done

•	1.1.4.12 — issue is a specific terminology, you need to provide a detailed information about what an issue is. 

We added an explanation of Issue in the Glossary part(9th item). And we refer this part in the requirement to explain what an issue is.

•	1.1.4.13 — “… in the deadline and milestones mechanism.” part is a design issue, you can delete it. 

done

•	1.1.5.1 — can I edit everything about my account? Including my e-mail address? Or extra information about “affiliation”, “research interest” etc.?

account information is defined in the glossary part

•	1.1.5.2 — you can rewrite this req as “users shall be able to set their profiles as either public or private”. 

done

•	1.1.5.4 and 1.1.5.5, “view” would be better instead of “access”. 

done

•	1.1.5.6 — I think website would be enough, no need to implement notification via e-mail

okay

•	In general, what kind of information is provided in a profile page? Is a profile page of any user is the same with my own profile page? For example, can I see the followers list of another user?

We rewrite the requirements in this part. It can be foun in the 1.2.6 part of our requirements.

•	1.1.6.1, instead of “any profile”, you can write it as “user”. 

Done

•	Again, filters should be specified in the 1.1.6.2 instead of glossary (or in addition to the glossary). Same applies for 1.1.6.3

Done

•	1.1.6.1 and 1.1.6.4 — are they referring the same thing, or contradict with each other? I am confused :) I think 1.1.6.4 is for viewing the details of a project after searching it or browsing. If that so, it should not be written under the req heading of “search”. 

Done

•	1.2.1.1 — what is a site map? Should it be in the home page? I think it would be better to write the system requirements as “system shall provide a site map…”. Same can be applied to the remaining. 

????????????????????????????????

•	1.2.1.2 — “System shall provide the activities of the users that are followed or in collaboration as a stream in the home page”. 

Done

•	1.2.1.4, the search mechanism can be accessed from anywhere, not just through the home page. 

Done

•	As stated for a similar case, “recommendation of the new users to follow” is not a mechanism provided by home page, it is a mechanism of the system itself. 

Done
•	1.2.2.3 can be rewritten as “system shall support searching for semantically related content”.  

Done

•	1.2.2.4 — it is more like an algorithmic detail, you don’t need to (or, must not) define such requirement. 

Deleted

•	In general, the system should have a tag mechanism to enhance the recommendation, searching and related functionalities. You need to add related set of requirements about the tags. 

???????????? I think we can make more explanation about what a tag is

•	1.2.3.1 — “provide” instead of “support”.

Done

•	I did not understand the requirement 1.2.3.2, what is label, what is it used for?

?????????????? Definition of the label can be found under the glossary. But I think we can maek more explanation.

•	1.2.4.2, 1.2.4.3 — “shall” is better for this req. 

Done

•	1.2.4.4 — accepted from a project means that the user’s request is accepted for collaboration?
•	1.2.4.5 — “for any application to the project”?

Should be checked

•	1.2.5 — again, formatting issues.

??????

•	1.2.5.1 “system shall support three different states for the workspaces, namely …, …, ….

Done

•	1.2.5.2 “system shall provide a functionality for collaborators to share materials etc.”. 

Done

•	1.2.5.3 “system shall prevent users who do not collaborate to access private workspaces”. 

Done 

•	1.2.5.4 , the first part is more like a user req as “users shall be able to link the workspace to an upcoming event”. The rest of this req can be deleted… 

Done
•	1.2.6.1 is not necessary I think. 

Done

•	Again, 1.2.6.2, what kind of info?

Done

•	1.2.6.3 “system shall fetch…”

Done

•	1.2.6.4, can be deleted. 

Done

•	Is there any “requirements of the project” part? For example, I am creating project that would specify the requirements or tasks that should be accomplished. Besides, I may also distribute them among the collaborators so that I can keep track of the progress (which is I think done through the milestone within your system)

Check for 1.2.1.7, not sure


