# Overview
For early versions, we use regular simplified github-flow, that is: each developer has to fork the main repository (we'll call that upstream), then clone that fork (called origin) to his local machine, feature branch are created from the master (upstream/master).

# Flow
0. [[set up|Initial set up]]
1. create a feature-branch from upstream/master:
 *   branch name should start with Jira issue key and short description:  
`MUL-643_BTC_explicit_change_address`
2. implement a feature or fix a bug
3. commit, with following message format:
  * If commit is a hotfix, please use title: `FIX MUL_XXX: description` 
  * If commit introduces a new feature, `MUL_XXX: description` is enough.
  * blank line
  * List of things implemented or fixed with detailed description of what was done and why.
  * Please see https://github.com/Appscrunch/Multy-Core/commit/f6045ce3d83568c2967ede3e83d283f2e440a3f7 for commit message reference.
4. squash all commits of feature-branch into one 
5. push feature branch to the origin.

Then, create a pull request to an appropriate branch (master) of the upstream using github UI.
When a feature or fix is ready to commit (all modifications were reviewed and accepted by reviewers), it should be merged into upstream with big green "Merge pull request" button.

Please note that PR must contain information on what was done and why, basically, if you have a solid commit messages, you can use squashed comment description as PR text.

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
Then add a `upstream` remote:
```
git remote add upstream git@github.com:Appscrunch/Multy-Core.git
```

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

### Adding a remote
```
git remote add <name> <URL>
```
For example, to add upstream:
```
git remote add upstream git@github.com:Appscrunch/Multy-Core.git
```


# Branches
### New Feature
To develop a new feature create a new branch from most recent upstream/master:
```
git fetch upstream/master
git checkout -b MUL-643_BTC_explicit_change_addres FETCH_HEAD
```

### Switch to another task
First, save current progress by committing and pushing into github.
```
git add files-that-are-not-managed-by-git-yet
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
If there is a new fix\feature in upstream/master you want to use in your branch, rebase it:
```
# Don't forget to add new files.
git commit -a
git fetch upstream\master
git rebase -i FETCH_HEAD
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

# Releases
All releases published to stores, should be tagged:
```
git tag <tag_name> <commit> -m "<Tag message>"
git push upstream <tag_name>
```

Where:
* `<tag_name>` should be something like: `release-version-note`, for example: `release-0.1.0-pre-alpha`
* `<commit>` is a commit id,
* `<Tag message>` is an arbitrary human-readable release description.