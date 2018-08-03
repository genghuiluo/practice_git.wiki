Welcome to the practice_git wiki!

- [1. Remove a file from a Git repository without deleting it from the local filesystem](https://stackoverflow.com/questions/1143796/remove-a-file-from-a-git-repository-without-deleting-it-from-the-local-filesyste)

``` shell
# For single file:
git rm --cached mylogfile.log
# For single directory:
git rm --cached -r mydirectory
```

- [2. Git fetch remote branch](https://stackoverflow.com/questions/9537392/git-fetch-remote-branch)

```
# For most versions of git:
git checkout --track origin/remote_branch_name
```