# gen-pass

## Description

Generates a random password or a memorable passphrase

## Usage

```bash
gen-pass (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Generates a random password or a memorable passphrase

Optional Arguments:
    -l,--length v : String. Length of a random password (ignored with -m|--memorable) (Default "16")
    -s,--symbols : Boolean. Include symbols in a random password (ignored with -m|--memorable) 
    -m,--memorable : Boolean. Generate a memorable passphrase instead of a random password 
    -w,--words v : String. Number of words in a memorable passphrase (ignored without -m) (Default "3")
    -c,--case v : String. Word case in a memorable passphrase: as-is, lower, upper, first, capitalize, alternating, random (Default "capitalize")

Examples:
    gen-pass                16-character random password
    gen-pass -l 24 -s       24 characters including symbols
    gen-pass -m             memorable passphrase (e.g. Apple-Tiger-Moon7)
    gen-pass -m -w 4 -c lower

Memorable mode uses xkcdpass when installed; otherwise it falls back to the
system dictionary (or gibberish) and ignores --case and the trailing digit.
```

## Flags & Options

| Short | Long        | Type    | Required | Description                                                                                      |
| ----- | ----------- | ------- | -------- | ------------------------------------------------------------------------------------------------ |
| -l    | --length    | String  | Optional | Length of a random password (ignored with -m                                                     | --memorable) |
| -s    | --symbols   | Boolean | Optional | Include symbols in a random password (ignored with -m                                            | --memorable) |
| -m    | --memorable | Boolean | Optional | Generate a memorable passphrase instead of a random password                                     |
| -w    | --words     | String  | Optional | Number of words in a memorable passphrase (ignored without -m)                                   |
| -c    | --case      | String  | Optional | Word case in a memorable passphrase: as-is, lower, upper, first, capitalize, alternating, random |

## Dependencies

- xkcdpass | words

## Source

[gen-pass](https://github.com/AhmedOsman101/shellScripts/blob/main/gen-pass)
