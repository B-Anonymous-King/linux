# Linux Study Notes & Cheat Sheet

This repository contains systematic study notes and a comprehensive cheat sheet for basic Linux operations, covering navigation, file manipulation, and permissions.

## 📚 Table of Contents
1.  [Day 1: Basics and Navigation](Day1_Basics_and_Navigation.md)
2.  [Day 2: File Operations](Day2_File_Operations.md)
3.  [Day 3: Viewing and Comparing Content](Day3_Viewing_and_Comparing.md)
4.  [Day 4: Permissions and Ownership](Day4_Permissions_and_Ownership.md)

---

## 🐧 Comprehensive Linux Cheat Sheet

### System & User Identity
| Command | Description | Notes |
| :--- | :--- | :--- |
| `whoami` | Displays current username. | |
| `id` | Shows UID, GID, Groups. | |
| `sudo` | SuperUser DO. | Execute as Admin/Root. |
| `pwd` | Print Working Directory. | Shows current location. |

### Navigation
| Command | Description |
| :--- | :--- |
| `cd dir` | Change directory to `dir`. |
| `cd ..` | Go up one level (parent). |
| `cd ~` | Go to Home directory. |
| `cd /` | Go to Root directory. |

### File Operations
| Action | Command | Recursive Flag? | Notes |
| :--- | :--- | :--- | :--- |
| **Create File** | `touch file` | No | Creates empty file. |
| **Create Folder** | `mkdir dir` | No | |
| **Copy** | `cp src dest` | **Yes (`-r`)** | `cp -r` for folders. |
| **Move/Rename** | `mv old new` | No | |
| **Delete File** | `rm file` | No | Permanent deletion. |
| **Delete Folder** | `rm -r dir` | **Yes (`-r`)** | |
| **Force Delete** | `rm -rf dir` | **Yes (`-rf`)** | **DANGEROUS**. |

### Viewing & Comparing
| Command | Description | Flags |
| :--- | :--- | :--- |
| `cat file` | View all content. | `-n` (line numbers) |
| `head file` | View beginning. | `-n#` (lines), `-c#` (bytes) |
| `tail file` | View end. | `-n#` (lines), `-c#` (bytes) |
| `diff f1 f2` | Compare files. | `-r` (recursive for dirs) |

### Permissions & Ownership
| Command | Action | Example |
| :--- | :--- | :--- |
| `chown` | Change Owner | `sudo chown user:group file` |
| `chmod` | Change Mode | `chmod 755 file` or `chmod u+x file` |

**Numeric Permissions:**
*   **7** (rwx): Full Control
*   **6** (rw-): Read & Write
*   **5** (r-x): Read & Execute
*   **4** (r--): Read Only
*   **0** (---): No Access

---

## 💡 Key Takeaways & Common Doubts

*   **Home vs. Root**:
    *   `~` (Tilde) is **Home** (e.g., `/home/user`).
    *   `/` (Slash) is **Root** (the base of the entire system).
*   **Recursive Flags**:
    *   `cp` and `rm` use lowercase **`-r`**.
    *   `ls`, `chown`, and `chmod` often use uppercase **`-R`** (though `ls` accepts both, `-R` is standard for recursive listing).
*   **Safety**:
    *   `rm` is permanent. Use `rm -i` for a safety prompt.
    *   Be extremely careful with `rm -rf`, especially with absolute paths.
*   **Scripts**:
    *   A text file won't run as a program until you give it execute permission: `chmod +x script.sh`.
    *   Always include the shebang (e.g., `#!/bin/bash`) at the top.
*   **Hidden Files**:
    *   Any file starting with a dot (`.`) is hidden. Use `ls -a` to see them.
