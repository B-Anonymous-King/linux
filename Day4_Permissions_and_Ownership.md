# Day 4: Permissions and Ownership

## System and User Identity
Before managing permissions, it is important to understand user identity.
*   **`whoami`**: Current username.
*   **`id`**: User/Group IDs.
*   **`sudo`**: "SuperUser DO". Executes commands with administrative (root) privileges.

## File Ownership (`chown`)
Every file in Linux belongs to a **User** and a **Group**.
*   **Command**: `chown` (Change Owner).
*   **Requirement**: Usually requires `sudo` to give away ownership.

| Command | Description | Example |
| :--- | :--- | :--- |
| `chown user:group file` | Changes both owner and group. | `sudo chown root:root file.txt` |
| `chown user file` | Changes only the owner. | `sudo chown labex file.txt` |
| `chown -R user:group dir` | **Recursive**: Changes owner for folder and contents. | `sudo chown -R root:root /var/www` |

## File Permissions (`chmod`)
Permissions determine who can **Read (r)**, **Write (w)**, and **Execute (x)** a file.

### Permission Structure (`ls -l`)
Example output: `-rw-rw-r--`
1.  **Type**: First char (`-` = File, `d` = Directory).
2.  **Owner**: Next 3 chars (e.g., `rw-`).
3.  **Group**: Next 3 chars (e.g., `rw-`).
4.  **Others**: Last 3 chars (e.g., `r--`).

### Changing Permissions

#### Method A: Numeric Notation (Octal)
Calculate permissions by adding values:
*   **Read (r)** = 4
*   **Write (w)** = 2
*   **Execute (x)** = 1
*   **None (-)** = 0

**Common Examples**:
*   **7** (4+2+1): Read, Write, Execute.
*   **6** (4+2): Read, Write.
*   **5** (4+1): Read, Execute.
*   **755**: Owner (7), Group (5), Others (5).
*   **700**: Owner (7), Group (0), Others (0).

**Command**: `chmod 755 filename`

#### Method B: Symbolic Notation
Syntax: `[Who][Action][Permission]`

*   **Who**: `u` (User), `g` (Group), `o` (Others), `a` (All).
*   **Action**: `+` (Add), `-` (Remove), `=` (Set).
*   **Permission**: `r`, `w`, `x`.

**Examples**:
*   `chmod u+x script.sh`: Add execute for owner (essential for scripts).
*   `chmod g-w file.txt`: Remove write for group.

## Directory vs. File Permissions
*   **Read (r)**:
    *   File: View content.
    *   Directory: List content (`ls`).
*   **Write (w)**:
    *   File: Modify content.
    *   Directory: Create/Delete files inside.
*   **Execute (x)**:
    *   File: Run as program.
    *   Directory: Enter/Access the folder (`cd`).

## Key Takeaways
*   **Recursive Flag (`-R`)**: Used with `chown` and `chmod` to apply changes to a directory tree.
*   **Scripts**: Must have `+x` to run (e.g., `./script.sh`).
*   **Shebang (`#!`)**: First line of a script (e.g., `#!/bin/bash`) specifying the interpreter.
