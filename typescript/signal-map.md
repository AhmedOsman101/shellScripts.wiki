# signal-map

## Description

Maps Unix signal names to their numeric values and vice versa. Accepts either a signal name (SIGTERM, SIGINT) or a number and prints the name, number, and the conventional exit code (128 + signal number) when applicable. Useful for translating between signal representations when writing or debugging shell scripts.

## Installation

```bash
typescript/release.sh
```

## Usage

```bash
signal-map
# Output:
# Map(31) { "HUP" => 1, "INT" => 2, "QUIT" => 3, "ILL" => 4, "TRAP" => 5, ... }

signal-map SIGTERM
# Output: 15 SIGTERM 143

signal-map 15
# Output: 15 SIGTERM 143

signal-map TERM
# Output: 15 SIGTERM 143

signal-map 2
# Output: 2 SIGINT 130
```

Input may be a signal number or a name (with or without the `SIG` prefix). When no argument is given, the full signal map is printed as a JavaScript Map object. Errors (unknown signals, extra arguments) exit with code 1 and print a red message to stderr.

## Source

[signal-map](https://github.com/AhmedOsman101/shellScripts/tree/typescript/signal-map)
