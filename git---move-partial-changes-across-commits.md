Say you have `file1` changed in a few last commits.  

If you want to merge the changes into one commit you have to:
- `git log -p -- file1`
- `git rebase -i <SHA1>` `SHA1`-1 for merge going down up to `SHA1`
- mark the SHA1 having the change on `file1` `e`
- it will stop rebasng on that `SHA1`
- `git reset HEAD~1` and add first changes on the `file1` then others
- at the end rebase and squash the changes on a `file1` to have one commit 
