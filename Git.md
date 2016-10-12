### How to add and commit changes?
`git add -A && git commit -m <my comment>`

### Git add vs commit vs push?


### How to create new local branch?
`git branch <new local branch name>`

### How to remove local and remove branch?
_local_

`git branch -d branch_name`
> Note: The -d option is an alias for --delete, which only deletes the branch if it has already been fully merged in its upstream branch. You could also use -D, which is an alias for --delete --force, which deletes the branch "irrespective of its merged status."

_remote_

As of Git v1.7.0, you can delete a remote branch using

`$ git push origin --delete <branch_name>`

which is easier to remember than

`$ git push origin :<branch_name>`

### How to reset you local copy to remote branch?<br />
`git fetch origin`<br />
`git reset --hard origin/master`