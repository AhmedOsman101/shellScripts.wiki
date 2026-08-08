# yt-music-playlist

## Description

Lists the playlists in your YouTube Music library using the `ytmusicapi` library with OAuth credentials from `browser.json`. After you pick a playlist by number, it prints every track as `title - artist(s)`. Use it to quickly view or extract the contents of any of your YouTube Music playlists from the terminal.

## Installation

No installation needed — the repo is on PATH with a mirror at `~/scripts/yt-music-playlist`. The project is managed with `uv`; install dependencies with:

```bash
cd python/yt-music-playlist && uv sync
```

Before first use, create `browser.json` with your YouTube Music credentials:

```bash
ytmusicapi browser.json
```

## Usage

```bash
yt-music-playlist
```

Example output:

```
1) Road Trip - Upbeat songs for the highway
2) Chill Mix - Laid back tracks
...
Choose a playlist by number: 1
Midnight Drive - The Midnight, Timecop1983
Neon Sunrise - FM-84
...
```

## Source

[yt-music-playlist](https://github.com/AhmedOsman101/shellScripts/tree/python/yt-music-playlist)
