# Day 2: File Operations

## Creating Files and Directories

### Creating Files
*   **`touch filename.txt`**: Creates an empty file. If the file exists, it updates the timestamp.
*   **`echo "text" > filename.txt`**: Creates a file with content.
    *   **Warning**: The `>` operator overwrites existing content.
*   **`cat > filename.txt`**: Interactive creation. Type content, then press `Ctrl+D` to save and exit.
*   **`nano filename.txt`**: Opens a text editor. (Save: `Ctrl+O`, Exit: `Ctrl+X`).

### Creating Directories
*   **`mkdir dirname`**: Creates a new directory.
*   **`mkdir -p dir/subdir`**: Creates parent directories if they don't exist (e.g., creating a nested structure).

## Organizing: Copy, Move, and Rename

### Copying (`cp`)
*   **File**: `cp source.txt destination.txt`
    *   Creates a duplicate.
*   **Directory**: `cp -r source_dir destination_dir`
    *   **`-r` (Recursive)**: Required for directories to copy all contents.
    *   *Note:* If you forget `-r`, Linux will show an "omitting directory" error.

### Moving and Renaming (`mv`)
Linux uses the same command for moving and renaming.
*   **Rename**: `mv oldname.txt newname.txt`
*   **Move**: `mv file.txt directory/`

## Deleting Files and Directories
**Warning**: Deletions in the terminal are usually **permanent**. There is no "Trash Bin".

*   **`rm filename`**: Removes a single file.
*   **`rm -i filename`**: **Interactive** removal. Asks for confirmation before deleting.
*   **`rmdir dirname`**: Removes a directory **only if it is empty**.
*   **`rm -r dirname`**: **Recursive** removal. Deletes a directory and everything inside it.
*   **`rm -rf dirname`**: **Force Recursive**. Deletes everything without prompting.
    *   **DANGER**: Use with extreme caution. `rm -rf /` can wipe the system.

## Key Takeaways
*   **Recursive Flag (`-r`)**: Essential for operating on directories (copying or deleting).
*   **Destructive Actions**: Commands like `rm` and `>` (redirect) can result in data loss. Always double-check.
