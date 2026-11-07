# lib/random

## Description

Random generation helpers

- `randStr [length:16] [symbols:false]`: alphanumeric string from /dev/urandom
- `randRange [min:1] [max:10]`: unbiased integer, inclusive
- `randWords [count:1]`: dictionary words, gibberish fallback
  The public generators print their result to stdout and return non-zero on
  bad input. Optional arguments fall back to the defaults shown above.

## Usage

Include this library in your script:

```bash
# shellcheck source=lib/random.sh
source "$(include "lib/random.sh")
```

## Source

[lib/random.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/random.sh)
