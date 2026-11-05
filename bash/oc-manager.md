# oc-manager

## Description

A script for managing OpenCode web interface instances

## Usage

```bash
oc-manager (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

A script for managing OpenCode web interface instances

Optional Arguments:
    -c,--corsDomains v[, ...] : Array. Additional domains to allow for CORS. Pass this argument multiple times for multiple values. 
    -d,--mdnsDomain v : String. custom domain name for mDNS service (default: opencode.local) 
    -m,--mdns : Boolean. enable mDNS service discovery (defaults hostname: 0.0.0.0) 
    -n,--hostname v : String. Which hostname to listen on (default: 127.0.0.1) 
    -p,--port v : String. Which port to listen on 
    -r,--pure : Boolean. Run without external plugins 
    -s,--password v : String. Add a password to your server 
    -u,--username v : String. Which username to use (default: opencode) 

Subcommands:
    start        Start the OpenCode web interface server
    stop|kill    Stop the running server and config watcher
    restart      Restart the server (stop then start)
    status       Show PID and access URLs
    pid          Show only the server PID
```

## Flags & Options

| Short | Long          | Type    | Required | Description                                                   |
| ----- | ------------- | ------- | -------- | ------------------------------------------------------------- |
| -c    | --corsDomains | Array   | Optional | Additional domains to allow for CORS                          |
| -d    | --mdnsDomain  | String  | Optional | custom domain name for mDNS service (default: opencode.local) |
| -m    | --mdns        | Boolean | Optional | enable mDNS service discovery (defaults hostname: 0.0.0.0)    |
| -n    | --hostname    | String  | Optional | Which hostname to listen on (default: 127.0.0.1)              |
| -p    | --port        | String  | Optional | Which port to listen on                                       |
| -r    | --pure        | Boolean | Optional | Run without external plugins                                  |
| -s    | --password    | String  | Optional | Add a password to your server                                 |
| -u    | --username    | String  | Optional | Which username to use (default: opencode)                     |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- opencode | opencode (opencode-bin)
- ansifilter
- watchexec

## Source

[oc-manager](https://github.com/AhmedOsman101/shellScripts/blob/main/oc-manager)
