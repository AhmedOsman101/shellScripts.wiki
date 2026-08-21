# clangc

## Description

Compiles and optionally runs C files with customizable compiler arguments

## Usage

```bash
clangc (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Compiles and optionally runs C files with customizable compiler arguments

Optional Arguments:
    -c,--compile : Boolean. Compile the files in the current working directory
    -o,--output v : String. Specify the output file name
    -a,--compiler_args v[, ...] : Array. Custom compiler arguments. Pass this argument multiple times for multiple values.
    -q,--quiet : Boolean. Supress all output
```

## Flags & Options

| Short | Long            | Type    | Required | Description                                        |
| ----- | --------------- | ------- | -------- | -------------------------------------------------- |
| -c    | --compile       | Boolean | Optional | Compile the files in the current working directory |
| -o    | --output        | String  | Optional | Specify the output file name                       |
| -a    | --compiler_args | Array   | Optional | Custom compiler arguments                          |
| -q    | --quiet         | Boolean | Optional | Supress all output                                 |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- clang
- xxh3sum (xxhash) | xxhsum (xxhash) | sha1sum (coreutils)

## Source

[clangc](https://github.com/AhmedOsman101/shellScripts/blob/main/clangc)
