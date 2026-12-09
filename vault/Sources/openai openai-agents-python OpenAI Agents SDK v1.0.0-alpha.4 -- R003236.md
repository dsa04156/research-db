---
type: research-source
item_id: 3236
title: "openai/openai-agents-python OpenAI Agents SDK v1.0.0-alpha.4"
source: "github-release"
published: "2026-12-04T03:46:21Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "url:5f11de0ecd2801a3ade7ed48e8b5743df1889abdb213ae1ae448f6db6854d999"
url: "https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4"
generated_by: codex-research-db
aliases:
  - "openai/openai-agents-python OpenAI Agents SDK v1.0.0-alpha.4"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# openai/openai-agents-python OpenAI Agents SDK v1.0.0-alpha.4

[원문 열기](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `github-release`
- 검토 상태: `pending`
- Zotero: created (`RG7ZIFSF`)
- 발행일: 2026-12-04T03:46:21Z
- 저자: markstuart-oai
- 식별자: `url:5f11de0ecd2801a3ade7ed48e8b5743df1889abdb213ae1ae448f6db6854d999`

## 요약·초록

# OpenAI Agents SDK v1.0.0-alpha.4 Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3. ## Highlights - Validate final answers against JSON Schema before returning them to callers. - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform. - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool. - Use the A2A client to contact approved endpoints and continue tasks that need more input. - Store session checkpoints in Redis, filter conversation snapshots before storage, and trace streams with OpenTelemetry. - Test offline with scripted Responses API replies and explore new sandbox examples. ## Upgrade - Replace deprecated Codex `Runner` calls with `agent.run()`. Omit the deprecated `Agent.name`. - Replace `RealtimeRunner` with `agent.start()`. - Upgrade all workers sharing a SQLite session database together. For v0 applications, keep the Python loop by moving most `agents` imports to `openai_agents.classic`. Move Realtime imports to `openai_agents.realtime`. See the [v1 import mapping](https://github.com/openai/openai-agents-python/blob/v1-alpha/MIGRATION.md#update-existing-imports). ## Install Install the compiled GitHub release wheel for your platform. The wheels support standard 64-bit CPython 3.10-3.14 and include the Codex runtime. No Rust toolchain is needed. Use a virtual environment. Keep v0 in a separate environment because both versions use the `openai-agents` package name. Choose your platform below. pip verifies the SHA-256 digest. **Linux x86-64 (glibc 2.28 or newer)** ```sh python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.4/openai_agents-1.0.0a4-cp310-abi3-manylinux_2_28_x86_64.whl#sha256=d2a45e49bae501d10a196b812ae3ba2b252be384e3e60891b9c51158fb7017e9" ``` **Linux ARM64 (glibc 2.28 or newer)** ```sh python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.4/openai_agents-1.0.0a4-cp310-abi3-manylinux_2_28_aarch64.whl#sha256=dd4589c1ebac43b76d4f85036725092fa153788fce28c5b993a26f46cf94014d" ``` **macOS 11 or newer on Apple Silicon** ```sh python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.4/openai_agents-1.0.0a4-cp310-abi3-macosx_11_0_arm64.whl#sha256=f70e1696a01c83a8082e8e3fed676022005681e6d1987e3d18a9fe77baf6dd6e" ``` **Windows x64** ```powershell python -m pip install --only-binary=:all: "https://github.com/openai/openai-agents-python/releases/download/v1.0.0-alpha.4/openai_agents-1.0.0a4-cp310-abi3-win_amd64.whl#sha256=1295f9d12af5fbb447b6e71757a71a38513c7e8e6591a9336c00f32388d270b0" ``` Check the installation offline. This check is unbilled and requires no API key. ```sh python -I -m openai_agents.codex ``` Expect Codex runtime version `0.172.0`. ## Run a history tutor Set `OPENAI_API_KEY` to your OpenAI API key and `OPENAI_MODEL` to a Codex-compatible model available to your project. Save this as `tutor.py`. ```python import asyncio import os from openai_agents import Agent async def main(): agent = Agent( model=os.environ["OPENAI_MODEL"], instructions="Answer history questions clearly.", ) prompt = "When did the Western Roman Empire fall?" result = await agent.run(prompt) print(result.output_text) asyncio.run(main()) ``` Run the tutor to make a billable OpenAI Responses API request. ```sh python tutor.py ``` Expect an answer mentioning 476 CE. ## Release details [Full changelog](https://github.com/openai/openai-agents-python/compare/v1.0.0-alpha.3...v1.0.0-alpha.4) [Wheel build](https://github.com/openai/openai-agents-python/actions/runs/47254419254)

## 내 메모
