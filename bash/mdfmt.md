# mdfmt

## Description

Formats Markdown files using Prettier; auto-discovers files with fd or formats given .md/.markdown files

## Usage

```bash
mdfmt (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Formats Markdown files using Prettier; auto-discovers files with fd or formats given .md/.markdown files

Optional Arguments:
    -j,--jobs v : String. How many threads to use in parallel? (Default "8")
```

## Flags & Options

| Short | Long   | Type   | Required | Description                          |
| ----- | ------ | ------ | -------- | ------------------------------------ |
| -j    | --jobs | String | Optional | How many threads to use in parallel? |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- fd | fdfind (fd-find)
- awk
- prettier

## Source

[mdfmt](https://github.com/AhmedOsman101/shellScripts/blob/main/mdfmt)
