# git-commit

## Description

Adds a conventinal commit message or generates one with AI

## Usage

```bash
git-commit (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Adds a conventinal commit message or generates one with AI

Optional Arguments:
    -a,--ai : Boolean. Use AI to generate the message 
    -y,--yes : Boolean. Answer yes to all the prompts 
    -l,--local : Boolean. Commit changes without confirmation (no push) 
    -p,--push : Boolean. Commit and push without confirmation 
    -e,--edit : Boolean. Edit the message before committing 
```

## Flags & Options

| Short | Long    | Type    | Required | Description                                   |
| ----- | ------- | ------- | -------- | --------------------------------------------- |
| -a    | --ai    | Boolean | Optional | Use AI to generate the message                |
| -y    | --yes   | Boolean | Optional | Answer yes to all the prompts                 |
| -l    | --local | Boolean | Optional | Commit changes without confirmation (no push) |
| -p    | --push  | Boolean | Optional | Commit and push without confirmation          |
| -e    | --edit  | Boolean | Optional | Edit the message before committing            |

## Dependencies

- git
- rg (ripgrep)
- gum
- mdcat | glow | lowdown
- commit-sage (commit-sage-bin)

## Source

[git-commit](https://github.com/AhmedOsman101/shellScripts/blob/main/git-commit)
