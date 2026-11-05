# piper-say

## Description

Text-to-speech script using Piper TTS and mpv
Supports Pandoc input, Markdown, Word, PDF, HTML, URLs, and raw text
Can pipe audio live or save to WAV

## Usage

```bash
piper-say (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Text-to-speech script using Piper TTS and mpv
Supports Pandoc input, Markdown, Word, PDF, HTML, URLs, and raw text
Can pipe audio live or save to WAV

Optional Arguments:
    -l,--list : Boolean. Lists available voices 
    -v,--voice v : String. The voice to use 
    -o,--output v : String. Optional output WAV file path 
    -y,--yes : Boolean. Answer all questions with yes 
    -c,--clear : Boolean. Clears the cache directory 
```

## Flags & Options

| Short | Long     | Type    | Required | Description                   |
| ----- | -------- | ------- | -------- | ----------------------------- |
| -l    | --list   | Boolean | Optional | Lists available voices        |
| -v    | --voice  | String  | Optional | The voice to use              |
| -o    | --output | String  | Optional | Optional output WAV file path |
| -y    | --yes    | Boolean | Optional | Answer all questions with yes |
| -c    | --clear  | Boolean | Optional | Clears the cache directory    |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- piper-tts (piper-tts-git) | piper-tts
- aplay | mpv
- b2sum (coreutils)

## Source

[piper-say](https://github.com/AhmedOsman101/shellScripts/blob/main/piper-say)
