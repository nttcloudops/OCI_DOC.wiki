## Step-by-Step Guide to Using the vi Editor in Linux

The **vi editor** is a powerful text editor available by default on most Linux distributions, including Oracle Cloud Infrastructure (OCI) Linux 8. 
Here’s how to use it step by step:

### 1. Opening vi

- To open or create a file, use:
  ```bash
  vi filename
  ```
  Replace `filename` with your desired file name.

### 2. Understanding vi Modes

- **Normal mode**: For navigation and commands (default mode).
- **Insert mode**: For typing and editing text.
- **Command-line mode**: For saving, exiting, and advanced commands.

### 3. Basic Navigation

- Use arrow keys or:
  - `h` (left)
  - `j` (down)
  - `k` (up)
  - `l` (right)

### 4. Entering Insert Mode

- Press `i` to insert before the cursor.
- Press `a` to insert after the cursor.
- Press `o` to open a new line below.

### 5. Editing Text

- Type as you would in any editor while in insert mode.
- To return to normal mode, press `Esc`.

### 6. Saving and Exiting

- Press `Esc` to ensure you’re in normal mode.
- Type `:w` and press `Enter` to **save**.
- Type `:q` and press `Enter` to **quit**.
- Type `:wq` or `:x` and press `Enter` to **save and quit**.
- Type `:q!` and press `Enter` to **quit without saving**.

### 7. Deleting Text

- `x` deletes the character under the cursor.
- `dd` deletes the current line.
- `dw` deletes a word.

### 8. Undo and Redo

- `u` undoes the last change.
- `Ctrl + r` redoes the undone change.

### 9. Searching

- Press `/` followed by the search term to search forward.
- Press `n` to find the next occurrence.

### 10. Copying and Pasting

- `yy` copies (yanks) a line.
- `p` pastes after the cursor.

### Example Workflow

1. Open a file: `vi myfile.txt`
2. Press `i` to enter insert mode and type your text.
3. Press `Esc` to return to normal mode.
4. Type `:wq` to save and exit.