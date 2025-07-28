Say you have `file1` changed in a few last commits.  

If you want to merge the changes into one commit you have to:
- `git log -p -- file1`
- `git rebase -i <SHA1-1>` `SHA1-1` for the merge going down up to `SHA1`
- mark the `SHA1` having the change on the `file1` `e`
- git will stop rebasing on the `SHA1`
- `git reset HEAD~1`
- `git add file1; git commit -s file1`
- then repeat for the other files

You end up here with two commits, on a `file1` and the remaining. **Split** is done
 
- `git rebase --continue`
- then see the history, rebase and squash the changes on a `file1` to have one commit 
