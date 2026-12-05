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

### Unix Family
- **Bash:** Common default shell on Linux.
- **Zsh:** Similar to Bash, commonly used on macOS.

### Windows Family
- **PowerShell:** Windows administration shell; pipes carry objects instead of text.
- **CMD:** Legacy Windows command-line interface.
- **WSL:** Allows Linux environments to run inside Windows.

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
```

### Text Processing

| Command | Purpose |
|---|---|
| `sort` | sort data|
| `uniq` | remove duplicates |
| `cut` | simple slicer |
| `awk` | complex slicer |
| `tr` | character swaps |
| `sed` | use regex to find and replace patterns |

## Terminal Definitions

* stdin - standard input (what a command receives).
* stdout - standard output (normal command output).
* stderr - standard error (error messages).

## Pipes and Redirections

### Pipe ( | )

A mechanism that connects the output of one program to the input of another.

```bash
# the output if cat command is being piped into the input of grep
cat index.html | grep '<script>'
```

### Redirect ( < )

Redirects input from a file into a command.

```bash
# input.txt is now being used as stdin
sort < input.txt
```

### Redirect ( > )

Redirects output to a file, overwriting it if it exists.

```bash
# output.txt is being overriden with 'Hello'
echo "Hello" > output.txt
```

### Redirect ( >> )

Redirects output to a file, appending to it instead of overwriting.

```bash
# output.txt is getting 'Hello' appended to its contents
echo "Hello" >> output.txt
```

### Redirect ( 2> )

Redirects error output (stderr) to a file.

```bash
# errors.txt now contains only errors that are being outputted via stderr
ls nonexistent 2> errors.txt
```

## Regular Expression Syntax

|   | GNU Basic | Extended RE |
|---|---|---|
| start of any character | . | . |
| start of line | ^ | ^ |
| end of line | $ | $ |
| any character in range| [a-z] | [a-z] |
| zero or more x | x* | x* |
| one or more x | x\\+ | x+ |
| zero or one x | x\\? | x? |
| x OR y | \\\(x\\\|y\\) | \(x\|y\) |
| two to four of | x\\{2, 4\\} | x{2, 4} |

`grep` and `sed` are basic unless explicitly told otherwise `(-E)`, `awk` is always extended.

## Shell quoting behaviour

### Unquoted

```bash
# the shell will split on spaces
# thus both my and file will be deleted
f="my file"
rm $f
```

### Double Quotes

```bash
# double quotes will stop the split but not the expansion
# thus deleteing a file whose name is literally 'my file'
f="my file"
rm "$f"
```

### Single Quotes

```bash
# single quotes will stop both split and expansion
# thus it looks for a file named literally '$f'
f="my file"
rm '$f'
```

### Command Substitution

```bash
# Passes single arguement
rm "$(ls *.tmp)"

# Passes multiple arguements
rm $(ls *.tmp)
```

## Injection and Unsafe Execution

```bash

# this command is vulnerable to injection attacks
rm $filename

# when supplied with the following it will undergo word splitting
# and pathname expansion
filename='file.txt; rm -rf /'

# A simple fix for this particular example would be to include '--' in your command
# and wrapping it in double quotes to stop the splitting
rm -- "$filename"

```
