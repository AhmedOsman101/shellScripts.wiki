# lib/vscode

## Description

Query VS Code extensions from its local data files

- disabledExtensions: from state.vscdb (ItemTable key 'extensionsIdentifiers/disabled')
- allExtensions / enabledExtensions: from ~/.vscode/extensions/extensions.json
- Lists extension ids, sorted; missing file/db is fatal via log-error

## Usage

Include this library in your script:

```bash
# shellcheck source=lib/vscode.sh
source "$(include "lib/vscode.sh")
```

## Source

[lib/vscode.sh](https://github.com/AhmedOsman101/shellScripts/blob/main/lib/vscode.sh)
