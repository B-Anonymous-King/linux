# Day 1: Basics and Navigation

## Introduction
In Linux, almost everything is treated as a file. Mastering basic navigation and file system understanding is the foundation for using the system.

**Context:** In the LabEx environment, your default working directory is often `/home/labex/project`, while your home directory is `/home/labex`.

## The Linux File System
Linux uses a **hierarchical file system**, resembling a tree.
*   **Root (`/`)**: The base of the tree. All other directories branch from here.
*   **Home (`~`)**: The personal directory for the current user. For user `labex`, this is `/home/labex`.

## Key Commands

### 1. Check Your Location (`pwd`)
**pwd** stands for **P**rint **W**orking **D**irectory.
```bash
pwd
# Output example: /home/labex/project
```

### 2. Identify Yourself (`whoami`, `id`)
*   `whoami`: Displays the username of the current user.
*   `id`: Shows user identity tags (UID), group IDs (GID), and group memberships.
    *   **UID 0** usually belongs to `root` (the SuperUser/Administrator).
    *   Linux is **case-sensitive** (`echo` is different from `ECHO`).

### 3. Listing Contents (`ls`)
The `ls` command lists files and directories.
*   `ls`: Basic list of visible files.
*   `ls -l`: **Long** format. Shows permissions, owner, size, and modification date.
*   `ls -a`: **All** files. Shows hidden files (names starting with `.`).
*   `ls -la`: Combines `-l` and `-a`.
*   `ls -R`: **Recursive** list. Shows contents of the current folder AND all subfolders.
    *   *Note:* `ls -R` (uppercase) is for recursive listing, whereas other commands like `cp` use `-r` (lowercase).

### 4. Changing Directories (`cd`)
*   `cd project`: Move into the folder named "project" (Relative path).
*   `cd ..`: Move **up** one level to the parent directory.
*   `cd ~`: Shortcut to go to your **Home** directory.
*   `cd /`: Go to the **Root** directory.
*   `cd /home/labex/project`: Move using an **Absolute path** (starting from root).

## Key Takeaways
*   **Paths**:
    *   **Absolute**: Starts from root `/` (e.g., `/home/labex/project`).
    *   **Relative**: Starts from current location (e.g., `project` or `..`).
*   **Hidden Files**: Files starting with `.` (e.g., `.bashrc`) are hidden by default.
