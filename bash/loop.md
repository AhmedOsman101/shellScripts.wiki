# loop

## Description

Repeats a given command or block of code for n times

## Usage

```bash
loop (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Repeats a given command or block of code for n times

Required Arguments:
    -n,--iterations v : String. Number of iterations 

Optional Arguments:
    -c,--clear : Boolean. Clear the output after each iteration 
    -d,--delay v : String. Delay in seconds between iterations (Default "0")
```

## Flags & Options

| Short | Long         | Type    | Required | Description                           |
| ----- | ------------ | ------- | -------- | ------------------------------------- |
| -c    | --clear      | Boolean | Optional | Clear the output after each iteration |
| -d    | --delay      | String  | Optional | Delay in seconds between iterations   |
| -n    | --iterations | String  | Required | Number of iterations                  |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- gum

## Source

[loop](https://github.com/AhmedOsman101/shellScripts/blob/main/loop)
