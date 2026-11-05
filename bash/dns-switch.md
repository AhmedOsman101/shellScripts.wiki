# dns-switch

## Description

Switches the active link's DNS between NextDNS, Cloudflare, Google, Quad9, and AdGuard, with saved-state rollback

## Usage

```bash
dns-switch (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Switches the active link's DNS between NextDNS, Cloudflare, Google, Quad9, and AdGuard, with saved-state rollback

Optional Arguments:
    -l,--list : Boolean. List known DNS providers 
    -s,--status : Boolean. Show the current DNS state 
    -r,--restore : Boolean. Restore the state saved before the first switch 
    -n,--dry-run : Boolean. Print commands without changing anything 

Positional Arguments:
    provider     One of: nextdns cloudflare google quad9 adguard, restore
                 Omit to list providers.

Examples:
    dns-switch nextdns
    dns-switch cloudflare
    dns-switch status
    dns-switch restore

This is a runtime per-link switch through systemd-resolved. NextDNS remains
the boot default; use 'dns-switch restore' to roll back the first switch.
```

## Flags & Options

| Short | Long      | Type    | Required | Description                                     |
| ----- | --------- | ------- | -------- | ----------------------------------------------- |
| -l    | --list    | Boolean | Optional | List known DNS providers                        |
| -s    | --status  | Boolean | Optional | Show the current DNS state                      |
| -r    | --restore | Boolean | Optional | Restore the state saved before the first switch |
| -n    | --dry-run | Boolean | Optional | Print commands without changing anything        |

## Positional Arguments

This script accepts positional arguments after `--`.

## Dependencies

- resolvectl | systemctl (systemd)
- nmcli (networkmanager)
- ip (iproute2)

## Source

[dns-switch](https://github.com/AhmedOsman101/shellScripts/blob/main/dns-switch)
