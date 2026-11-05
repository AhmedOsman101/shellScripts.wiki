# get-unique

## Description

Filters unique lines that appear once in a file or stdin, with options for backup and array output

## Usage

```bash
get-unique (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Filters unique lines that appear once in a file or stdin, with options for backup and array output

Optional Arguments:
    -b,--backup : Boolean. Creates a backup .bak file of the original file 
    -f,--force : Boolean. Overwrite the original file without cofirmation 
    -a,--array : Boolean. Returns the output as a bash compatible array 
    -q,--quiet : Boolean. Runs quietly without output on success 
```

## Flags & Options

| Short | Long     | Type    | Required | Description                                     |
| ----- | -------- | ------- | -------- | ----------------------------------------------- |
| -b    | --backup | Boolean | Optional | Creates a backup .bak file of the original file |
| -f    | --force  | Boolean | Optional | Overwrite the original file without cofirmation |
| -a    | --array  | Boolean | Optional | Returns the output as a bash compatible array   |
| -q    | --quiet  | Boolean | Optional | Runs quietly without output on success          |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- awk

## Source

[get-unique](https://github.com/AhmedOsman101/shellScripts/blob/main/get-unique)
