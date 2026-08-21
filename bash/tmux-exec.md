# tmux-exec

## Description

Run a shell command in all open tmux sessions, windows and panes.

## Usage

```bash
tmux-exec (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Run a shell command in all open tmux sessions, windows and panes.

Optional Arguments:
    -k,--kill : Boolean. Kills all processes with confirmation
    -f,--force : Boolean. Force kill all process without confirmation (works with --kill|-k)
```

## Flags & Options

| Short | Long    | Type    | Required | Description                                                    |
| ----- | ------- | ------- | -------- | -------------------------------------------------------------- | --- |
| -k    | --kill  | Boolean | Optional | Kills all processes with confirmation                          |
| -f    | --force | Boolean | Optional | Force kill all process without confirmation (works with --kill | -k) |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- tmux
- pgrep

## Source

[tmux-exec](https://github.com/AhmedOsman101/shellScripts/blob/main/tmux-exec)
