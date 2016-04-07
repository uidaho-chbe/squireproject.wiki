Using Git and GitHub

We'll be using the branching model for our project on GitHub. In this model, everyone works within the same repository, but on different branches. Users should NEVER be working no branch "master", only on other branches. This allows users to make their own commits on branches, and all other users easily see it and compare. When it comes time to integrate these changes into master, the user simply goes to their branch on GitHub and clicks "Create Pull Request". Some commands for stuff follows below:

Get the repository - git clone git@github.com:uidaho/squireproject.git
  - This will clone squireproject to a folder "squireproject" in your working directory.
  - The branch master is automatically checked out (checked out refers to the active working branch)


Working with branches:
  Switch branch: git checkout [branch-name]
  Create new branch: git branch [branch-name]
    - note that this creates the branch starting from the currently active branch
    - Also this doesn't checkout the branch
    - Shortcut: `git co -b [branch-name]` will create and checkout a branch
  
Switch to your branch - git co -b [your-branch-name]
  - This is the branch you should be working on, either your username, or you can title the branch to reflect the changes you'll be making

Pushing Changes:
    First, add all files: git add -u
    Next, commit those changes: git commit
        - type in a title, then press enter twice and type the description
    Now your changes are on your branch, but only locally, now push:
        git push origin [branch-name]