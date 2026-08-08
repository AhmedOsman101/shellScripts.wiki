# emoji-strip

## Description

Strips all emoji characters from text or files. Accepts file paths (processed in place) or raw text arguments (stripped and echoed), and works with multiple arguments at once. Use it to clean up copy-pasted content or sanitize files containing emoji.

## Installation

```bash
typescript/release.sh
```

## Usage

```bash
emoji-strip "Hello 👋 world"
# Output: Hello  world

emoji-strip notes.md README.md
# Output:
# Processed file 'notes.md' successfully!
# Processed file 'README.md' successfully!

emoji-strip "Nothing here.txt"
# Output: Nothing to clean in 'Nothing here.txt'
```

Note: files are modified in place. The script errors out (with exit code 1) if a file cannot be read or written.

## Source

[emoji-strip](https://github.com/AhmedOsman101/shellScripts/tree/typescript/emoji-strip)
