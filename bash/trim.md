# trim

## Description

Trims leading and trailing string (default: whitespace) from a file or stdin, with optional backup.

## Usage

```bash
trim (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Trims leading and trailing string (default: whitespace) from a file or stdin, with optional backup.

Optional Arguments:
    -b,--backup : Boolean. Creates a backup .bak file of the original file 
    -s,--str v : String. The string to trim (Default " ")
```

## Flags & Options

| Short | Long     | Type    | Required | Description                                     |
| ----- | -------- | ------- | -------- | ----------------------------------------------- |
| -b    | --backup | Boolean | Optional | Creates a backup .bak file of the original file |
| -s    | --str    | String  | Optional | The string to trim                              |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- sed

## Source

[trim](https://github.com/AhmedOsman101/shellScripts/blob/main/trim)
