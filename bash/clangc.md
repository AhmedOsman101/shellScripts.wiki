# clangc

## Description

Compiles and optionally runs C files with customizable compiler arguments

## Usage

```bash
clangc [options] [arguments]
```

## Flags & Options

| Short | Long            | Type    | Description                                        |
| ----- | --------------- | ------- | -------------------------------------------------- |
| -c    | --compile       | Boolean | Compile the files in the current working directory |
| -o?   | --output        | String  | Specify the output file name                       |
| -a?[] | --compiler_args | Array   | Custom compiler arguments                          |
| -q    | --quiet         | Boolean | Supress all output                                 |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- clang
- xxh3sum (xxhash) | xxhsum (xxhash)

## Source

[clangc](https://github.com/AhmedOsman101/shellScripts.git/blob/main/bash/clangc)
