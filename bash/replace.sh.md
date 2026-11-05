# replace.sh

## Description

String replacement with optional file inputs and backups

## Usage

```bash
replace.sh (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

String replacement with optional file inputs and backups

Usage: replace.sh <search> <replace> [OPTIONS]
    search:  string to find
    replace: string to replace with

Optional Arguments:
    -f,--files v[, ...] : Array. Files to perform replace on. Pass this argument multiple times for multiple values. 
    -b,--backup : Boolean. Have a backup of the original files 
```

## Flags & Options

| Short | Long     | Type    | Required | Description                         |
| ----- | -------- | ------- | -------- | ----------------------------------- |
| -f    | --files  | Array   | Optional | Files to perform replace on         |
| -b    | --backup | Boolean | Optional | Have a backup of the original files |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- sed

## Source

[replace.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/replace.sh)
