# phpfmt

## Description

Formats PHP files using phpcbf and php-cs-fixer; accepts files, directories, or reads from stdin

## Usage

```bash
phpfmt (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Formats PHP files using phpcbf and php-cs-fixer; accepts files, directories, or reads from stdin

Optional Arguments:
    -q,--quiet : Boolean. Supress output 
    -b,--backup : Boolean. Create backup with suffix 
```

## Flags & Options

| Short | Long     | Type    | Required | Description               |
| ----- | -------- | ------- | -------- | ------------------------- |
| -q    | --quiet  | Boolean | Optional | Supress output            |
| -b    | --backup | Boolean | Optional | Create backup with suffix |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- phpcbf (php-codesniffer)
- php-cs-fixer

## Source

[phpfmt](https://github.com/AhmedOsman101/shellScripts/blob/main/phpfmt)
