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

## Next

Continuing the same plan: permissions (`chmod`, `umask`, ownership), users and groups, processes, log reading, and network commands.
