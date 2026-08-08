# create-wiki

## Description

Generates wiki pages for all scripts in the repository

## Usage

```bash
create-wiki (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Generates wiki pages for all scripts in the repository

Optional Arguments:
    -d,--dir v : String. Wiki directory (Default "/home/othman/scripts/wiki")
    -f,--force : Boolean. Overwrite existing pages
    -a,--all : Boolean. Also generate pages for non-bash scripts using LLM
    -p,--provider v : String. LLM provider (opencode, pi, claude) (Default "pi")
    -m,--model v : String. LLM model to use
    -v,--verbose : Boolean. Enable verbose output
```

## Flags & Options

| Short | Long       | Type    | Description                                        |
| ----- | ---------- | ------- | -------------------------------------------------- |
| -d?   | --dir      | String  | Wiki directory                                     |
| -f    | --force    | Boolean | Overwrite existing pages                           |
| -a    | --all      | Boolean | Also generate pages for non-bash scripts using LLM |
| -p?   | --provider | String  | LLM provider (opencode, pi, claude)                |
| -m?   | --model    | String  | LLM model to use                                   |
| -v    | --verbose  | Boolean | Enable verbose output                              |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

No external dependencies.

## Source

[create-wiki](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/create-wiki)
