# cppc

## Description

Compiles and optionally runs C++ files with customizable compiler arguments

## Usage

```bash
cppc (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Compiles and optionally runs C++ files with customizable compiler arguments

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

- g++ (gcc)
- xxh3sum (xxhash) | xxhsum (xxhash) | sha1sum (coreutils)

## Source

[cppc](https://github.com/AhmedOsman101/shellScripts/blob/main/cppc)
