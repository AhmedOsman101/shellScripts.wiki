# readtime

## Description

Accepts file(s) or raw text and outputs how long it takes to read in minutes.

## Usage

```bash
readtime (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Accepts file(s) or raw text and outputs how long it takes to read in minutes.

Optional Arguments:
    -q,--quiet : Boolean. Quiet output, prints only minutes to read
    -w,--wpm v : String. Words per minute (Default "150")
    -s,--sort : Boolean. Sort the output (ascending)
    -r,--reverse : Boolean. Sort the output (descending)
```

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- pandoc
- pdftotext (poppler)
- wc

## Source

[readtime](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/readtime)
