# lib/diff-handler

## Description

Utility library for handling file diffs and conflicts

- DIFF_TOOLS registry of diff commands (code, cursor, meld, vimdiff, colordiff, diff, ...)
- selectDiffTool: interactive tool choice (gum menu when available), cached in ~/.cache/diff-handler
- showDiff <orig> <new>: run/pipe the chosen tool on two files
- handleExistingFile <dest> <temp>: prompt Merge / Overwrite / Keep original / Delete

## Usage

Include this library in your script:

```bash
# shellcheck source=lib/diff-handler.sh
source "$(include "lib/diff-handler.sh")
```

## Source

[lib/diff-handler.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/diff-handler.sh)
