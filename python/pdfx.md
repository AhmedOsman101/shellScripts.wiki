# pdfx

## Description

Extracts full context from a PDF for coding agents — metadata, bookmarks/outline, links, tables, and per-page text rendered as Markdown. Detects scanned PDFs and runs local OCR (rapidocr-onnxruntime) to recover text, and optionally uses the LlamaParse cloud API for richer Markdown extraction.

## Installation

```bash
cd python/pdfx && uv sync
```

Optional extras for OCR and cloud extraction:

```bash
uv pip install rapidocr-onnxruntime   # local OCR for scanned PDFs
# copy .env.example to .env and set LLAMA_PARSE_API_KEY for LlamaParse
```

## Usage

```bash
pdfx file.pdf
pdfx file.pdf > context.txt
pdfx file.pdf --chunk 12000
pdfx file.pdf --llamaparse
pdfx file.pdf --llamaparse agentic
```

The `pdfx` wrapper at `~/scripts/pdfx` (a `runpy` mirror, since the repo is on `PATH`) runs the script via `uv`.

Output includes `# Metadata`, `=== OUTLINE / BOOKMARKS ===`, and `=== TEXT BY PAGE ===` sections, plus `### Links` and `### Tables` per page when present.

| Flag                  | Description                                                                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--chunk CHARS`       | Insert chunk break markers every N characters                                                                                                                 |
| `--llamaparse [TIER]` | Use the LlamaParse cloud API; tiers: `fast`, `cost_effective` (default), `agentic`, `agentic-full`, `agentic_plus`. Falls back to local extraction on failure |

## Source

[pdfx](https://github.com/AhmedOsman101/shellScripts/tree/python/pdfx)
