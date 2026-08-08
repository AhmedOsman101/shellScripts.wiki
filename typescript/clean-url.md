# clean-url

## Description

Cleans and shortens URLs by stripping tracking parameters, query strings, and fragments. Handles Google search URLs, Google redirects, and URL-encoded links, resolving them to their bare destination. Use it when you want to share a link without utm tags, redirect wrappers, or other cruft.

## Installation

```bash
./typescript/release.sh
```

This compiles all TypeScript projects. The binary is installed to `~/scripts/bin/clean-url` and run directly as `clean-url`.

## Usage

```bash
clean-url "https://www.example.com/page?utm_source=email&ref=sidebar#section-1"
# Output: https://www.example.com/page
```

With no argument, the script prompts interactively:

```bash
clean-url
# Enter a URL to clean: https://www.google.com/url?url=https%3A%2F%2Fexample.com
# Output: https://example.com
```

Self-test with a built-in suite of example URLs:

```bash
clean-url --test
```

## Source

[clean-url](https://github.com/AhmedOsman101/shellScripts/tree/typescript/clean-url)
