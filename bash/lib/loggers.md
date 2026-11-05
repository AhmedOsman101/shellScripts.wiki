# lib/loggers

## Description

ANSI color and style printing library

- print<Color> helpers incl. printHex/printRGB, plus bold/dim/italic/underline/strikethrough styles
- colorOnlyPrefix: leveled log prefixes ([INFO], [ERROR], ...) colored without re-wrapping the message
- sanitizedPrint: strips ANSI escapes and control chars from input

## Usage

Include this library in your script:

```bash
# shellcheck source=lib/loggers.sh
source "$(include "lib/loggers.sh")
```

## Source

[lib/loggers.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/loggers.sh)
