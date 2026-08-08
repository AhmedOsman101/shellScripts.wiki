# timewarp

## Description

Calculates the speed required for relativistic time dilation so that a given amount of time for a traveler feels like a different amount of time for a stationary observer. Uses the Lorentz factor to compute the traveler's speed as a fraction of the speed of light, and formats the input times with `sec2time` for readable output.

## Installation

No installation needed (runs directly as a Lua script).

## Usage

```bash
timewarp.lua 86400 3600
# Output: To make 1day feel like 1h in normal speed
# The traveler must move at speed 298936734.62m/s which is 99.7145% the speed of light
```

Without arguments, the script prompts interactively:

```bash
timewarp.lua
# Enter how much passes for normal person: 86400
# Enter how much passes for you (traveler): 3600
```

## Source

[timewarp](https://github.com/AhmedOsman101/shellScripts/blob/lua/timewarp.lua)
