# vercel-status

## Description

Shows the latest n deployments on Vercel

## Usage

```bash
vercel-status (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Shows the latest n deployments on Vercel

Optional Arguments:
    -l,--limit v : String. Limit the number of deployments to show, defaults to the latest deployment (Default "1")
```

## Flags & Options

| Short | Long    | Type   | Required | Description                                                                |
| ----- | ------- | ------ | -------- | -------------------------------------------------------------------------- |
| -l    | --limit | String | Optional | Limit the number of deployments to show, defaults to the latest deployment |

## Dependencies

- curl
- jq
- gum
- nu (nushell)

## Source

[vercel-status](https://github.com/AhmedOsman101/shellScripts/blob/main/vercel-status)
