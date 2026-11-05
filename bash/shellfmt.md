# shellfmt

## Description

A script for formatting bash code and fixing common issues in code

## Usage

```bash
shellfmt (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

A script for formatting bash code and fixing common issues in code

Optional Arguments:
    -i,--in-place : Boolean. Edit file in place 
    -f,--file v : String. Path to shell script file (default: read from stdin) 
```

## Flags & Options

| Short | Long       | Type    | Required | Description                                          |
| ----- | ---------- | ------- | -------- | ---------------------------------------------------- |
| -i    | --in-place | Boolean | Optional | Edit file in place                                   |
| -f    | --file     | String  | Optional | Path to shell script file (default: read from stdin) |

## Dependencies

- shfmt
- shellcheck
- patch

## Source

[shellfmt](https://github.com/AhmedOsman101/shellScripts/blob/main/shellfmt)
