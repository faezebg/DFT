# Git Repository Setup

This project is ready for GitHub publishing. Follow these steps locally after installing Git.

## Recommended commit history
1. Initialize the repository and commit the current project files.
2. Add a README file and commit documentation.
3. Add `.gitignore` and commit repository housekeeping.

## Commands to run
```powershell
cd "c:\Users\Nine\Downloads\git\DFT"
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
git add -A
git commit -m "chore: initial project import"

git add README.md
 git commit -m "docs: add project overview and setup guide"

git add .gitignore
 git commit -m "chore: add repository ignore rules"
```

## Publish to GitHub
1. Create a new repository on GitHub.
2. Follow GitHub's instructions to add the remote and push:
```powershell
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

## If Git is not installed
- Download and install Git from https://git-scm.com/.
- Then run the commands above in PowerShell or Git Bash.
