# sec2time

## Description

Converts a number of seconds into a human-readable duration (days, hours, minutes and seconds). Supports a short flag (`-s` / `--short`) that prints compact unit abbreviations instead of full words. Useful for turning raw epoch/elapsed-time values into readable output.

## Installation

No installation needed — run directly:

```bash
lua/sec2time.lua <seconds> [options]
```

## Usage

```bash
sec2time.lua 90061
# Output: 1 day, 1 hour, 1 minute and 1 second

sec2time.lua 90061 --short
# Output: 1d 1h 1m 1s

sec2time.lua 172800
# Output: 2 days
```

Arguments:

- `<seconds>`: the number of seconds to convert (required)
- `-s` / `--short`: use short unit abbreviations (`d`, `h`, `m`, `s`) instead of full names

Errors are reported via `log-error` when the argument is missing or not a number.

## Source

[sec2time](https://github.com/AhmedOsman101/shellScripts/blob/main/lua/sec2time.lua)
