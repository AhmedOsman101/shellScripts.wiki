# install-ext-online

## Description

Installs VS Code extensions from a JSON file by combining with online extensions

## Usage

```bash
install-ext-online (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Installs VS Code extensions from a JSON file by combining with online extensions

Optional Arguments:
    -i,--interactive : Boolean. Interactively choose which extensions to install
    -t,--tries v : String. Maximum number of install attempts per extension
```

## Flags & Options

| Short | Long          | Type    | Required | Description                                      |
| ----- | ------------- | ------- | -------- | ------------------------------------------------ |
| -i    | --interactive | Boolean | Optional | Interactively choose which extensions to install |
| -t    | --tries       | String  | Optional | Maximum number of install attempts per extension |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- code
- jq
- gum

## Source

[install-ext-online](https://github.com/AhmedOsman101/shellScripts/blob/main/install-ext-online)
