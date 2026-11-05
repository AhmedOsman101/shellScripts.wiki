# pkgfind

## Description

Searches for packages (installed and online)

## Usage

```bash
pkgfind (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Searches for packages (installed and online)

Optional Arguments:
    -o,--online : Boolean. Search online instead of installed packages 
    -l,--local : Boolean. Search in installed packages, no prompt for searching online 
    -v,--version : Boolean. Display the package version 
    -m,--manager v : String. Which package manager to use (paru, pacman, yay) (Default "pacman")
```

## Flags & Options

| Short | Long      | Type    | Required | Description                                                  |
| ----- | --------- | ------- | -------- | ------------------------------------------------------------ |
| -o    | --online  | Boolean | Optional | Search online instead of installed packages                  |
| -l    | --local   | Boolean | Optional | Search in installed packages, no prompt for searching online |
| -v    | --version | Boolean | Optional | Display the package version                                  |
| -m    | --manager | String  | Optional | Which package manager to use (paru, pacman, yay)             |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- rg (ripgrep)
- paru|pacman|yay

## Source

[pkgfind](https://github.com/AhmedOsman101/shellScripts/blob/main/pkgfind)
