## Git Commit Guidelines

1. The first line should always be 50 characters or less and that it should be followed by a blank line. 
 see https://commit.style/
2. Never use `-m "Message"`  alway use `git commit` or even better `git commit -v` to turn on verbose and show the diff betweenthe head commit and what would be committed
3. Prefix commit messages with the area of the system you touched e.g `[Users]` 
4. Write useful messages
5. If your commit message details has to many points it may be a sign to slip into smaller commits
6. Consider putting urls to issue trackers in commit message comments

Examples

```
[Users] Self serve password reset system

Enable Users to reset there own password via token
* Form for requesting reset
* Emailing the user the reset token
* Form for entering Reset Token and new password
* Email user informing them of password change

https://google.com
```

## Squash mistakes

On a feature branch mistakes that where introduced should be squashed into the commit that created the mistake.

**Bad Example **
![Bad Example](https://i.imgur.com/2Andemg.png)

### Methods to fix

1) Amend
If you wish to correct the previous commit with unstagged changes you can commit your changes to the previous commit. 
```	
git add .
git commit --amend -C HEAD -S
git push --force-with-lease
```

2) Rebase
If you wish to do more complex fixes, for example, moving commit order. 

Just the last two commits
```
git rebase @~2 -i
```

Your branch compared to remote develop
```
git rebase origin/develop -i
```

