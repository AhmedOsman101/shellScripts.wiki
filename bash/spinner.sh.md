# spinner.sh

## Description

Displays a customizable colored spinner with a message, restoring the terminal state on exit or interruption.

## Usage

```bash
spinner.sh (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Displays a customizable colored spinner with a message, restoring the terminal state on exit or interruption.

Optional Arguments:
    -c,--color v : String. Color of the spinner (black, red, green, yellow, blue, magenta, cyan, white, gray) (Default "green")
    -t,--theme v : String. The theme of the spinner (available: dots, bar, circle) (Default "circle")
```

## Flags & Options

| Short | Long    | Type   | Required | Description                                                                        |
| ----- | ------- | ------ | -------- | ---------------------------------------------------------------------------------- |
| -c    | --color | String | Optional | Color of the spinner (black, red, green, yellow, blue, magenta, cyan, white, gray) |
| -t    | --theme | String | Optional | The theme of the spinner (available: dots, bar, circle)                            |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

No external dependencies.

## Source

[spinner.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/spinner.sh)
