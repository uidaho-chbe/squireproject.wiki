Hopefully this page will help you avoid this:

<img src="https://i.imgur.com/lXtZnV2.png" alt="Drawing" height="400px"/>

Let's give it a try :)
# Using Git and GitHub

We'll be using the branching model for our project on GitHub. In this model, everyone works within the same repository, but on different branches. Users should NEVER be working no branch "master", only on other branches. This allows users to make their own commits on branches, and all other users easily see it and compare. When it comes time to integrate these changes into master, the user simply goes to their branch on GitHub and clicks "Create Pull Request". Some commands for stuff follows below:

### Get the repository 
- `git clone git@github.com:uidaho/squireproject.git`
  - This will clone squireproject to a folder "squireproject" in your working directory.
  - The branch master is automatically checked out (checked out refers to the active working branch)


### Working with branches:
- Switch branch: `git checkout [branch-name]`
- Create new branch: `git branch [branch-name]`
  - note that this creates the branch starting from the currently active branch
  - Also this doesn't checkout the branch
  - Shortcut: `git checkout -b [branch-name]` will create and checkout a branch

### Pushing Changes:
1. First, add all files: `git add -u`
2. Next, commit those changes: `git commit`
  - type in a title, then press enter twice and type the description
3. Now push your changed branch: `git push origin [branch-name]`

### To update your branch with changes from master:
Use case: A pull request has been merged into master, and you want to update your branch with those changes! (Hint: this should be done regularly)

0. If you have changes, stash them: `git stash`
1. Checkout master: `git checkout master`
2. Fetch to update all references for remote branches: `git fetch`
3. Pull remote changes from remote master branch into your master branch: `git pull`
4. Move back to your branch: `git checkout [your-name-branch]`
5. Update your branch with all changes from master: `git rebase origin/master`
  - If you get an error saying "Merge Conflict", prepare for some fun. This happens when you've edited a file on your branch, that was also modified on the master branch. You'll need to resolve these conflicts. [Here is a great resource](https://githowto.com/resolving_conflicts) on resolving conflicts. Don't hesitate to reach out to @boss2849 if you need help!
6. Reapply the stashed changes, bringing your branch back to where it was: `git stash apply`
  - You can also encounter merge conflicts here, same game as in the previous point.