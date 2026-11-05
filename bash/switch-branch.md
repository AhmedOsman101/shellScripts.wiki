# switch-branch

## Description

Switches between Git branches

## Usage

```bash
switch-branch (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Switches between Git branches

Optional Arguments:
    -n,--new : Boolean. Create a new branch and switch to it 
    -o,--orphan : Boolean. Create a new orphan branch (no parent history) and switch to it 
```

## Flags & Options

| Short | Long     | Type    | Required | Description                                                     |
| ----- | -------- | ------- | -------- | --------------------------------------------------------------- |
| -n    | --new    | Boolean | Optional | Create a new branch and switch to it                            |
| -o    | --orphan | Boolean | Optional | Create a new orphan branch (no parent history) and switch to it |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- git
- gum
- rg (ripgrep)

## Source

[switch-branch](https://github.com/AhmedOsman101/shellScripts/blob/main/switch-branch)
