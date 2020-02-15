# Research: Git as a version management system

Have you ever heard about Git or GitHub? Do you ever wonder how Git stores all the versions of you work? Or have you ever lost time just because you made a mistake somewhere in your project and cannot find your old version of code? No worries, you can find the answers you need in this research.

Jump to:
* What is a Version Control System?
* What is Git
* Basic Commands
* Basic Terminology
* What do these commands do behind the curtains?

## What’s a version control system?
A version control system tracks the history of changes as people and teams collaborate on projects together. Everyone can find out an old version of the project. They also can answer these questions about a change: Who made it, when was it made, the comments of the developers when these changes were made.

## What is Git and why do we use it?
From the definition of the official website of Git, "Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency."

Git lets developers see the entire timeline of their changes, decisions, and progression of any project in one place. Also, it is easy for developers to communicate through Git.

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

## What do these commands do behind the curtains?

When you type `git init`, it creates a repository. That resembles the root if a tree:

![1](https://user-images.githubusercontent.com/54734583/74592713-13914e00-5035-11ea-8ef3-b0816f97976b.jpg)


When you `git add` files, it creates a staging area like:

![2](https://user-images.githubusercontent.com/54734583/74592760-ac27ce00-5035-11ea-9649-6f080714b0b2.jpg)

When you `git commit`, you see that it gives this commit an id(it is A in the figure but normally it is a long hash, you can check Basic Terminology). Also your default branch(master in the figure) and head branch comes with you along your journey:

![3](https://user-images.githubusercontent.com/54734583/74592761-acc06480-5035-11ea-9780-225c7d57313f.jpg)

Then suppose you made a change and added this change. It creates another staging area on the top of your first commit:

![4](https://user-images.githubusercontent.com/54734583/74592762-ad58fb00-5035-11ea-93a2-d348b2cf98c4.jpg)

And when you `git commit`, the head and master branches come with you to your last commit. Also your commit has another id(in the figure it is B):

![5](https://user-images.githubusercontent.com/54734583/74592763-adf19180-5035-11ea-9c1a-44c515472944.jpg)

Now, if you want to make changes but you do not want to mess with your original files, you create a branch. Let's call it feature. The code for that is `git branch branchname`. If you want to continiue with your new branch you need to `git checkout branchname`. Or you can type(in this case of course) `git checkout -b feature` to do both of the tasks in the same line:

![6](https://user-images.githubusercontent.com/54734583/74592764-adf19180-5035-11ea-8473-64e977cdd99e.jpg)

So that you have a new branch, you can `git add` your changed files:

![7](https://user-images.githubusercontent.com/54734583/74592765-ae8a2800-5035-11ea-91be-964cdd1d0c1c.jpg)

When you `git commit`, this time your selected branch(which is green) goes with this commit and your inactive branch(master, blue) stays where you leave it:

![8](https://user-images.githubusercontent.com/54734583/74592767-af22be80-5035-11ea-8a83-5218ad79366a.jpg)

Now suppose you made some changes and added them and committed them three times:

`git add files`

`git commit`

`git add files`

`git commit`

`git add files`

`git commit`
 Then your tree should look like this:

![9](https://user-images.githubusercontent.com/54734583/74592768-af22be80-5035-11ea-82ae-d085c38277f3.jpg)

Now comes the good part, suppose you want to go back to the point where you left the master branch. All you need to do is `git checkout master`. your master branch becomes active(green) and your feature branch becomes inactive. Remember, head follows you no matter which branch is selected:

![10](https://user-images.githubusercontent.com/54734583/74592769-afbb5500-5035-11ea-983d-1b98d2cd0637.jpg)

You can `git add files` and `git commit` and your tree becomes:

![11](https://user-images.githubusercontent.com/54734583/74592770-b053eb80-5035-11ea-8d4c-0017c1f91b4c.jpg)

And if you think that all changes are okay and you no longer need to seperate them, you can `git merge` and ta-daa, all your changes merge to one last commit:

![12](https://user-images.githubusercontent.com/54734583/74592772-b0ec8200-5035-11ea-8dd1-a8c99dd03777.jpg)
