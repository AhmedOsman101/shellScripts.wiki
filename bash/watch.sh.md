# watch.sh

## Description

Watches files with specified extensions and runs a given command using watchexec

## Usage

```bash
watch.sh (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Watches files with specified extensions and runs a given command using watchexec

Optional Arguments:
    -d,--debounce v : String. Time to wait for new events before taking action (Default "5s")
    -c,--command v : String. The command to run
```

## Flags & Options

| Short | Long       | Type   | Description                                      |
| ----- | ---------- | ------ | ------------------------------------------------ |
| -d?   | --debounce | String | Time to wait for new events before taking action |
| -c?   | --command  | String | The command to run                               |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- watchexec
- gum

## Source

[watch.sh](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/watch.sh)
