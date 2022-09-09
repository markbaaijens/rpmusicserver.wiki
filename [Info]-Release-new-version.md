Functional
* check `revision.json` for completeness 
* integration-test

Merge `develop` to `master`
* by pull request from `develop` to `master`
* Title: _Merge from develop to master for release v0.8_
* **Regular merge! No squash, no rebase!!!**

Merge the merge-commit in `master` to `develop`
* `git checkout master`
* `git pull`
* `git checkout develop`
* `git pull`
* `git merge master`
* `git push`
* Check if master is not behind and not ahead

Create a new tag
* `git checkout master`
* `git pull`
* `git tag v0.8`
* `git push origin v0.8`
* `git tag # Show all tags`

Update `revision.json` in `development`
* insert next version 
* update CurrentVersion

Cleanup local branches
* `git checkout master && git remote prune origin && git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -D && git fetch && git pull`