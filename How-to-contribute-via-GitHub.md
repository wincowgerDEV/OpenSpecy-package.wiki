# How to contribute via GitHub

## Getting started with some video tutorials

* For absolute beginners: https://youtu.be/8Dd7KRpKeaE
* For programmers new to git and GitHub but used to the command line: https://youtu.be/SWYqp7iY_Tc

## Basic requirements

* A GitHub account (https://github.com)
* A git client running on your local computer ([git](https://git-scm.com/downloads), [GitHub desktop](https://desktop.github.com/)); RStudio has some basic git functionality but you may need to resort to the command line for the majority of operations.

## Git terminology

git is a distributed version control system; GitHub is an online platform for git. 

<img src="https://gitbookdown.dallasdatascience.com/img/git_branch_merge.png" width="50%" />

_(Source: [Git & GitHub Tutorial for Scientists: It’s Not Only for Programmers](https://gitbookdown.dallasdatascience.com/))_

| Term | Description |
| --- | --- |
| Commit | Save points (blue dots in the figure above) you can refer to our go back to at a later stage |
| Branch | Another working copy within a repository (shaded bands in the figure above) |
| Checkout | Switching between branches |
| Merge | Adding commits/changes from one branch to another branch |
| Push | Upload local changes (commits) to a remote repository, e.g. on GitHub |
| Pull | Download remote changes from a GitHub repository |
| Fork | Make a traceable and linked remote copy of another repository |
| Clone | Download a complete remote repository to your local disk |
| Pull request | Ask for changes made in your fork to be accepted in the original repository |

## Fork-branch-pull workflow for Open Specy

1. Fork a GitHub repository: navigate to a repository on GitHub and click the Fork button on the top right.
2. Clone the repository locally: `git clone https://github.com/<your user name>/OpenSpecy.git`.
3. Link the local clone to the original remote repository; this is typically called "upstream" repository: `git remote add upstream https://github.com/wincowgerDEV/OpenSpecy.git`.
4. Create a new branch (here called "new_feature", this should be a descriptive name): `git checkout -b new_feature`.\
   _Note: creating branches does not require the command line but may be easily done from the RStudio "git" tab._
5. Make the desired changes to the local repository on this branch and commit those changes: `git commit -m "This is an awesome new feature"`.\
   _Note: commiting can be easily done from the RStudio "git" tab_.
6. Update your local repository with new changes from the upstream repository to avoid merge conflicts later on.
   * Go back to the main branch of your local repository: `git checkout main`. 
   * Pull updates from the upstream repository: `git pull upstream main`.
   * Sync your feature branch with the updated main branch: `git checkout new_feature` and `git merge main`.
   * Push changes to your remote repository: `git push origin new_feature`.\
   _Note: checking out branches, pulling, and pushing changes can be easily done from the RStudio "git" tab_.
7. Open a pull request on GitHub merging your changes with the upstream (original) repository.
8. As long as the pull request is open, new pushes to your feature branch will be automatically added to the pull request. Once the pull request is accepted, you’ll want to pull those changes into your origin (forked repository).
   * Change to main: `git checkout main`,
   * And pull: `git pull upstream main`.
9. Delete your feature branch using the GitHub website or
   * Delete the local branch: `git branch -d new_feature`,
   * And delete the remote: `git push origin --delete new_feature`.

See https://www.tomasbeuzen.com/post/git-fork-branch-pull for all the details.

A test repository is live at https://github.com/wincowgerDEV/sandbox to try out the workflow above without breaking anything.

## Specific rules for Open Specy

* Use the fork-branch-pull workflow described above
* @mention people in issues and pull requests
* Don’t make forks private
* Ask for help

## Further reading
      
* https://gitbookdown.dallasdatascience.com/
* https://git-scm.com/book/en