# mkscript

## Description

Automatically creates bash scripts with optional flags for temporary or named files, and copies the script name to the clipboard if temporary

## Usage

```bash
mkscript (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Automatically creates bash scripts with optional flags for temporary or named files, and copies the script name to the clipboard if temporary

Optional Arguments:
    -t,--temp : Boolean. Creates the script at /tmp and copies its name to clipboard 
    -f,--file v : String. Creates the script with the given name in the current working directory 
    -q,--quiet : Boolean. Supress stdout 
```

## Flags & Options

| Short | Long    | Type    | Required | Description                                                             |
| ----- | ------- | ------- | -------- | ----------------------------------------------------------------------- |
| -t    | --temp  | Boolean | Optional | Creates the script at /tmp and copies its name to clipboard             |
| -f    | --file  | String  | Optional | Creates the script with the given name in the current working directory |
| -q    | --quiet | Boolean | Optional | Supress stdout                                                          |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- gum

## Source

[mkscript](https://github.com/AhmedOsman101/shellScripts/blob/main/mkscript)
