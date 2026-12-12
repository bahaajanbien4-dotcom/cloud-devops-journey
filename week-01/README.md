# Week 01 – Linux basics and Git setup

**Dates:** 6 – 12 December 2026
**Phase:** Phase 1: Linux & networking foundations

## What I learned
- How the Linux file system is organised and how to move around it
- The difference between the Linux home folder (`~`) and the Windows drive mounted in WSL (`/mnt/c/`)
- Creating, copying and listing files and folders from the command line
- Finding files and folders with `find`
- The basic Git workflow: `init` → `add` → `commit` → `push`, and connecting a local folder to a GitHub repository

## Commands I practised
```bash
pwd                          # show the current folder
cd <path>                    # change folder
ls -la                       # list all files, including hidden ones, with details
ls -lt                       # list files sorted by time, newest first
touch report.txt             # create an empty file
mkdir backup                 # create a folder
cp report.txt report-copy.txt   # copy a file
cp report.txt backup/        # copy a file into a folder
cp -r backup backup2         # copy a folder and everything inside it
find /mnt/c/Users -maxdepth 5 -iname "*name*" -type d 2>/dev/null   # search for folders by name

git init                     # start tracking a folder with Git
git status                   # see what changed
git add .                    # stage all changes
git commit -m "message"      # save a snapshot
git remote add origin <url>  # connect to a GitHub repository
git push -u origin main      # upload to GitHub (first time)
git push                     # upload later changes
```

## Lab / exercise
1. Created a practice folder `lab2` and used `touch`, `mkdir` and `cp` to create and copy files and folders.
2. Located two existing web projects on the Windows drive with `find` and published them to GitHub:
   [sahm-motors](https://github.com/bahaajanbien4-dotcom/sahm-motors) and
   [mihmas-coffee](https://github.com/bahaajanbien4-dotcom/mihmas-coffee).
3. Before publishing, checked that `.gitignore` excludes `.env` and `node_modules`, and that `.env.example` holds no real secrets.
4. Published my portfolio website with GitHub Pages:
   [bahaajanbien4-dotcom.github.io](https://bahaajanbien4-dotcom.github.io/).

## Problems I hit and how I fixed them
| Problem | Cause | Fix |
|---|---|---|
| `cp: -r not specified; omitting directory` | `cp` copies files only by default | Use `cp -r` to copy a folder |
| `cp: target 'ls': No such file or directory` | Typed two commands on one line, so `ls` was read as the destination | One command per line |
| `cd: ... No such file or directory` | Used a placeholder instead of the real Windows user name | Found the real path with `find` |
| `Repository not found` on `git push` | The repository did not exist on GitHub yet | Created it on GitHub first, then pushed again |
| `Invalid username or token` on `git push` | GitHub does not accept account passwords for Git | Used a Personal Access Token instead |
| `unzip: command not found` | Tool not installed and `sudo` password forgotten | Used `python3 -m zipfile -e` instead |

## Next week
- Continue Linux: permissions (`chmod`, `chown`), users and groups
- Reset the Ubuntu password so I can use `sudo`
