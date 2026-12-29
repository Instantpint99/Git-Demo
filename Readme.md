1. git init : powers your folder to be managed by git and initializes a new empty repository. It also create a .git folder
that has all the relevant logic to manage the versions of repository.

2 working area: There can be a bunch of files that are not currently handled by git. It means 
the changes done or to be done to these files are not managed by git yet. A file which is in working
area is not considered as a part of the staging area.when we do git status and we see the bunch of untracked files 
these files are called to be in the working area.

3. staging area: These are the files which are going to be the part of the next version that we will create.
This staging area is the place where git knows what changes will be done from the last version to the next version.
    -> To add in the staging area(from working area) we use git add command. ex : git add file_name
    -> To remove from the staging area (to working area) we use git rm --cached command. ex : git rm --cached file_name

4. Repository area: This is the place where all the previous versions detail are stored in the repository.

5. commit: It is a particular version of the Project.It captures the changes done to the project and creates a version of the project

6. git commit: It registers the stageing changes to a commit.

7. git log : It shows the history of the project ( all the commits of the repository).

8. git restore : it removes all file changes from the staging area to be committed. This can be useful , if we 
did some dirty piece of code and now no more want it . Instead of deleting every change line by line, we can 
restore it or you can say restore last clean version of the file.
 ex: git restore file_name (to discard the changes)
 ex: git add file_name  ( to again add the file to the staging area as it was moved to working area due to some changes)

9. git restore --staged file_name (to discard the changes from the staging area which are going to be the part of the next commit and remove the changes from the file and move it back to the working area )

// working area vs staging area : working area is like a rough sheet where we do rough work and staging area is like a answer sheet where we do the final work

// git rm vs git restore : git rm is used to remove files from the working area and staging area to the untracked area whereas git restore is used to remove changes from the staging area to the working area.

10. git commit -m <your commit msg> :  if we want to commit the changes without opening the vim or any text editor to add the changes we can use git commit -m (msg to add as the commit message)

11. git remote : It lists down all the remote connection names 

Remote connection : It helps you to link 2 git repositories for uploading and downloading the changes from each otherwise

12. git remote add <name of the remote> <link of the repo> : This command helps us to add a new link to the 
            remote repository and give a new name to it.

13. git remote rm <name of the remote> : This command helps us to remove the remote connection.

14. git remote rename <oldname> <newname> : This command helps us to rename the remote connection.

// Note : The name of the remote connection (can be anything) is always used to establish the connection between the local repository and the remote repository


15. git remote set-url <name of the remote> <link of the repo> : This command helps us to change the link of the remote connection.

16. git add <file1> <file2> <file3> : This command adds multiple files to the staging area.

17 git add . : This command adds all the files to the staging area

18. git pull <remote name> <branch name> : downloads the latest changes from the branch of the remote repository to the local repo. ex : git pull origin main

##### Recommended practice to follow :
    -> make changes 
    -> git add file_name
    -> git commit -m "your commit msg"
    -> git push

