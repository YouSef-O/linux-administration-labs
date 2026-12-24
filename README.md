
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

### Selected screenshots

These Lab 1 screenshots are in step order.

#### Step 1 - Create the project directory and plan files

![Lab 1 step 1 terminal screenshot](images/lab1-step-01.png)

#### Step 2 - Create the episode files

![Lab 1 step 2 terminal screenshot](images/lab1-step-02.png)

#### Step 5 - Build the my_bestseller directory tree

![Lab 1 step 5 terminal screenshot](images/lab1-step-05.png)

#### Step 7 - Move the first two chapters into editor

![Lab 1 step 7 terminal screenshot](images/lab1-step-07.png)

#### Step 9 - Final listing in vacation

![Lab 1 step 9 final directory listing](images/lab1-step-09.png)

#### Step 10 - Copy chapters 5 and 6 by pattern

![Lab 1 step 10 terminal screenshot](images/lab1-step-10.png)

#### Step 11 - Remove the lab files and return home

![Lab 1 step 11 terminal screenshot](images/lab1-step-11.png)

## Environment

- Kali Linux VM, working as user `kali` (non-root, so `sudo` where a task needed it)
- Only the terminal and the file manager; no GUI tools for the tasks themselves

## Files in this repository

### PDF walkthroughs (`pdf/`)

- [Linux Lab 01 - file and directory management (13 pages)](pdf/Linux-Lab-01-Directory-Lab-Yousef-Mohamed.pdf) - one page per task: the task text, the commands I ran, and the screenshot for each step.

The selected terminal screenshots are embedded above and stored in `images/`.

## Next

Continuing the same plan: permissions (`chmod`, `umask`, ownership), users and groups, processes, log reading, and network commands.
