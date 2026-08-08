# spotifyctl

## Description

Controls MPRIS-compatible media players (Spotify, VLC, etc.) over D-Bus from the command line. Sends transport commands (play, pause, next, previous, stop, raise) to the active player, prints live status to stdout for status bars/polybar, and reports metadata and player lists on demand.

## Installation

```bash
cd python/spotifyctl
uv sync
```

The repo is intended to be added to PATH, so run directly after that:

## Usage

```bash
spotifyctl play          # Resume playback
spotifyctl pause         # Pause playback
spotifyctl play-pause    # Toggle play/pause
spotifyctl next          # Skip to next track
spotifyctl previous      # Go to previous track
spotifyctl stop          # Stop playback
spotifyctl status        # Print current status line (icon + artist - title)
spotifyctl current       # Print playing/paused/Offline
spotifyctl list          # List players and their state
spotifyctl metadata      # Dump the active player's full metadata
spotifyctl raise         # Bring the player window to front
```

Examples:

```bash
spotifyctl status
# Output: ⏵ Radiohead - Karma Police

spotifyctl current
# Output: playing

spotifyctl list
# Output: spotify : playing
#         vlc : paused
```

With no command, it runs as a daemon emitting the status line whenever it changes (for use in status bars):

```bash
spotifyctl -b vlc           # ignore VLC, watch all other players
spotifyctl -w spotify       # watch only Spotify
spotifyctl -f "{:artist:{artist} - :}{:title:{title}:}{:-title:{filename}:}"
```

Options:

- `-b, --blacklist <BUS_NAME>`: ignore a player by bus name (repeatable, e.g. `-b vlc -b audacious`)
- `-w, --whitelist <BUS_NAME>`: permit only the given players; overrides `--blacklist`
- `-f, --format <STRING>`: output format with `{:tag:...:}` placeholders and polybar `%{...}` tags
- `--trunc <STRING>`: truncation suffix (default `…`)
- `--max-length <N>`: maximum output length before truncation (default 100)
- `--icon-playing / --icon-paused / --icon-stopped / --icon-none`: per-state icons

Format tags include `artist`, `album`, `title`, `track`, `genre`, `disc`, `date`, `year`, `url`, `filename`, `length`, `fmt-length`, `cover`, `duration`, `position`, `icon`, and `icon-reversed`.

## Source

[spotifyctl](https://github.com/AhmedOsman101/shellScripts/tree/python/spotifyctl)
