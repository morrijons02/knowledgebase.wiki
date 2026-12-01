# Git and Command-Line Reference

## Linux / Bash Command Reference

| Command | What it does |
|---|---|
| `pwd` | Prints the current directory |
| `ls` / `ls -a` | Lists files / includes hidden files |
| `cd` | Changes directory |
| `touch file` | Creates an empty file |
| `cp` / `mv` | Copies / moves or renames files |
| `rm` / `rm -rf` | Deletes / force-deletes recursively |
| `man <cmd>` | Shows the manual for a command |
| `history` | Lists past commands (`CTRL+R` searches history) |
| `cat` / `less` | Prints a file / views it page by page |
| `head -n` / `tail -n` | Shows the first / last N lines |
| `tail -f` | Follows a live log |
| `grep "txt"` | Searches text; `-R` recurses, `-E` uses extended regex, `-q` stays silent |
| `find . -name "X"` | Finds files by name; `-exec` runs a command on each result |
| `\|` | Pipes stdout of one command into stdin of the next |
| `>` / `>>` / `<` | Writes (truncates) / appends / reads from a file |
| `2>` | Redirects stderr to a file (`2>/dev/null` discards it) |
| `tee` | Writes to a file and passes the stream on |
| `tr 'old' 'new'` | Swaps or deletes single characters |
| `sed 's/a/b/g'` | Regex find-and-replace (`-E` for extended regex and groups) |
| `cut -d"," -f1` | Slices lines by a delimiter |
| `awk '{print $N}'` | Extracts columns, handling messy whitespace |
| `sort` | Orders lines (`-n` numeric, `-k` field, `-t` delimiter) |
| `uniq` | Drops adjacent duplicates (`-d` shows only repeats) |
| `comm -23 a b` | Shows lines only in the first of two sorted files |
| `jq` | Queries and reshapes JSON |
| `ps aux` | Lists running processes |
| `sha256sum` | Computes a file hash |
| `echo` / `echo -n` | Prints text with / without a trailing newline |
| `for ... do ... done` | Loops over items |
| `greet() { }` | Defines a Bash function (arguments are `$1`, `$2`) |
| `$?` | Exit status of the last command (0 = success) |
| `&&` / `\|\|` | Runs the next command only on success / failure |
| `$(cmd)` | Substitutes a command's output |
| `chmod +x` | Makes a script executable |
| `./file.sh` | Runs a script (needs `#!/bin/bash` as its first line) |
| `make` | Builds a project |
| `nano` / `vim` | Terminal text editors (exit Vim with `<ESC> :q! <ENTER>`) |
| `sudo` | Runs one command with elevated privileges |
| `curl ... \| sudo bash` | Anti-pattern: runs an internet script blindly |
| `rm -- "$var"` | Safer delete: quoting plus `--` stops option injection |
| `chmod 777` | Gives everyone full permissions (insecure) |
| `mysql -pSecret` | Example of a secret leaking into shell history |

---

## PowerShell and CMD Equivalents

| Command | What it does |
|---|---|
| `Get-ChildItem` | The real cmdlet behind the `ls` alias (`-Force` shows hidden files) |
| `Get-Alias ls` | Shows which cmdlet an alias points to |
| `Where` | Filters objects by property |
| `Select-Object` | Picks properties (replaces `cut` / `awk`) |
| `ForEach-Object` | Processes piped objects one at a time |
| `-replace` | Regex replace (replaces `sed`) |
| `.ToUpper()` / `.Trim()` | String methods (replace `tr`) |
| `Import-Csv` | Reads a CSV into objects |
| `ConvertFrom-Json` / `ConvertTo-Json` | Parses and writes JSON |
| `param()` | Declares named function parameters |
| `.\file.ps1` | Runs a PowerShell script (may be blocked by execution policy) |
| `powershell.exe -EncodedCommand` | Runs Base64-encoded code (can be used for obfuscation) |
| `@echo off` / `run.bat` | CMD script header / running a batch file |