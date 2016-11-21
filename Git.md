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

If you want to save your current branch's state before doing this (just in case), you can do: <br />
`git commit -a -m "Saving my work, just in case"`<br />
`git branch my-saved-work`

### How to remove local (untracked) files from the current Git branch?

Step 1 is to show what will be deleted by using the -n option:

`git clean -f -n`<br />
Clean Step - beware: this will delete files:<br />

`git clean -f`<br />
* To remove directories, run git clean -f -d or git clean -fd
* To remove ignored files, run git clean -f -X or git clean -fX
* To remove ignored and non-ignored files, run git clean -f -x or git clean -fx

### How to undo merged branch
`$ git revert -m 1 [sha_of_C9]`

[https://git-scm.com/blog/2010/03/02/undoing-merges.html](https://git-scm.com/blog/2010/03/02/undoing-merges.html)