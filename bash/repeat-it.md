# repeat-it

## Description

Repeat a command until it succeeds

## Usage

```bash
repeat-it (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Repeat a command until it succeeds

Optional Arguments:
    -n,--notify : Boolean. Play the terminal's bell when the command finishes
    -p,--preserve : Boolean. Preserve output between retries (don't clear the screen)
    -d,--delay v : String. Delay in seconds between retries (Default "5")
    -t,--tries v : String. If command didn't complete after n tries, exit
```

## Flags & Options

| Short | Long       | Type    | Description                                              |
| ----- | ---------- | ------- | -------------------------------------------------------- |
| -n    | --notify   | Boolean | Play the terminal's bell when the command finishes       |
| -p    | --preserve | Boolean | Preserve output between retries (don't clear the screen) |
| -d?   | --delay    | String  | Delay in seconds between retries                         |
| -t?   | --tries    | String  | If command didn't complete after n tries, exit           |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- gum

## Source

[repeat-it](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/repeat-it)
