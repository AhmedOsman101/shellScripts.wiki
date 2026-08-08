# mediactl

## Description

Monitors MPRIS media players over the DBus session bus and reflects playback state into a Polybar module using `polybar-msg` hooks. Shows the current track (artist - title, truncated to 35 characters), updates the play/pause icon, and shows or hides the previous/next controls depending on whether any player is active. Uses DBus signals with a 1-second polling fallback for reliability.

## Installation

```bash
typescript/release.sh
```

## Usage

Run it as a background daemon, typically launched from your Polybar config or window manager autostart:

```bash
mediactl
```

On startup it connects to the DBus session bus, discovers active MPRIS players, and begins emitting Polybar hook messages:

```text
Starting MPRIS Media Control for Polybar...
Connected to DBus session bus
```

The script interacts with a Polybar module using hooks. For example, when a track is playing it emits `polybar-msg action "#media.1" "Artist - Title"`, and `#playpause.1`/`#playpause.2` for playing/paused states. When no player is active it hides the media and controls modules (hook `0`).

Debug mode enables verbose logging of DBus messages, signals, and state changes:

```bash
DEBUG=1 mediactl
```

## Source

[mediactl](https://github.com/AhmedOsman101/shellScripts/tree/typescript/mediactl)
