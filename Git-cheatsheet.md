![](http://assets.osteele.com/images/2008/git-transport.png)

## Manual
### Show full manual page of the git commands
`git help git`

### Show the available git commands
`git <tab>`


## Usage
### Useful GUI tools
`git difftool <filename> ` - GUI version of `git diff <filename>`

`git citool` - Something like `git commit --amend` but in GUI mode

`git mergetool` - Tool to help you fix the merge conflict for the repo.


### Other useful git commands
`.gitignore` - A file where you can list the file extension of which the files you don't want to track. Ex: `*test_1*`

`git tag` - Tag your changes so that you can pull the certain change combination in the future.

`git blame <filename>` - Find listing of the changes in the file.

`git branch --set-upstream local-branch-name origin/remote-branch-name` - Set branch to track remote repo

`git branch -u local-branch-name` - Set branch to track local repo


###  More common git commands
`git add -A ` - State the file change.

`git rm <filename>` - Unstage the changes.

`git commit -m "<commit message>"` OR `git commit --amend`

` git reset HEAD~` - Undo last commit.

`git pull --rebase`

`git push origin HEAD:refs/for/master`


## PyLadies Git Workshop
### Select commits 
`git show <commit ID>`

### Reset
Keep changes: Staged but not committed `git reset --soft HEAD^`

[Default]Keep changes: Not staged `git reset --mixed HEAD^`

Doesn't keep changes, lose all changes. `git reset --hard HEAD`

### Git history
`git reflog`

History with time frame:`git reflog master@{one.hour.ago}`