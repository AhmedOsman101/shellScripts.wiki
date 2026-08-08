# no-dups

## Description

Removes duplicate lines from a file or stdin, with options for backup, output as array, and quiet mode

## Usage

```bash
no-dups (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Removes duplicate lines from a file or stdin, with options for backup, output as array, and quiet mode

Optional Arguments:
    -b,--backup : Boolean. Creates a backup .bak file of the original file
    -f,--force : Boolean. Overwrite the original file without cofirmation
    -a,--array : Boolean. Returns the output as a bash compatible array
    -q,--quiet : Boolean. Runs quietly without output on success
```

## Flags & Options

| Short | Long     | Type    | Description                                     |
| ----- | -------- | ------- | ----------------------------------------------- |
| -b    | --backup | Boolean | Creates a backup .bak file of the original file |
| -f    | --force  | Boolean | Overwrite the original file without cofirmation |
| -a    | --array  | Boolean | Returns the output as a bash compatible array   |
| -q    | --quiet  | Boolean | Runs quietly without output on success          |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- tr
- awk
- paste

## Source

[no-dups](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/no-dups)
