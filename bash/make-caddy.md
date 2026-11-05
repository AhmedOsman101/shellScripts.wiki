# make-caddy

## Description

Creates a Caddy reverse proxy site for local development: writes a site
config to /etc/caddy/sites, generates a local TLS certificate with
mkcert, adds a /etc/hosts entry, and restarts Caddy to apply it.

## Usage

```bash
make-caddy (c) 2024-2026: Ahmad Othman <ahmad.ali.othman@outlook.com>

Creates a Caddy reverse proxy site for local development: writes a site
config to /etc/caddy/sites, generates a local TLS certificate with
mkcert, adds a /etc/hosts entry, and restarts Caddy to apply it.

Required Arguments:
    -s,--source v : String. The local endpoint (e.g. localhost:3000) 
    -t,--target v : String. The target proxy url (e.g. local.dev) 
```

## Flags & Options

| Short | Long     | Type   | Required | Description                              |
| ----- | -------- | ------ | -------- | ---------------------------------------- |
| -s    | --source | String | Required | The local endpoint (e.g. localhost:3000) |
| -t    | --target | String | Required | The target proxy url (e.g. local.dev)    |

## Dependencies

- mkcert
- caddy

## Source

[make-caddy](https://github.com/AhmedOsman101/shellScripts/blob/main/make-caddy)
