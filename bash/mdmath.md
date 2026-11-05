# mdmath

## Description

Replaces LaTeX math delimiters with Obsidian's delimiters in a given file
Usage: mdmath <files>

## Usage

```bash
mdmath (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Replaces LaTeX math delimiters with Obsidian's delimiters in a given file
Usage: mdmath <files>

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

- grep
- parallel

## Source

[mdmath](https://github.com/AhmedOsman101/shellScripts/blob/main/mdmath)
