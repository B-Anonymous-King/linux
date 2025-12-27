# Day 3: Viewing and Comparing Content

## Viewing File Contents

### `cat` (Concatenate)
Used to display the full content of a file.
*   **`cat file.txt`**: Dumps the entire file content to the terminal.
*   **`cat -n file.txt`**: Displays content with **line numbers**.

### `head` and `tail`
Useful for viewing specific parts of large files.

*   **`head`**: Shows the beginning of a file.
    *   Default: First 10 lines.
    *   `head -n1 file.txt`: Show only the **first 1 line**.
    *   `head -c1 file.txt`: Show only the **first 1 byte** (character).
        *   *Note:* Spaces and newlines count as characters/bytes.

*   **`tail`**: Shows the end of a file.
    *   Default: Last 10 lines.
    *   `tail -n1 file.txt`: Show only the **last 1 line**.
    *   `tail -c2 file.txt`: Show the **last 2 bytes**.
        *   *Note:* If `tail -c1` appears empty, the last byte is likely an invisible newline character.

## Comparing Files and Directories

### `diff`
Compares files line-by-line and outputs instructions to make File 1 look like File 2.

**Syntax**: `diff file1 file2`

**Understanding the Output**:
*   `1c1`: Line 1 needs to **c**hange.
*   `<`: Content from the left file (`file1`).
*   `>`: Content from the right file (`file2`).
*   `---`: Separator.

### Recursive Comparison
*   **`diff -r dir1 dir2`**: Compares entire directories.
*   **Output**: Identifies which files exist in one folder but not the other (e.g., `Only in dir1: file.txt`).
