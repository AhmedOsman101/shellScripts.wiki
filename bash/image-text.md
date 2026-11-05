# image-text

## Description

Generates a blank image with text on it

## Usage

```bash
image-text (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Generates a blank image with text on it

Required Arguments:
    -m,--message v : String. The text to be written on the image 

Optional Arguments:
    -w,--width v : String. The image's width in pixels (Default "1280")
    -t,--height v : String. The image's height in pixels (Default "720")
    -b,--background v : String. Background color (Default "black")
    -f,--foreground v : String. Text color (Default "white")
    -s,--font-size v : String. Text font size (points) (Default "50")
    -e,--extension v : String. The image's extension (Default "png")
    -n,--name v : String. The image's name (Default "blank")
```

## Flags & Options

| Short | Long         | Type   | Required | Description                         |
| ----- | ------------ | ------ | -------- | ----------------------------------- |
| -w    | --width      | String | Optional | The image's width in pixels         |
| -t    | --height     | String | Optional | The image's height in pixels        |
| -b    | --background | String | Optional | Background color                    |
| -f    | --foreground | String | Optional | Text color                          |
| -s    | --font-size  | String | Optional | Text font size (points)             |
| -e    | --extension  | String | Optional | The image's extension               |
| -n    | --name       | String | Optional | The image's name                    |
| -m    | --message    | String | Required | The text to be written on the image |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- magick (imagemagick)

## Source

[image-text](https://github.com/AhmedOsman101/shellScripts/blob/main/image-text)
