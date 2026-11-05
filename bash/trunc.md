# trunc

## Description

Truncates a string to a given length or adds elipses.

## Usage

```bash
trunc (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Truncates a string to a given length or adds elipses.

Required Arguments:
    -l,--limit v : String. The limit to trunc the string 

Optional Arguments:
    -e,--ellipsis v : String. The character to add if the string is longer than limit (Default "...")
```

## Flags & Options

| Short | Long       | Type   | Required | Description                                             |
| ----- | ---------- | ------ | -------- | ------------------------------------------------------- |
| -l    | --limit    | String | Required | The limit to trunc the string                           |
| -e    | --ellipsis | String | Optional | The character to add if the string is longer than limit |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

No external dependencies.

## Source

[trunc](https://github.com/AhmedOsman101/shellScripts/blob/main/trunc)
