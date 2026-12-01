# Command Line Interface (CLI)

## Lecture Topics Covered

- Why use the Command Line?
- Different Shells (Bash, Zsh, PowerShell, CMD, WSL)
- Essential Linux commands
- Pipes and redirection
- Text processing commands
- Globs vs. Regular Expressions
- Quoting and command substitution
- JSON processing with jq
- Hashing
- Bash scripts and functions
- PowerShell
- Script files and exit statuses
- Command-line security vulnerabilities

---

## Why Use the Command Line?

- **Composes:** Small commands can be combined using pipes.
- **Complete:** Provides more options than a GUI.
- **Repeatable:** Scripts execute commands consistently.
- **Useful for servers:** Servers are often headless and accessed through SSH.
- **Stable:** Commands work across Linux, macOS and WSL.

## Different Shells

- **Bash:** Common default shell on Linux.
- **Zsh:** Similar to Bash, commonly used on macOS.
- **PowerShell:** Windows administration shell; pipes carry objects instead of text.
- **CMD:** Legacy Windows command-line interface.
- **WSL:** Allows Linux environments to run inside Windows.

---

## Essential Linux Commands

### Navigation and File Manipulation

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls` / `ls -a` | List files / include hidden files |
| `cd` | Change directory |
| `touch` | Create empty file |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Delete files |
| `rm -rf` | Force-delete recursively |
| `man` | Show command manual |
| `history` | Show command history |
| `CTRL+R` | Search command history |

### Reading and Searching

| Command | Purpose |
|---|---|
| `cat` | Display file contents |
| `less` | View files page by page |
| `head -n 10` | Show first 10 lines |
| `tail -n 10` | Show last 10 lines |
| `tail -f` | Follow live log |
| `grep` | Search text |
| `grep -R` | Search recursively |
| `find . -name '*.txt'` | Find files by name |

**Important:** Quote patterns in `find` so the shell does not expand them first.

```bash
find . -name '*.tmp' -type f
find . -maxdepth 2 -name '*.log'
find . -name '*.tmp' -exec rm {} \;