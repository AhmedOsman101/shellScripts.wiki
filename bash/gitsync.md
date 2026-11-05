# gitsync

## Description

Automates adding, committing with a timestamp, and pushing changes to a Git repository

## Usage

```bash
gitsync (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Automates adding, committing with a timestamp, and pushing changes to a Git repository

Optional Arguments:
    -b,--branch v : String. Specify the branch to work on. Defaults to current branch. (Default "#no-branch#")
    -m,--message : Boolean. Opens an interactive model for adding a custom commit message 
    -s,--staged : Boolean. Commits the staged changes only, no auto stage 
```

## Flags & Options

| Short | Long      | Type    | Required | Description                                                   |
| ----- | --------- | ------- | -------- | ------------------------------------------------------------- |
| -b    | --branch  | String  | Optional | Specify the branch to work on. Defaults to current branch.    |
| -m    | --message | Boolean | Optional | Opens an interactive model for adding a custom commit message |
| -s    | --staged  | Boolean | Optional | Commits the staged changes only, no auto stage                |

## Dependencies

- git
- gum
- commit-sage (commit-sage-bin)

## Source

[gitsync](https://github.com/AhmedOsman101/shellScripts/blob/main/gitsync)
