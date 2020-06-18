# Git Workflow in MCUXpresso
Useful links:
* [mcuoneclipse](https://mcuoneclipse.com/2018/09/30/tutorial-git-with-eclipse/)

MCUXpresso embeds the eGit plug-in for Eclipse.
Here's a simple workflow:
1. Create a repo on GitHub
2. Clone it to local
3. Add repo to MCUXpresso
    1. Switch to Git perspective
    2. Add existing local repo
    3. Browse to the local repo, check .git 
4. Add project to repo
    1. RClick on project -> Team -> Share
    2. Select git
    3. Select repo
5. Set up .gitignore for project
    1. Select project -> far right arrow (up) -> Filters and Customization
    2. Uncheck resources, add `.settings` and `*.launch`
6. Push to remote (terminal)
    1. Refresh terminal
    2. Status 
    3. Add
    4. Commit
    5. Push

Example of `.gitignore` file content:
```
/Debug/
.settings
*.launch
.cproject
.project
```

Working with branches:
1. Close MCUXpresso
2. Create and checkout a branch (terminal)
3. Open MCUXpresso and modify
4. Add, Commit, Push (first push will need the --set-upstream origin, e.g. `git push --set-upstream origin mc_timer`)
