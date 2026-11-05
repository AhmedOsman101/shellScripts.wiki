# lib/compile

## Description

Common compiler helpers for cppc and clangc

- safe array passing via namerefs
- cache key includes compiler version
- optional NO_CACHE to disable caching
- writes stderr of failed builds to cache dir (stderr.log)

## Usage

Include this library in your script:

```bash
# shellcheck source=lib/compile.sh
source "$(include "lib/compile.sh")
```

## Source

[lib/compile.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/compile.sh)
