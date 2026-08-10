# document-with-llm

## Description

Documents non-bash scripts using an LLM to generate wiki pages

## Usage

```bash
document-with-llm (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Documents non-bash scripts using an LLM to generate wiki pages

Optional Arguments:
    -d,--dir v : String. Wiki directory (Default "/home/othman/scripts/wiki")
    -p,--provider v : String. LLM provider (opencode, pi, claude) (Default "pi")
    -m,--model v : String. LLM model to use
    -f,--force : Boolean. Overwrite existing pages
    -v,--verbose : Boolean. Enable verbose output
```

## Flags & Options

| Short | Long       | Type    | Description                         |
| ----- | ---------- | ------- | ----------------------------------- |
| -d?   | --dir      | String  | Wiki directory                      |
| -p?   | --provider | String  | LLM provider (opencode, pi, claude) |
| -m?   | --model    | String  | LLM model to use                    |
| -f    | --force    | Boolean | Overwrite existing pages            |
| -v    | --verbose  | Boolean | Enable verbose output               |

## Dependencies

- opencode | pi | claude
- xxh3sum (xxhash) | xxhsum (xxhash) | sha1sum (coreutils)

## Source

[document-with-llm](https://github.com/AhmedOsman101/shellScripts/blob/main/document-with-llm)
