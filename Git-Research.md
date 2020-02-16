# Research: Git as a version management system

Have you ever heard about Git or GitHub? Do you ever wonder how Git stores all the versions of you work? Or have you ever lost time just because you made a mistake somewhere in your project and cannot find your old version of code? No worries, you can find the answers you need in this research.

Jump to:
* [**What is a Version Control System?**](https://github.com/bounswe/bounswe2020group7/wiki/Git-Research-Final#whats-a-version-control-system)
* [**What is Git and Why Do We Use It**](https://github.com/bounswe/bounswe2020group7/wiki/Git-Research-Final#what-is-git-and-why-do-we-use-it)
* [**Basic Terminology**](https://github.com/bounswe/bounswe2020group7/wiki/Git-Research-Final#basic-terminology)
* [**Basic Commands**](https://github.com/bounswe/bounswe2020group7/wiki/Git-Research-Final#basic-commands)
* [**What do these commands do behind the curtains?**](https://github.com/bounswe/bounswe2020group7/wiki/Git-Research-Final#what-do-these-commands-do-behind-the-curtains)
* [**Additional links and References**](https://github.com/bounswe/bounswe2020group7/wiki/Git-Research-Final#what-do-these-commands-do-behind-the-curtains)

## What’s a version control system?
A version control system tracks the history of changes as people and teams collaborate on projects together. Everyone can find out an old version of the project, and the code can be turned back to the earlier versions. They also can answer these questions about a change: Who made it, when was it made, the comments of the developers when these changes were made.

Version control software helps prevent concurrent work from conflicting. So, 2 different developers can make changes to different parts of the same code.

## What is Git and why do we use it?
From the definition of the official website of Git, "Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency."

Git lets developers see the entire timeline of their changes, decisions, and progression of any project in one place. 

Also, it is easy for developers to communicate through Git. 

Branching and merging is also a benefit of Git. With branches, Git can keep multiple streams of work independent from each other while also providing the feature to merge them. So, for any software different branches can be created for the development part and in the end, all branches can be merged.


## Basic Terminology

* Commit: For the perspective of Git, data is a set of snapshots. For every commit or save, Git takes a snapshot of the project to keep track of every modification.

* Repository: A directory that contains the project and some files to communicate with Git.

* Staging Area: A file that stores the information about the changes of your directory. These changes will be the information needed in the next commit.

* Tagging: We can add some tags to our commits. With using these tags the important commits can be remembered. For example, at the end of the development of each version of the software, a tag can be added to remember to the last commit.

* Branching: Branches can be thought of as a series of commits and some pointers that point the latest commit in that series. When a new branch is created, a new pointer is initialized at your current branch. If you make any commit to the new branch the old branch is not affected by this commit.

* Merging: Merging is combining two branches. To merge 2 branches Git creates a new commit and combines 2 branches on that new commit. While merge operation there can be some conflicts. To merge 2 branches all conflicts must be solved.
There are some merge conflict indicators that is explained in the picture 

![merge](https://miro.medium.com/max/1029/1*85tgFL8ylvHNDcQzs50inw.jpeg)


## Basic Commands

`git init` - initializes a repository

`git clone` - copies a repository from a remote source

`git status` - gives you the status of your files in your repository

`git add` - adds changes and creates a staging area

`git commit` - commits your changes, creates an object and gives them an ID.

`git branch branch_name` - creates a branch

`git checkout branch_name` - makes your desired branch active

`git push` - adds your local changes to the remote

`git pull` - takes the updates from your remote

`git merge` - combines two branches

For more commands, you can check this [**link**](https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html)

## What do these commands do behind the curtains?

A Git repository can be viewed as 3 main areas: the working directory, the staging area, and the repository that the commits will be saved.

To make any change in the repository, the first files that have modification must be added to the Staging Area. For each commit, Git stores a snapshot of files with modifications and gives each commit a 7 digit id. Also, each commit has a commit message, it is important to create meaningful messages for each commit.

When you type `git init`, it creates a repository. That resembles the root if a tree:

![1](https://user-images.githubusercontent.com/54734583/74591987-eb522100-502d-11ea-8feb-c043fcb13d93.jpg)

When you `git add` files, it creates a staging area like:

![2](https://user-images.githubusercontent.com/54734583/74592035-70d5d100-502e-11ea-8ce2-f6a5056c6b09.jpg)

When you `git commit`, you see that it gives this commit an id(it is A in the figure but normally it is a long hash, you can check Basic Terminology). Also your default branch(master in the figure) and head branch comes with you along your journey:

![3](https://user-images.githubusercontent.com/54734583/74592041-84813780-502e-11ea-9832-9d354c1ea823.jpg)

Then suppose you made a change and added this change. It creates another staging area on the top of your first commit:

![4](https://user-images.githubusercontent.com/54734583/74592042-85b26480-502e-11ea-80d2-06d1399f7603.jpg)

And when you `git commit`, the head and master branches come with you to your last commit. Also your commit has another id(in the figure it is B):

![5](https://user-images.githubusercontent.com/54734583/74592054-8ba84580-502e-11ea-9af5-2a9178dd281d.jpg)

Now, if you want to make changes but you do not want to mess with your original files, you create a branch. Let's call it feature. The code for that is `git branch branchname`. If you want to continiue with your new branch you need to `git checkout branchname`. Or you can type(in this case of course) `git checkout -b feature` to do both of the tasks in the same line:

![6](https://user-images.githubusercontent.com/54734583/74592043-877c2800-502e-11ea-901a-ed48b9d194f3.jpg)

So that you have a new branch, you can `git add` your changed files:

![7](https://user-images.githubusercontent.com/54734583/74592044-8814be80-502e-11ea-8cc9-b8d8ef05fa29.jpg)

When you `git commit`, this time your selected branch(which is green) goes with this commit and your inactive branch(master, blue) stays where you leave it:

![8](https://user-images.githubusercontent.com/54734583/74592047-8814be80-502e-11ea-8da4-8c850bce0bba.jpg)

Now suppose you made some changes and added them and committed them three times:

`git add files`

`git commit`

`git add files`

`git commit`

`git add files`

`git commit`
 Then your tree should look like this:

![9](https://user-images.githubusercontent.com/54734583/74592048-88ad5500-502e-11ea-98e4-7ac4766310b3.jpg)

Now comes the good part, suppose you want to go back to the point where you left the master branch. All you need to do is `git checkout master`. your master branch becomes active(green) and your feature branch becomes inactive. Remember, head follows you no matter which branch is selected:

![10](https://user-images.githubusercontent.com/54734583/74592049-8945eb80-502e-11ea-83e1-e1b7aa503368.jpg)

You can `git add files` and `git commit` and your tree becomes:

![11](https://user-images.githubusercontent.com/54734583/74592051-8945eb80-502e-11ea-93b5-9a8ce7768e7a.jpg)

And if you think that all changes are okay and you no longer need to seperate them, you can `git merge` and ta-daa, all your changes merge to one last commit:

![12](https://user-images.githubusercontent.com/54734583/74592052-89de8200-502e-11ea-8958-ac3755ff76b5.jpg)

## Additional links and References


https://www.atlassian.com/git/tutorials/what-is-version-control

https://medium.com/analytics-vidhya/git-version-control-system-in-15-minutes-ed60aa9e009a

https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html

https://dev.to/dhruv/essential-git-commands-every-developer-should-know-2fl

https://guides.github.com/introduction/git-handbook/#basic-git

https://git-scm.com