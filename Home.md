# Welcome to the FishOn wiki!
This is for the people who do not understand how git works but want to contribute to this abomination.


### 1. Setup Git
First of all, setup git on your machine. Follow a tutorial or something.


### 2. Setup this Repo on Your Machine
- Right click on your desktop, and select `Open with Git Bash`
- Execute the following command in the opened terminal: `git clone https://github.com/OrionShinesBright/FishOn.git`
This should give you a `FishOn` folder on your desktop that contains all the files in this repository at the time of copying.

### 3. Setup your Own Branch
In git, we dont just all start working on the same exact thing. Imagine 3 people editing the same google doc. That would be chaotic, and messy. Instead, everyone works in their own `Branch`.
The branch that is the final product is named as the `main`. We DO NOT directly interact with `main`.
For example, you are a chad, and want your branch to be named `chad`, then:
- Create the branch on your machine: `git branch chad`
- Switch to the new branch: `git checkout chad`
Congrats! You now have your own branch!!
Now you will work in peace, and `add` and `commit` changes to your branch, chad.
BUT........ how?

### 4. Adding and Committing Changes:
Suppose you have to create a new file like `Lol.txt` and have also needed to change the pre-existing file `README.md`.
Of course! Go ahead!! Do it in Notepad or VS or VS Code, or whatever floats your boat.
But what about git?? Git is a version controller. It only helps you with mantaining changes. For that to work, you have to let git know that there has been a change.
- Run the command `git add Lol.txt README.md` to add the changes to your local git.
- If there are too many files with changes, then run `git add .` and this tells git to add all changes in the current folder.
- Once the changed files are added, we must commit them as `git commit -m "Changed README.md, Added Lol.txt"`, this -m "" portion is a message that labels what you have changed. Try to stay to the point while writing these.

### 5. Pushing to this Repo:
So far, you have only changed and committed your changes to your local machine's git repo. Now, we must push these to your branch on this github repo.
The only difference is that git is local (offline), while github is global (online).
- Run the command `git push origin chad`, to push your local commits to the `chad` branch
- Open `https://github.com/OrionShinesBright/FishOn.git` to see if everything is ok

### 6. Pull Requests:
On the github repo, change your branch to chad. Just open ypour eyes, trust me, its there.
EZ stuff. Normally when you push to a branch, github automatically is like "YOOOOO!!! this stuph cooollllll boiiiiiii!!!! Wanna add this to the master branch or something?? cuz you deserve to be part of the final product and not just rot in your chad branch!!"
It will give you a button that says something like "Compare and Pull Request" or something. If not, go onto the `Pull Requests` tab and open one manually.
Confirm the pull request, and leave the rest to me. I will merge it if stuff works! LESSSGOOOOO

