Current URL: https://raw.githubusercontent.com/YouSef-O/linux-administration-labs/main/README.md

# Linux Administration Labs (Kali Linux)

Hands-on Linux administration practice from the Linux Administration course in my SOC training program at IT Gate Academy, plus my own follow-up practice. Everything here was run on a Kali Linux virtual machine as the unprivileged user `kali`, never as root.

## Lab 1 - Files and directories

A 12-task directory lab set by the instructor. I completed tasks 1-11; task 12 (hard links) was marked as optional and skipped.

What the tasks covered:

- Creating a directory tree with `mkdir` and empty files with `touch`
- Brace expansion to create several directories and files in one command
- Moving (`mv`) and copying (`cp`) files with relative paths, the home shortcut `~`, and `cd -` to jump back to the previous directory
- Removing directories and their contents with `rm -r`
- Checking the result of every step with `ls`, `ls -l` and `pwd`

Every step has a terminal screenshot, and I put them together in a PDF walkthrough (one page per task: the task text, the commands I ran, and the screenshot).

## Problems I hit, and what fixed them

These were real errors during the lab, and understanding them was most of the value for me:

- **`cp: cannot stat`** when a wildcard pattern was too long or did not match exactly what was on disk. Fixed by using a shorter glob (`tv_season1*` instead of spelling out the full file name).
- **Case sensitivity.** I created the folder as `videos` in one step and referred to it as `Videos` later, so the path did not exist. Linux treats those as two different names.
- **Typos in paths.** A folder I typed as `vacaion` was not the `vacation` I meant, so every later command on that path failed.
- **Look-alike characters.** One file name contained a digit that looks the same in Arabic and English keyboard layouts, so a retyped name never matched. I worked around it with `cp "$(ls | head -1)" ...` to take the name straight from the directory listing instead of retyping it.

## Environment

- Kali Linux VM, working as user `kali` (non-root, so `sudo` where a task needed it)
- Only the terminal and the file manager; no GUI tools for the tasks themselves

## Files in this repository

### PDF walkthroughs (`pdf/`)

- [Linux Lab 01 - file and directory management (13 pages)](pdf/Linux-Lab-01-Directory-Lab-Yousef-Mohamed.pdf) - one page per task: the task text, the commands I ran, and the screenshot for each step.
- [Linux Admin 1 - Labs 1, 2, 4 and 5 (22 pages)](pdf/Linux-Admin-1-Labs-1-2-4-5-Yousef-Mohamed-Abdelhamid-no-prompt.pdf) - all four labs in one file, each step with its commands and a short note.
- [Linux Admin 1 - Labs 1, 2, 4 and 5, Arabic version (30 pages)](pdf/Linux-Admin-1-Labs-1-2-4-5-Yousef-Mohamed-Abdelhamid-arabic.pdf) - the same four labs with the task text in Arabic.

### Lab source files (`lab-files/`)

- [Linux_Admin_1_Day4.zip](lab-files/Linux_Admin_1_Day4.zip) - the Day 4 lab text (`Lab4.txt`: users, groups and password policy) and the reference sheet image.
- [Linux_Admin_1_Day5.zip](lab-files/Linux_Admin_1_Day5.zip) - the Day 5 lab text (`Lab5.txt`: directory ownership and permissions) and the reference image.

## Next

Continuing the same plan: permissions (`chmod`, `umask`, ownership), users and groups, processes, log reading, and network commands.
