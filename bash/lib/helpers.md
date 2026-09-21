# lib/helpers

## Description

A collection of helper functions

- logging shims (logDebug/.../logError), yesNo prompt, terminal line erasing
- validation: isInt/isPositiveInt/isFloat/... and has-bash-version guard
- random: randStr (urandom), randRange (unbiased), randWords (dict or gibberish)
- quoting: shellQuote/humanQuote and array-join variants; hasher (xxh3 -> sha1 fallback)
- touch wrapper creating parent dirs; supportsColor honoring NO_COLOR/CI/\_TTY_OK

## Usage

Include this library in your script:

```bash
source "$(include "lib/helpers.sh")"
```

## Source

[lib/helpers.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/helpers.sh)
