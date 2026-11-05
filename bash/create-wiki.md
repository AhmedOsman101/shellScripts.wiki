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
    -p,--provider v : String. LLM provider (opencode, pi, omp, claude) (Default "omp")
    -m,--model v : String. LLM model to use 
    -v,--verbose : Boolean. Enable verbose output 
    -j,--jobs v : String. How many threads to use in parallel? (Default "8")
    -t,--trace : Boolean. Debugging mode 
```

## Flags & Options

| Short | Long       | Type    | Required | Description                                        |
| ----- | ---------- | ------- | -------- | -------------------------------------------------- |
| -d    | --dir      | String  | Optional | Wiki directory                                     |
| -f    | --force    | Boolean | Optional | Overwrite existing pages                           |
| -a    | --all      | Boolean | Optional | Also generate pages for non-bash scripts using LLM |
| -p    | --provider | String  | Optional | LLM provider (opencode, pi, omp, claude)           |
| -m    | --model    | String  | Optional | LLM model to use                                   |
| -v    | --verbose  | Boolean | Optional | Enable verbose output                              |
| -j    | --jobs     | String  | Optional | How many threads to use in parallel?               |
| -t    | --trace    | Boolean | Optional | Debugging mode                                     |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- parallel
- xxh3sum (xxhash) | xxhsum (xxhash) | sha1sum (coreutils)

## Source

[create-wiki](https://github.com/AhmedOsman101/shellScripts/blob/main/create-wiki)
