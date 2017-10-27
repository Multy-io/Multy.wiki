We use regular github workflow, that is: each developer has to fork the main repository (we'll call that upstream), then clone that fork (called origin) to his local machine.

Locally, developer creates a feature-branch, implements a feature or fixes a bug, commits, pushes (to his own fork).
Then, create a pull request to an appropriate branch of the upstream using github UI.
When a feature or fix is ready to commit (all modifications were reviewed and accepted by reviewers), it should be merged into upstream with big green "Merge pull request" button.

To develop a new feature on top of the merged one, developer has to update his local copy with changes from upstream (in case if feature branches are started from master):
```
git checkout master
git pull upstream/master
```
Then create a feature-branch from local master and repeat the cycle.