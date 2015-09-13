## Git Tutorial

This tutorial will show you how to upload and download files.


**Note:** Before you upload any files to GitHub, remember to do a pull request. If your local repository is not up-to-date with the latest changes from the online repository (missing or outdates files) then GitHub will not let you push new changes until you've done a git PULL.

###PULL 
```
git pull
```
This will update your local repository with all the newest updates from the online git repository.

Here is how to upload files to GitHub

###PUSH
Following these four steps for a push request.
```
git status
```
This will check the status of your files (whether it is committed or committed) in your local folder.

```
git add <filename>
```
For example: 
```git add xbeechat.js```

To add a new file to the git repository you need to add it first.
You only need to do this once for each file.

```
git commit -m <message>
```
For example: ```git commit -m "Aha"```
This command will commit any changes made in any files to your local repository (NOT ONLINE git repository)
The message should be about what changes you have made in the files.

```
git push
```
This will push your changes to the online git repository. You do this after you have committed them on your local repository first. 
