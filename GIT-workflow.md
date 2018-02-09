# Overview
For early versions, we use regular simplified github-flow, that is: each developer has to fork the main repository (we'll call that upstream), then clone that fork (called origin) to his local machine, feature branch are created from the master (upstream/master).

# Flow
0. [[set up|set up]]
1. create a feature-branch from upstream/master:
 *   branch name should start with Jira issue key and short description: `MUL-643_BTC_explicit_change_address`
2. implement a feature or fix a bug
3. commit
 * Please see https://github.com/Appscrunch/Multy-Core/commit/f6045ce3d83568c2967ede3e83d283f2e440a3f7 for commit message reference.
4. squash all commits of feature-branch into one (this can be done later in GitHub UI when merging a PR into master)
5. push feature branch to the origin.

Then, create a pull request to an appropriate branch (master) of the upstream using github UI.
When a feature or fix is ready to commit (all modifications were reviewed and accepted by reviewers), it should be merged into upstream with big green "Merge pull request" button or "Squash and merge" if there are multiple commits in PR.

# [[Initial set up|Initial set up]]
To start working on a project, fork corresponding Appscrunch project using GitHub UI.
Then, clone forked project into your machine with:
```
git clone <url>
```
For example:
```
git clone git@github.com:Appscrunch/Multy-Core.git
```
Then add a `upstream` remote as described in [[Adding a remote|Adding a remote]]. 

# Remotes
We are using following remotes:
```
origin # your personal fork of the corresponding Appscrunch project, like
upstream # Appscrunch project
<other> # you might add a remote to share your pull work from others.
```
To list all remotes, do:
```
git remote -v
```
You should see something like:
```
origin	git@github.com:Enmk/Multy-Core.git (fetch)
origin	git@github.com:Enmk/Multy-Core.git (push)
pasha	https://github.com/PashaKlybik/Multy-Core.git (fetch)
pasha	https://github.com/PashaKlybik/Multy-Core.git (push)
upstream	git@github.com:Appscrunch/Multy-Core.git (fetch)
upstream	git@github.com:Appscrunch/Multy-Core.git (push)
```

### [[Adding a remote|Adding a remote]]
```
git remote add <name> <URL>
```
For example, to add upstream:
```
git remote add upstream git@github.com:Appscrunch/Multy-Core.git
```


# Branches
### New Feature
To develop a new feature on top of the master, developer has to update his local copy with changes from upstream (in case if feature branches are started from master):
```
git fetch upstream/master
git checkout -b MUL-643_BTC_explicit_change_addres FETCH_HEAD
```

### Switch to another task
First, save current progress by committing and pushing into github.
```
git commit -a
git push origin HEAD
```
Now switch to another task:
To start a new task, please follow instructions in 'New feature'.
Or switch to existing task:
```
git checkout branch-name
```

### Update current branch to be up to date with master
If there is a fix\feature you want to use in your branch, update it with the most recent version from upstream:
```
# Don't forget to add new files.
git commit -a
git fetch upstream\master
git rebase -I FETCH_HEAD
```

### Submitting your work for a review
First, make sure that all the files you want in a review are added and committed. Then, submit your work to a GitHub, with:
```
git push origin HAED
```
Go to GitHub UI and create a pull request.


#### Modifying PR
```
# Edit files according to a review
git commit -a
git push origin HEAD -f # updates a PR automagically.
```