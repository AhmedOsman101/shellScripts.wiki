# install-ext-online

## Description

Installs VS Code extensions from a JSON file by combining with online extensions
Origin can be a JSON file, or one of: disabled, enabled, all

## Usage

```bash
install-ext-online (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Installs VS Code extensions from a JSON file by combining with online extensions
Origin can be a JSON file, or one of: disabled, enabled, all

Optional Arguments:
    -e,--selectedExtensions v[, ...] : Array. Choose predefined set of extensions. Pass this argument multiple times for multiple values. 
    -i,--interactive : Boolean. Interactively choose which extensions to install 
    -t,--tries v : String. Maximum number of install attempts per extension 

Positional Arguments:
    origin       Extensions source: JSON file path or one of: disabled, enabled, all (default: all)
```

## Flags & Options

| Short | Long                 | Type    | Required | Description                                      |
| ----- | -------------------- | ------- | -------- | ------------------------------------------------ |
| -e    | --selectedExtensions | Array   | Optional | Choose predefined set of extensions              |
| -i    | --interactive        | Boolean | Optional | Interactively choose which extensions to install |
| -t    | --tries              | String  | Optional | Maximum number of install attempts per extension |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- code
- jq
- gum
- sqlite3

## Source

[install-ext-online](https://github.com/AhmedOsman101/shellScripts/blob/main/install-ext-online)
