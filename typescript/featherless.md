# featherless

## Description

CLI tool to chat with the Featherless AI API (`api.featherless.ai/v1/chat/completions`). Sends a prompt with a curated engineering system prompt and streams the response, separating reasoning from the final answer. Interactive model picker when no model is given, plus `--quiet` mode to hide reasoning and section headers.

## Installation

```bash
typescript/release.sh
```

## Usage

```bash
featherless "explain OOP"
# Interactive model selection (numbered list) when no -m flag

featherless "your question" -m Qwen/Qwen3.5-397B-A17B
# Quiet mode, no reasoning or headers:
featherless "explain OOP" --model openai/gpt-oss-120b -q
```

Requires the `FEATHERLESS_API_KEY` environment variable. If no prompt is given on the command line, the tool asks for one interactively.

```bash
export FEATHERLESS_API_KEY=your-key-here
featherless "what is a monad?" -m deepseek-ai/DeepSeek-V4-Pro -q
# Output: streamed answer only (reasoning suppressed by -q)
```

## Source

[featherless](https://github.com/AhmedOsman101/shellScripts/tree/typescript/featherless)
