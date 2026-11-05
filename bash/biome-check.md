# biome-check

## Description

Runs the check command and fixes changes with biome.js

## Usage

```bash
biome-check (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Runs the check command and fixes changes with biome.js

Optional Arguments:
    -s,--summary : Boolean. Change the reporter type to summary 
    -u,--unsafe : Boolean. Apply unsafe fixes 
    -m,--max-diagnostics v : String. Limit the amount of diagnostics displayed. When 'none' is provided, the limit is lifted. (Default "20")
```

## Flags & Options

| Short | Long              | Type    | Required | Description                                                                              |
| ----- | ----------------- | ------- | -------- | ---------------------------------------------------------------------------------------- |
| -s    | --summary         | Boolean | Optional | Change the reporter type to summary                                                      |
| -u    | --unsafe          | Boolean | Optional | Apply unsafe fixes                                                                       |
| -m    | --max-diagnostics | String  | Optional | Limit the amount of diagnostics displayed. When 'none' is provided, the limit is lifted. |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- biome

## Source

[biome-check](https://github.com/AhmedOsman101/shellScripts/blob/main/biome-check)
