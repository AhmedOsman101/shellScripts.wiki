# init.sh

## Description

Verifies the scripts repo setup and wires the path hook into shell configs

## Usage

```bash
init.sh (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Verifies the scripts repo setup and wires the path hook into shell configs

Optional Arguments:
    -s,--shells v[, ...] : Array. Shell config(s) to install into. Pass this argument multiple times for multiple values. 

Environment Variables:
  SCRIPTS_DIR                      - Source repo path (default: ~/scripts)
  SCRIPTS_HOOK_EXCLUDE             - Space-separated exclusion patterns (default: .git .venv venv node_modules)
```

## Flags & Options

| Short | Long     | Type  | Required | Description                                              |
| ----- | -------- | ----- | -------- | -------------------------------------------------------- |
| -s    | --shells | Array | Optional | cmdarg "s?[]" "shells" 'Shell config(s) to install into' |

## Dependencies

- fd | fdfind (fd-find)

## Source

[init.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/init.sh)
