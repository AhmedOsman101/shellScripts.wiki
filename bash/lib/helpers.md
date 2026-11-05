# lib/helpers

## Description

A collection of helper functions

- logging shims (logDebug/.../logError), yesNo prompt, terminal line erasing
- validation: isInt/isPositiveInt/isFloat/... and has-bash-version guard
- quoting: shellQuote/humanQuote and array-join variants
- hashing: hasher over stdin, a string, or a file (xxh3 -> sha1 fallback)
- touch wrapper creating parent dirs; supportsColor honoring NO_COLOR/CI/_TTY_OK

## Usage

Include this library in your script:

```bash
# shellcheck source=lib/helpers.sh
source "$(include "lib/helpers.sh")
```

## Source

[lib/helpers.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/helpers.sh)
