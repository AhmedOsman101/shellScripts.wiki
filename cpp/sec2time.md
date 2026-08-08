# sec2time

## Description

Converts a number of seconds into a human-readable duration string (days, hours, minutes, seconds/milliseconds). Supports a short form that uses compact unit suffixes (`d`, `h`, `m`, `s`) instead of full words. Use it to format elapsed times or durations for display in scripts and logs.

## Installation

```bash
cpp/release.sh cpp/sec2time.cpp
```

## Usage

```bash
sec2time 90061
# Output: 1 day, 1 hour, 1 minute and 1.00 second

sec2time 90061 -s
# Output: 1d 1h 1m 1.00s

sec2time -s 65
# Output: 1m 5.00s

sec2time 0.5
# Output: 500.00 millisecond
```

- `sec2time <seconds>` — seconds must be a positive number
- `-s`, `--short` — use compact unit suffixes (`d`, `h`, `m`, `s`, `ms`); can appear before or after the value
- Sub-second values are displayed in milliseconds; pluralization (day/days, hour/hours) is handled automatically

## Source

[sec2time](https://github.com/AhmedOsman101/shellScripts/blob/cpp/sec2time.cpp)
