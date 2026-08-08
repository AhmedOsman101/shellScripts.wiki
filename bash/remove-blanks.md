# remove-blanks

## Description

Removes blank lines from stdin or a file

## Usage

```bash
remove-blanks (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Removes blank lines from stdin or a file

Optional Arguments:
    -b,--backup : Boolean. Creates a backup .bak file of the original file
```

## Flags & Options

| Short | Long     | Type    | Description                                     |
| ----- | -------- | ------- | ----------------------------------------------- |
| -b    | --backup | Boolean | Creates a backup .bak file of the original file |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- sed
- sponge (moreutils)

## Source

[remove-blanks](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/remove-blanks)
