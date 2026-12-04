# Day 5: Git cheat sheet

## Everyday commands
- git status: shows changed files
- git add FILE: stages a file for the next commit
- git commit -m "message": saves a snapshot
- git push: uploads commits to GitHub
- git pull: downloads changes from GitHub

## Branches
- git switch -c NAME: creates and moves to a new branch
- git branch: lists branches, with the current one marked *
- git switch main: moves back to main

## Fixing mistakes
- git pull --rebase: places your commits on top of remote changes
- git log --oneline: shows short commit history

## What I learned (Day 5)
- Git tracks changes as commits, and pushes them to GitHub.
- A branch is a separate line of work, so changes stay off main until merged.
- A pull request is a request to merge a branch, and it can be reviewed first.
- Keep local main in sync with git pull after a merge.
