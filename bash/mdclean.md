# mdclean

## Description

Cleans Markdown files from common Unicode garbage symbols and fixes formatting.

## Usage

```bash
mdclean (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Cleans Markdown files from common Unicode garbage symbols and fixes formatting.

Optional Arguments:
    -q,--quiet : Boolean. Supress output 
    -j,--jobs v : String. How many threads to use in parallel? (Default "8")
```

## Flags & Options

| Short | Long    | Type    | Required | Description                          |
| ----- | ------- | ------- | -------- | ------------------------------------ |
| -q    | --quiet | Boolean | Optional | Supress output                       |
| -j    | --jobs  | String  | Optional | How many threads to use in parallel? |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- sponge (moreutils)
- perl
- parallel

## Source

[mdclean](https://github.com/AhmedOsman101/shellScripts/blob/main/mdclean)
