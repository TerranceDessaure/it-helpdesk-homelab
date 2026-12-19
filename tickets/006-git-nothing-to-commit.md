# Ticket #006: Git said "nothing to commit" after adding files

**Category:** Tools / Git
**Priority:** Low

## Problem
After copying new docs, tickets, and screenshots and running `git add .` and `git commit`, Git replied **"nothing to commit, working tree clean"**, and nothing changed on GitHub.

## Diagnosis
- The terminal was **Git Bash** (MINGW64), not PowerShell.
- `cd $HOME\Documents` returned **"bash: cd: too many arguments"**. Bash doesn't accept Windows-style backslash paths, so the `cd` failed.
- Because of that, `git clone` ran inside the extracted zip folder. The prompt showed a nested path:
  `~/Desktop/it-helpdesk-homelab/it-helpdesk-homelab (main)`
- The clone (inner folder) only had the old README. The new files were in the outer folder, so Git saw no changes.

## Root Cause
The new files were copied into a different folder from the cloned Git repository.

## Resolution
From inside the cloned repo (inner folder):
```bash
cp -r ../README.md ../docs ../tickets ../screenshots .
git status        # new files now listed
git add .
git commit -m "Update repo with DC01 build notes, tickets, and screenshots"
git push
```
GitHub updated.

## Prevention / Notes
- Git Bash uses forward slashes: `cd ~/Documents`.
- Check the prompt or `pwd` to confirm the current folder before running Git commands.
- `git status` is the first diagnostic. It shows exactly what Git can see.
