---
type: research-source
item_id: 3235
title: "openai/openai-agents-python OpenAI Agents SDK v1.0.0-alpha.5"
source: "github-release"
published: "2026-12-07T19:05:24Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "url:bbbe8319271c751136d0af0b45fb70391b97db0cadbf70ab930dc7971f3c8c92"
url: "https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5"
generated_by: codex-research-db
aliases:
  - "openai/openai-agents-python OpenAI Agents SDK v1.0.0-alpha.5"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# openai/openai-agents-python OpenAI Agents SDK v1.0.0-alpha.5

[원문 열기](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `github-release`
- 검토 상태: `pending`
- Zotero: created (`5J8FKRH5`)
- 발행일: 2026-12-07T19:05:24Z
- 저자: markstuart-oai
- 식별자: `url:bbbe8319271c751136d0af0b45fb70391b97db0cadbf70ab930dc7971f3c8c92`

## 요약·초록

# OpenAI Agents SDK v1.0.0-alpha.5 Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit. Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings. ## Highlights - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text. - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total. - Check user input, tool calls, and final answers with guardrails. Use `RunHooks` to observe model requests, responses, and tool calls. - Steer an active turn by ID or stop after the current tools finish. You can also detach the stream reader and keep the event loop running until the turn ends. - Compact session history on demand and resume a pending local tool approval after a worker restarts. ## Upgrade from alpha.4 Set `DOCKER_HOST` on the executor before starting `codex exec-server`. Setting it only on the Python client won't send it to a separate executor. In an async function, use your existing `sandbox`, `agent`, and `prompt` to opt in for one run. Supply the setting again when you restore the session. ```python from dataclasses import replace executor = replace(sandbox, inherit_env="all") result = await agent.run(prompt, environment=executor) ``` For v0 applications, see the [v1 import mapping](https://github.com/openai/openai-agents-python/blob/v1-alpha/MIGRATION.md#update-existing-imports). ## Install Use a separate virtual environment for v1. Both v0 and v1 use the package name `openai-agents`. The wheels support standard 64-bit CPython 3.10 through 3.14 and include the Codex runtime. You don't need Rust. Choose the command for your platform. pip checks the SHA-256 digest. **Linux x86-64 (glibc 2.28 or newer)** ```sh python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.5/openai_agents-1.0.0a5-cp310-abi3-manylinux_2_28_x86_64.whl#sha256=71a21c645ad38d2604cdc7edf4b23cdd50d93b73e63c4393e541e1d19f925537" ``` **Linux ARM64 (glibc 2.28 or newer)** ```sh python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.5/openai_agents-1.0.0a5-cp310-abi3-manylinux_2_28_aarch64.whl#sha256=2126cf2648a3850fc25f65f5fd649dec98f02212dbd8ebd8441d779bc069c604" ``` **macOS 11 or newer on Apple Silicon** ```sh python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.5/openai_agents-1.0.0a5-cp310-abi3-macosx_11_0_arm64.whl#sha256=a020465f056e8e5fcd31b0d5cf88b5b472c91b6d86344c88ef59b2e0a5f42355" ``` **Windows x64** ```powershell python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.5/openai_agents-1.0.0a5-cp310-abi3-win_amd64.whl#sha256=60b1a0d786c72f73a483e0f4838b3321cd086a4592f4db24e5df86f0bb5a4dbc" ``` Check the installed runtime offline. This command needs no API key and should print `0.172.0`. ```sh python -I -m openai_agents.codex ``` ## Run a history tutor Set `OPENAI_API_KEY` to your OpenAI API key and `OPENAI_MODEL` to a Codex-compatible model available to your project. Save this example as `tutor.py`. ```python import asyncio import os from openai_agents import Agent async def main(): agent = Agent( model=os.environ["OPENAI_MODEL"], instructions="Answer history questions clearly and concisely.", ) prompt = "When did the Western Roman Empire fall?" result = await agent.run(prompt) print(result.output_text) asyncio.run(main()) ``` Running the tutor makes a billable Responses API request. Expect an answer that mentions 476 CE. ```sh python tutor.py ``` ## Release details [Full changelog](https://github.com/openai/openai-agents-python/compare/v1.0.0-alpha.4...v1.0.0-alpha.5) · [Wheel build](https://github.com/openai/openai-agents-python/actions/runs/47888150540)

## 내 메모
