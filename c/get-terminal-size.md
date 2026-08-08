# get-terminal-size

## Description

Gets the terminal dimensions (rows and columns) using the `ioctl` system call with `TIOCGWINSZ`. Prints the current terminal size to stdout, or reports an error if it cannot be determined.

## Installation

```bash
c/release.sh c/get-terminal-size.c
```

## Usage

```bash
get-terminal-size
# Output: Rows: 40, Cols: 120
```

## Source

[get-terminal-size](https://github.com/AhmedOsman101/shellScripts/blob/main/c/get-terminal-size.c)
