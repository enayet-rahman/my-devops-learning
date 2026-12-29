# Linux Basics

## Key Concepts

- A command is a text instruction that tells the operating system what to do
- Commands are typed into the terminal and are case sensitive
- Options change how a command behaves, and arguments tell it what to act on
- Files and folders starting with `.` are hidden

Example: `ls -a .`

| Part | Value | Meaning |
|---|---|---|
| Command | `ls` | List contents |
| Option | `-a` | Include hidden files |
| Argument | `.` | The current directory |

## Commands

### Files and directories

| Command | What it does |
||---|---|---|
| `pwd` | Prints the directory I'm in |
| `ls` | Lists what's in a directory |
| `cd` | Changes directory |
| `cd ..` | Goes up one level |
| `mkdir` | Makes a directory |
| `rmdir` | Removes an empty directory |
| `touch` | Creates an empty file |
| `rm` | Permanently deletes files |

### Reading and searching

| Command | What it does |
|---|---|---|
| `echo` | Prints text |
| `cat` | Shows what's in a file |
| `grep` | Finds lines in a file that match some text |
| `man` | Opens the manual for a command (`q` to quit) |

### Other

| Symbol or command | What it does |
|---|---|---|
| `>` | Sends output to a file, replacing its contents |
| `>>` | Adds output to the end of a file |
| `sudo` | Runs a command as the administrator (root) |

## Examples

```bash
echo "hello" > example.txt     # create the file with "hello" in it
echo "world" >> example.txt    # add "world" on a new line
cat example.txt                # show both lines
grep "hello" example.txt       # show only the line with "hello"
man ls                         # open the manual for ls
```

## What I Learned

