Functional
* Update CurrentVersion in revision.json & check for completeness
* Integration-test

Merge development to master
* by pull request from develop to master
* normal merge, no squash, no rebase

Merge master to development (master must not be behind develop)
* `git checkout master`
* `git pull`
* `git checkout develop`
* `git merge master`
* `git push`
* Check if master is not behind and not ahead

Create a new tag
* `git checkout master`
* `git pull`
* `git tag v0.8`
* `git push origin v0.8`
* `git tag # Show all tags`

Update revision.json
* insert next version 
* Update CurrentVeriosn

