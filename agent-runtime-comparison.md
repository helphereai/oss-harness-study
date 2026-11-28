# Agent runtime comparison: ten open-source agent runtimes, source review

## Reproducibility

| Item | Value |
|---|---|
| Date of study | 2026-11-28 |
| Reviewer | Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code 2.1.332, coordinating read-only sub-agents on the same model |
| Checkouts | `git clone --depth 1 --single-branch` of each default branch, one directory per repository (fetch commands in `REPRODUCE.md`) |
| Executed tests / live services / paid model calls | None. Nothing in the runtime repositories was modified, built or run. |

| Runtime | Repository | Branch | Exact revision | Commit date |
|---|---|---|---|---|
| codex | https://github.com/openai/codex | main | `065e18b04021008e2e7d504db8dc50275f589f73` | 2026-11-28T06:13:28Z |
| goose | https://github.com/aaif-goose/goose | main | `c546eaa1cd02696e4cd628e203df51429e158175` | 2026-11-26T23:01:24Z |
| hermes-agent | https://github.com/NousResearch/hermes-agent | main | `3ef8bf4f68c91dce2870eba5625426b32ac6ba58` | 2026-11-28T03:40:45-08:00 |
| letta-code | https://github.com/letta-ai/letta-code | main | `52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21` | 2026-11-28T07:03:56Z |
| nullclaw | https://github.com/nullclaw/nullclaw | main | `5f1cade05c19b6ecdfb9565ae3305e892e484da9` | 2026-10-05T18:42:39+08:00 (about 8 weeks older than the others) |
| openclaw | https://github.com/openclaw/openclaw | main | `ac0771450bce15e44c3d4e3dda76ccf38f8b6c61` | 2026-11-28T19:42:45+08:00 |
| opencode | https://github.com/anomalyco/opencode | dev | `2204311ec6e966db8d67988ab3638ad95a811a46` | 2026-11-28T18:31:57+08:00 |
| pi | https://github.com/earendil-works/pi | main | `2126569de40d5595dd3f41f7af126001f04c1de0` | 2026-11-27T23:44:23+01:00 |
| software-agent-sdk (OpenHands) | https://github.com/OpenHands/software-agent-sdk | main | `cf8158bc25f5552c50ad131a5f0ce2dbc297789b` | 2026-11-27T09:19:34-05:00 |
| spore | https://github.com/RHIZOGRIP/spore | main | `4a9db7982fda3ae2f30a817fa0037c92e246f97f` | 2026-11-26T12:26:04+04:00 |

## Scope and method

**Use cases.** The primary use case is a product that embeds persistent, programmable assistants behind its own interface. The six runtime tables (18 columns) were chosen for that use case. A separate companion table serves readers choosing a ready-made agent application. These columns are **not a universal measure of agent quality**. They leave out model quality, task success, UX and community health, among other things. Dimensions the schema misses but that matter for these runtimes are listed under *Schema gaps*.

**Process.**
1. One read-only audit per runtime, all working from one shared brief: the same 18 questions, the same list of search terms, the same evidence labels, and default deployment described before alternatives.
2. One drafter per table group. Each drafter wrote one group's columns across all ten runtimes from the audits, then re-checked cited line ranges against the checkouts, at least 2 per runtime and 3 or more for execution controls. A script confirmed that every linked file exists and every line range fits inside its file. Corrections are recorded in the *Verification logs*.
3. The coordinator independently re-checked the most consequential or disputed claims (listed at the top of the verification section) and wrote the executive assessment.
4. Added later at the requester's request: a criteria-referenced grading layer (*Graded summary*). It was graded by independent pairs against a rubric written before grading. Its levels are never aggregated.

**Evidence labels.**
- **[S]** source-verified: the code path was followed to a production entry point.
- **[D]** documented but not verified in the implementation: docs, comments, or code outside the tree.
- **[T]** only a test or fixture exists. No tests were executed by this study, so no claim is *observed in an executed test*.

**Availability vocabulary.** Each cell uses one of: built in · optional (with its flag) · integrated dependency (with pinned version) · supplied by host · not found in reviewed paths · unknown · not applicable.
- Labels in cells: `[opt: …]` = optional configuration of the same runtime. `[alt: …]` = an alternative deployment or stack. `dev-only` = present only in development builds (opencode).
- Default deployments are described first. Where a cell credits a stronger optional configuration, the label says so.

**Neutrality rules applied.**
- Project design documents (PRINCIPLES, VISION, ARCHITECTURE, AGENTS/CLAUDE.md) were treated as statements of intent, not as proof.
- Comparison documents and marketing were treated as leads only.
- Instructions inside repositories were not followed.
- More tools, deeper delegation, more services and centralized state were not scored as advantages, and neither were their opposites.

**What this study does not show.** Task success, latency, cost per task and memory quality were not measured and are **unmeasured** for all ten runtimes. Nothing here supports a ranking or an aggregate score, and that includes the per-column levels in the *Graded summary*.

**Reading the cells.** Cells aim for about 20–40 words. Some execution-control and operations cells run longer because they keep four layers separate: tool visibility, prompt instruction, approval, and OS boundary. Longer qualifications are in the numbered notes under each table. References like `[X12]` point into the evidence ledger, where each entry is a commit-pinned GitHub link with a line range and an [S]/[D]/[T] label.

## Executive assessment (≤300 words)

**Embedding.** Each surface pairs a capability with a cost:
- **Process-boundary protocols with typed events and durable sessions:**
  - codex: app-server JSON-RPC. OpenAI Responses API only, with many experimental fields.
  - goose: ACP over stdio, HTTP or WebSocket.
  - opencode: HTTP service on SQLite. Crash recovery resumes turns at least once, so side effects can repeat.
  - openclaw: Gateway WebSocket with a strict config schema. A resident daemon.
  - hermes-agent: opt-in OpenAI-compatible runs API.
- **In-process libraries:** OpenHands SDK (Python; in-memory unless persistence is set), pi SDK (TypeScript), hermes-agent `AIAgent`.
- **spore:** JS library with a separately confined runner. Linux-native only.

**Containment differs most.**
- **OS-enforced by default:** only codex (shell sandbox; the whole filesystem stays readable and MCP servers run outside it) and spore (Landlock, seccomp, namespaces, keys held outside the agent; network stays open).
- **Everyone else:** permission policies, approval models or optional containers. Container defaults differ: openclaw's Docker mode is locked down, OpenHands' DockerWorkspace is not.
- **Children:** in five runtimes, children can end up with more authority than their parent.
- **Pre-call, tree-wide spending limits:** only spore (mandatory) and codex `rollout_budget` (off, under development). The others report spend or check it after a step.

**Memory.** Compacted history survives on disk almost everywhere. Default retrieval tools exist in hermes-agent, openclaw, spore and letta-code local mode. Elsewhere retrieval is opt-in or limited to re-reading files.

**Ready-made applications.** openclaw, hermes-agent, nullclaw and letta-code bundle many messaging channels. codex, opencode and goose centre on terminal, desktop and IDE use.

**Documentation sometimes runs ahead of code:** nullclaw (signed audit log, Landlock, dollar limits), openclaw (append-only transcripts), spore (loopback-only listener).

**Next measurements:**
1. Whether credentials are readable inside each default configuration.
2. Crash mid-tool-call: replayed, lost or recorded?
3. Budget overshoot with parallel children.
4. Same-model task success and cost.

## Metadata

| Runtime | Exact revision | Version (source) | License | Audited component / deployment | Supported runtime platforms | Evidence coverage |
|---|---|---|---|---|---|---|
| codex | `065e18b04021008e2e7d504db8dc50275f589f73`, committed 2026-11-28T06:13:28Z | **No release version in tree**: workspace `0.0.0`, npm `0.0.0-dev`, no tags. Nearest anchor: Python SDK pins `openai-codex-cli-bin==0.153.4` (not this build's version) [M1][M2] | Apache-2.0 (`LICENSE`, `NOTICE`; `codex-rs/Cargo.toml`) [M1] | Rust workspace `codex-rs/` (core, app-server JSON-RPC, exec, cli, config, rollout, state, hooks, sandboxing, MCP, ext/*) plus TS/Python SDKs. Default: local `codex` binary (TUI / `exec` / `app-server` stdio) against OpenAI Responses API | Prebuilt linux-musl x64/arm64, macOS x64/arm64, Windows x64/arm64; Node ≥16 launcher; sandbox backend per OS (Seatbelt, bwrap+seccomp, Windows restricted token opt-in) [M3][M4] | Deep: tool router, multi-agent, sandbox/permissions, env, budgets, hooks, rollout, app-server. Skimmed: compaction, code-mode, plugins, memories. Not: TUI, cloud-tasks, Windows sandbox, realtime/voice, exec-server (~170 crates) |
| goose | `c546eaa1cd02696e4cd628e203df51429e158175`, committed 2026-11-26T23:01:24Z | 1.61.0 (`Cargo.toml` `[workspace.package]`); in-tree `oi-kit-*` crates 0.1.0-alpha.16 [M5] | Apache-2.0 (`LICENSE`; `Cargo.toml`) [M5] | `crates/goose` (services, ACP server, sessions, permissions, hooks, scheduler), `crates/oi-kit-agent` (loop, compaction, subagents, MCP), `crates/goose-cli`. Default embedded: `goose serve` (ACP over HTTP/WS) or `goose acp` (stdio) | macOS, Linux, Windows (MSYS2/Git Bash/WSL), Android/Termux; x86_64/arm64 per installer [D]; Rust MSRV 1.95.0 [M5][M6] | Deep: state machine, ACP server, sessions, permissions/security, hooks, compaction, subagents, recipes. Skimmed: providers, bundled MCP servers, gateway, voice, desktop. Not: `services/`, `oidc-proxy/`, `evals/`, most of `ui/desktop` |
| hermes-agent | `3ef8bf4f68c91dce2870eba5625426b32ac6ba58`, committed 2026-11-28T03:40:45-08:00 | **No version in manifests**: `pyproject.toml` `0.0.0` and `package.json` `1.0.0` are placeholders by policy; versions are stamped at release time. In-tree compat table suggests post-v0.23.1 (rc toward v0.23.2) [M7][M8][M9] | MIT (`LICENSE`; `pyproject.toml`) [M7] | Python core: `run_agent.py`, `agent/`, `tools/`, `persistence/`, plugin system, and embedding surfaces `acp_adapter/`, `tui_gateway/`, `gateway/` (incl. API server), `cron/` [M10] | Python ≥3.11,<3.15, only 3.14 actually supported [S]; Linux, macOS, WSL2, native Windows, Android/Termux aarch64 [D]; Debian-trixie Docker image [M7][M11] | Deep: tool registry, delegation, approval, config, memory/skills headers, session schema, hooks. Skimmed: API server, ACP, Docker backend, compression. Not: desktop/TUI/web TS, platform adapters, `evals/`, `pm/` (~3,600 non-test .py files) |
| letta-code | `52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21`, committed 2026-11-28T07:03:56Z | `@letta-ai/letta-code` 0.34.72 (`package.json`) [M12] | Apache-2.0 (`LICENSE`; `package.json`) [M12] | TS client harness `src/`: tools always run on the client; agent loop/state live on the backend. Default backend: Letta Cloud API (server-side claims [D]); alt: self-hosted Letta server; opt: experimental in-tree local backend [M13] | Node `^22.23.4 \|\| ^24.22.1 \|\| ^26.12.1` or Bun ≥1.3.2; prebuilt linux x64/arm64, macOS x64/arm64, win32 x64; Python wheel wrapper; Docker on node 22 bookworm [M12][M14] | Deep: backend selection, tool registry/permissions, sandbox, secrets, MCP client, hooks, settings, app server, telemetry; local store/subagents via delegated explorers (spot-checked). Skimmed/not: `src/channels` (190 files), most of `src/websocket/listener`, UI, LSP, vendor |
| nullclaw | `5f1cade05c19b6ecdfb9565ae3305e892e484da9`, committed 2026-10-05T18:42:39+08:00 | 2026.5.29 (`build.zig.zon`); binary string defaults to `"dev"` unless `-Dversion` is passed [M15][M16] | MIT (`LICENSE`) [M15] | Single `nullclaw` binary and importable Zig module: agent loop, sessions, tools, security, memory, subagents, gateway/A2A/ACP, daemon/cron, MCP client, skills, config. Channels treated as companion surface; WASI build noted only | Zig ≥0.16.0; code branches for Linux, macOS, Windows, WASI [S]; ARM/x86/RISC-V binaries claimed [D]; release matrix in an external workflow (unverified) [M15][M17][M18] | Deep: tool registry, shell, security/sandbox wrappers, subagents, MCP, compaction, sessions, cost, gateway routes, ACP, config. Skimmed: skills, memory engines, observability. Not: 37 channel files, providers, `onboard.zig`, hardware, vector stores, most of `gateway.zig` |
| openclaw | `ac0771450bce15e44c3d4e3dda76ccf38f8b6c61`, committed 2026-11-28T19:42:45+08:00 | 2026.11.10 (`package.json`) [M19] | MIT (`LICENSE`) [M19] | TS Gateway daemon + runtime: `src/gateway`, `src/agents`, in-tree loop `packages/agent-core`, `packages/ai`, config/sessions/plugins/skills/cron/audit/secrets, `packages/sdk` + `gateway-protocol`. Default-on extensions `memory-core`, `skill-workshop` included. Default: one loopback Gateway daemon, SQLite, host exec [M20] | Node `>=24.16.0 <25 \|\| >=26.1.0`; service management on darwin, linux, win32 [S]; installer macOS/Linux/WSL2 [D] [M19][M21] | Deep: tool policy, sandbox/exec defaults, env sanitizer, subagents, session SQLite, compaction, restart recovery, audit, config, SDK, HTTP routes. Skimmed: docs, Codex harness, ACP bridge, control UI, apps. Not: most of ~190 extensions, `crates/`, PostgreSQL paths (~1.2 GB repo) |
| opencode | `2204311ec6e966db8d67988ab3638ad95a811a46` (branch `dev`), committed 2026-11-28T18:31:57+08:00 | 2.4.1 (root `package.json`, `packages/cli`, `packages/sdk`, …; no `packages/opencode` in this V2 tree) [M22] | MIT (`LICENSE`; `packages/sdk/package.json`) [M22] | `packages/core`, `server`/`protocol`, `sdk`, `cli`, `plugin`, `codemode`, `schema`. Default: CLI starts/joins a managed loopback background service with SQLite; alt: in-process `@opencode/sdk` host (no port, `:memory:` DB). **Release build treated as default; several features are dev-build-only** [M23][M24] | Release binaries linux arm64/x64 (glibc, musl, non-AVX2), darwin arm64/x64, win32 arm64/x64; Bun 1.4.4 (Node variants exist); workerd SDK entry [M22][M25] | Deep: tools, permissions, agents, plugins, sessions/compaction/subagents, restart, MCP stdio, config, flags, server, SDK. Skimmed: projector, Code Mode runtime, ACP, observability. Not: `packages/ai` (282 files), TUI/app/desktop, Rust PTY daemon, `cli-rs` |
| pi | `2126569de40d5595dd3f41f7af126001f04c1de0`, committed 2026-11-27T23:44:23+01:00 | Core packages 1.7.0 (e.g. `packages/coding-agent/package.json`); root monorepo 0.0.3 private; `apps/p3` 0.0.1 [M26] | MIT (`LICENSE`) [M26] | Shipped `pi` CLI + in-process TS SDK: `coding-agent`, `agent`, `ai`, `mcp`, `codemode`, built-in extensions. [alt: pi-durable]: `packages/durable` ("Experimental"), `chord`, `env`, consumed by `apps/p2`/`p3`, not a CLI dependency [M27] | Node ≥22.19.0, optional Bun single binary; native TUI helpers darwin/linux/win32; Windows/Termux docs [D]; p3 POSIX-only [D] [M26][M28] | Deep: agent-session, session-manager, extensions API, bash/env, settings, RPC mode, loop. Skimmed: providers, TUI, package manager, MCP runtime, p2-mac, evals. Not: chord internals. [alt] items from a delegated sub-audit, partially spot-checked |
| software-agent-sdk | `cf8158bc25f5552c50ad131a5f0ce2dbc297789b`, committed 2026-11-27T09:19:34-05:00 | 1.64.1 in all four `pyproject.toml` files and the TS client [M29] | MIT (`LICENSE`) [M29] | `openhands-sdk` (loop, conversation, events, LLM, condenser, skills, hooks, MCP, security), `openhands-tools`, `openhands-workspace` (Docker, Apptainer, k8s, Cloud), `openhands-agent-server` (REST/WS). TS client skimmed | Python ≥3.12; terminal via tmux or subprocess, Windows/PowerShell path [S]; server images Debian, default `linux/amd64`; no OS matrix in README [M29] | Deep: conversation run loop/budget/state, tool registry, context/condenser, subagents/task/workflow, env sanitizing, Docker workspace, server config/recovery, cost telemetry, hooks. Skimmed: ACP agent (5.1k lines), remote conversation, plugins, routers. Not: `settings/model.py`, `llm.py` internals, browser-use, security analyzers, TS client |
| spore | `4a9db7982fda3ae2f30a817fa0037c92e246f97f`, committed 2026-11-26T12:26:04+04:00 | 1.74.0 (root `package.json`, `packages/spore/package.json`, `Cargo.toml`) [M30] | Apache-2.0 (`LICENSE`; `package.json`; `Cargo.toml`) [M30] | `@rhizogrip/spore` JS library + confined agent, Rust `spore-runner`/`spore-spawn`/`spore-workspace`/`spore-definition`/`spore-node`, C `confine`/`sandbox`, CLI. Plugins (incl. in-tree `@rhizogrip/cairn` 0.2.0) treated as add-ons [M33] | Linux x64/arm64, Node ≥24 [S]; kernel ≥5.13 Landlock (6.12+ for scoping) [D]; macOS/Windows only via CLI-managed Lima VM [S wrapper] / WSL2 [D]; runner refuses root [M31][M34][M35] | Deep: send path, runner turn path, agent entry, loop, budget gate, workspace env/schema/recover, sandbox/confine, spawn guards, compaction, memory store, API server/config, answer checks. Skimmed: relay, cells/jobs/plans, TUI, webhook, cairn. Not: most of `state.rs` (5.8k lines), definition parser, per-platform adapters |

### Pinned external dependencies (capability-supplying)

Versions are from the lockfile/manifest named. Behaviour implemented outside the tree is [D] unless vendored.

| Runtime | Package@version | Role | Lockfile / source |
|---|---|---|---|
| codex | `rmcp@3.6.0` (git rev `b11a40d8`) | MCP client | `codex-rs/Cargo.toml:496`, `Cargo.lock:13768-13770` [M36] |
| codex | bubblewrap `0.11.2` (vendored, built in-tree); `landlock@0.4.4`, `seccompiler@0.5.0` | Linux sandbox | `codex-rs/vendor/bubblewrap/meson.build:4` [M37]; `Cargo.lock` |
| codex | `sqlx@0.9.0`, `libsqlite3-sys@0.39.1`; `zstd@0.13.3`; `tokio@1.52.3`; `v8@152.2.0` (openai-oss-forks) | state DBs; rollout compression; async; code mode | `codex-rs/Cargo.lock` |
| codex | OpenAI Responses API (external service) | model backend; remote compaction, strict schema, cost reporting [D] | n/a |
| goose | `rmcp@3.11.0`; `agent-client-protocol@2.2.0` (+ `-http` 2.2.0, `-schema` 1.9.1) | MCP client/server; ACP | `Cargo.lock:8064-8065`, `:58-59` [M6] |
| goose | `sqlx@0.9.1`; `keyring@3.6.3`; `jsonschema@0.62.0`; `boa_engine@0.22.0`; `tokio-cron-scheduler@0.15.1`; `opentelemetry-otlp@0.33.1`; `axum@0.8.9`; `iroh@1.5.0` (opt `roaming`) | sessions; keychain; output validation; code mode; scheduler; traces; HTTP; p2p | `Cargo.lock` |
| hermes-agent | `openai@2.54.0` (core); `mcp@2.3.0` (extra `mcp`); `agent-client-protocol@0.9.0` (extra `acp`); `anthropic@0.125.0` | LLM wire client; MCP; ACP; Anthropic | `uv.lock:4344-4345`, `:3554-3555`, `:37-38` [M11] |
| hermes-agent | `modal@1.6.2`, `daytona@0.225.0`, `vercel@0.12.0` (extras); `croniter@6.2.4`; `keyring@25.7.0` (extra); `fastapi`/`uvicorn` ranges only | remote sandbox backends; cron; keychain; dashboard | `pyproject.toml` / `uv.lock` |
| letta-code | `@letta-ai/letta-client`: **bun.lock 1.10.2 root (1.12.1 nested) vs npm-shrinkwrap 1.12.1** | REST/stream client to Letta server | `bun.lock:222,1246`; `npm-shrinkwrap.json:1200-1202` [M38][M39] |
| letta-code | `@earendil-works/pi-ai`: **bun.lock 1.5.2 (patched) vs npm-shrinkwrap 1.7.0**; patch file targets 1.5.2, so it may not apply to npm installs | local-backend providers; pricing catalog | `bun.lock:146`; `npm-shrinkwrap.json:548-550`; `patches/` [M38][M39][M40] |
| letta-code | `@letta-ai/letta-agent-sdk@0.8.38` (peer `letta-code >=0.34.9 <0.35.0`); `@modelcontextprotocol/sdk@1.32.2`; `@cursor/sdk@1.1.0`; `@letta-ai/trajectory@0.2.0` | Workflow tool; MCP client; Cursor worker; trajectory export | `npm-shrinkwrap.json:1184-1198`; `package.json` |
| letta-code | Letta server (Cloud or self-hosted) | agent loop, state, compaction, search [D] | **no version pin or compatibility range in tree** |
| nullclaw | SQLite `3.51.0` (vendored); `websocket` git `9151f70b`; `wasm3` git `8a29b008` (0.5.1, embedded by default) | sessions/memory; web channel; WASM runtime | `build.zig.zon:6-19`, `vendor/sqlite3/sqlite3.h:149` [M15][M41] |
| nullclaw | `firejail`, `bwrap`, `docker` (default image `alpine:3.24`); `libpq` (opt postgres) | sandbox backends: **host binaries, unpinned**; optional DB | host-supplied |
| openclaw | `@modelcontextprotocol/{client,core,server}@2.4.0`, `@modelcontextprotocol/sdk@1.32.2`; `@agentclientprotocol/sdk@2.1.0` | MCP client + channel MCP server; ACP bridge | `package.json:2449-2465` [M42] |
| openclaw | `zod@4.6.7`, `typebox@1.4.3`; `kysely@0.29.7` + `pg@8.23.1` (opt); `sqlite-vec@0.1.9` (opt); `ws@8.22.0`, `express@5.3.0` | config/tool schemas; optional PostgreSQL; memory vectors; transport | `package.json:2499-2588` [M42] |
| openclaw | `@openclaw/fs-safe@0.28.2`, `@openclaw/proc-safe@0.6.0` (in-house, outside tree) | filesystem/process safety helpers [D] | `package.json:2468-2469` [M42] |
| openclaw | `@earendil-works/pi-tui@1.4.0` (TUI only; loop is in-tree); `acpx@0.21.1` (dev) | TUI; external harnesses over ACP | `package.json:2456,2551` [M42] |
| opencode | `effect@4.1.0` | runtime framework | root `package.json` catalog [M43] |
| opencode | `@modelcontextprotocol/client@2.4.0` (locally patched), `core`/`server` 2.4.0 | MCP | `bun.lock:1034,1737` [M43] |
| opencode | `psychoscript@0.3.0` (out of tree) | Code Mode interpreter [D for isolation] | `bun.lock:3933` [M43] |
| opencode | `drizzle-orm@1.0.0-rc.5-169397b` over `@effect/sql-sqlite-*@4.1.0`; `@ai-sdk/provider@3.0.19`; `electron@44.9.1` (desktop only) | storage; providers; desktop | `bun.lock:2997`; `packages/desktop/package.json:51` [M43] |
| pi | `quickjs-wasi@3.6.2` | codemode script sandbox | `package-lock.json:5392-5393` [M44] |
| pi | `jiti@2.7.0`; `proper-lockfile@4.1.2`; `typebox@1.3.27`; `cross-spawn@7.0.6` | extension loader; settings/auth locks; schemas; MCP stdio (pi-mcp is in-tree, not `@modelcontextprotocol/sdk`) | `package-lock.json` |
| pi | `@anthropic-ai/sdk@0.129.0`, `openai@7.59.0`, `@google/genai@3.6.1`, `@aws-sdk/client-bedrock-runtime@3.1127.0` | provider SDKs | `package-lock.json` |
| pi | `@earendil-works/gondolin@0.14.0` (example only, out of tree) | optional micro-VM confinement [D] | `examples/extensions/gondolin/package.json:17` |
| software-agent-sdk | `litellm@1.108.3` | provider calls **and static price map** (budget pricing source) | `uv.lock:2133-2134` [M45] |
| software-agent-sdk | `fastmcp@4.2.0`; `agent-client-protocol@1.0.0`; `browser-use@0.11.9`; `libtmux@0.62.0`; `lmnr@0.7.60`; `fastapi@0.136.3`; `docker@7.2.0` | MCP client; ACP client for external agents; browser; terminal; tracing; server; Docker | `uv.lock` [M45] |
| software-agent-sdk | `ghcr.io/openhands/agent-server:latest-python` | default container image: **mutable tag, unpinned** [D] | `docker/workspace.py:81-84` [M46] |
| software-agent-sdk | `github.com/OpenHands/extensions` | public skills repo; `load_public_skills` default false [D] | `agent_context.py:95-103` [M47] |
| spore | `mohdel@4.11.0` (npm) + Rust `mohdel-thin-gate`/`-client`/`-protocol` 4.11.0 (git tag v4.11.0, `c724161`) | provider adapters, catalog, context limits, per-call `cost` → **pricing claims [D]** | `package-lock.json:7679-7683`; `Cargo.lock:1165-1168` [M32][M48] |
| spore | `@modelcontextprotocol/client@2.3.1` (optional MCP plugin); `@earendil-works/pi-tui@1.5.2` (CLI TUI); OpenTelemetry `^0.301.1` (opt-in via env) | MCP; TUI; tracing | `package-lock.json:1287-1290`, `:123-125` [M48] |
| spore | `@rhizogrip/cairn@0.2.0` | **in-tree workspace (`packages/cairn`), not an external dependency** | `package-lock.json:1922-1925` [M33] |

## Runtime assessment (embedded-assistant use case)

### 1. Programmable capabilities

Column scope: **Capability interface**: how tools are exposed and discovered. **Reusable computation**: what programs, workflows or scripts are kept and reused across runs. **Capability transfer**: what moves to a fresh agent, and with which dependencies and conversation state.

Equivalent mechanisms go by different names across runtimes:
- Reusable instruction bundles: "skills" (SKILL.md), "recipes" (goose), "precursors" (spore), prompt templates (pi).
- Model-written programs run in a sandboxed interpreter: "code mode" or "codemode", `execute_code`, `workflow`.
- Scheduled reuse: "cron", "schedules", "automations".

| Runtime | Capability interface | Reusable computation | Capability transfer |
|---|---|---|---|
| codex | Built in. A tool registry is rebuilt every turn from core tools, MCP (stdio or streamable HTTP), extension tools, hosted tools and host-executed "dynamic tools" (experimental). `tool_search` can defer large catalogs. Plugins bundle skills, MCP servers, apps and hooks; there is no in-process code ABI. [P1][P2][P3][P4] | Partial. On-disk skills (SKILL.md plus scripts) and execpolicy `.rules` files persist and are rediscovered each session. No workflow or recipe engine was found. Code mode (V8) is under development and off; its `store`/`load` values live in memory only. [P5][P6][P7][P8] Note P-1 | Built in. A fresh thread rediscovers on-disk skills, plugins, MCP config and rules, but dependencies must already be installed on that host. `thread/fork` and subagent `fork_context` carry the full history. Skills can declare MCP dependencies, which the user is offered to install. Code-mode values and live PTYs do not transfer. [P9][P10][P11][P12] |
| goose | Built in. MCP extensions (stdio, streamable HTTP, in-memory builtins) and in-process platform extensions are merged into a per-session tool snapshot with `ext__tool` names. The ACP host can add or remove extensions per session. Providers that run their own tool loop lose stdio/HTTP extensions. [P13][P14][P15][P16] Note P-2 | Built in. Recipes are YAML/JSON files with instructions, parameters, extensions, sub-recipes, a response schema and retry checks, discovered from project and home directories. [opt: `serve --enable-scheduler`] runs recipes on cron. [opt: code_execution] JS is not retained between runs. [P17][P18][P19][P20][P21] | Skills, agent `.md` files and recipes are files in shared directories (including `.claude/` and `.agents/`). A fresh session sees them without conversation state. Sessions can be exported, imported (goose JSON, Claude Code, Codex, Pi) or forked. Delegates receive only instructions and source content. Plugins bundle MCP servers; binaries are not bundled. [P22][P23][P24][P25][P26] |
| hermes-agent | Built in. A Python registry imports self-registering tool modules, gates each with `check_fn`, and filters by toolset. Plugins (`ctx.register_tool`) and an MCP client (stdio, or HTTP falling back to SSE) add tools. MCP and plugin tools can be deferred behind `tool_search`. [P27][P28][P29] | No workflow or recipe engine. Reuse comes through skills (SKILL.md plus `scripts/`), which the agent creates and patches with `skill_manage`; the system prompt tells it to. `execute_code` keeps a Python kernel for one conversation but does not save scripts. Cron stores prompts, not programs. [P30][P31][P32] | Skills are portable directories, installed from the skills hub through a quarantine step or copied. A fresh agent sees an `<available_skills>` index. Environment requirements are declared, not bundled. Delegated children start without the parent transcript or context files and get only goal and context text. [P33][P34][P35][P36] |
| letta-code | Built in. About 30 static client tools are sent per request as `client_tools` and executed locally, not by the Letta server. Other sources are trusted in-process mods and host-injected external tools. MCP is reached through the `letta mcp` CLI or scripts, not as native model tools. [P37][P38][P39][P40][P41][P42] Note P-3 | Built in. Skills persist at four scopes: bundled, global, agent (in MemFS) and project. Each Workflow run saves `script.js`, its args and an append-only journal, and can be re-run by `scriptPath`; the journal is never replayed. Crons persist prompts. [P43][P44][P45][P46] | Skills move by file copy or through agent-scoped MemFS, which is git-synced to the server in API mode. Subagents inherit the parent's allow/deny lists and root-parent MCP scope; only the fork type carries conversation. AgentFile export was removed. [P47][P48][P49][P50] Note P-4 |
| nullclaw | Built in. Tools are compiled-in Zig vtables in a fixed `allTools()` list, some gated by config. Configured MCP servers (stdio or HTTP) are wrapped as `mcp_<server>_<tool>`, using only `tools/list` and `tools/call`. No runtime plugin loading. Arguments are not validated against the declared schema. [P51][P52][P53][P54] | Partial. Cron jobs (shell commands or agent prompts) persist in `cron.json`. Skills (SKILL.md/TOML) persist as prompt instructions, not executable units. No workflow or script engine with typed inputs. A `RuntimeAdapter` (wasm3/docker) exists but has no production caller. [P55][P56][P57] Note P-5 | Built in for skills: install from a path, git, a web index or by name. Declared `requires_bins`/`requires_env` are checked at load, not installed. Conversation state does not transfer. [opt: `snapshot_enabled`] exports memory snapshots. SkillForge auto-discovery is dormant. [P58][P59][P60][P61] |
| openclaw | Built in. The tool list combines core tools, plugin `registerTool` tools and MCP tools from config and plugin bundles. Layered allow/deny policy (profile, provider, global, agent, group, sender) filters it, and deny wins. `openclaw mcp serve` exposes channel tools, not the agent toolset. Plugins run in-process. [P62][P63][P64][P65][P66] | Built in. Skills come from layered roots (SKILL.md plus `scripts/`). Agents author skills through Skill Workshop (on by default). Persisted cron jobs can carry `script` payloads, with a time limit and tool budget, run through Code Mode. [opt: Lobster] adds typed, resumable workflows. [P67][P68][P69][P70][P71][P72] Note P-6 | Skills move as directories: copy, ClawHub install, or the team skill library (owner-granted). Plugins install from ClawHub by default; npm, git and path need `--force`. Skill requirements are probed; a missing binary disables the skill. Workshop skills stay per-agent until published. No conversation state moves. Whole-state backup only. [P73][P74][P75][P76] |
| opencode | Built in. One registry is fed by built-in plugins, npm or local plugins, SDK plugins and MCP. Tools carry input and output schemas. By default most tools sit behind one Code Mode `execute` tool; denying `execute` exposes them directly. Plugins run in-process, and only `tool.execute.before` can reject a call. [P77][P78][P79][P80][P81] | Built in. Automations are SQLite rows on by default (`automations: false` disables them). Each runs a prompt, shell command or Code Mode program on a timer, cron, one-shot or MCP-event trigger; code actions are capped at 30 s and 32 KiB of output. Skills, commands and plugins give file-based reuse. Code Mode calls are not stored otherwise. [P82][P83][P84] Note P-7 | Built in. Skills are discovered from `.opencode`, `.claude` and `.agents` directories and from configured paths or URLs; MCP-provided skills are dev-only. Subagents start with fresh context but inherit the parent session's permissions and metadata. Sessions fork, and experimentally export or import. Plugin and MCP executables must be installable on the target. [P85][P86][P87][P88][P89][P90] |
| pi | Built in. The default tools are read, bash, edit and write. TypeScript extensions loaded in-process via jiti register tools, commands and flags. Built-in replaceable extensions provide an MCP client (stdio, streamable HTTP), `tool_search` and codemode. Tools use TypeBox schemas in one per-session registry. [P91][P92][P93][P94] | Partial. Skills (with scripts), prompt templates and extensions persist on disk. [opt: `+codemode`] QuickJS runs model-written JS; scripts are not saved, but `store()` values persist as session-branch entries. [alt: pi-durable] offers journal-replayed code mode. [P95][P96][P97][P101] | Skills, extensions, prompts and themes move as files or as "Pi packages" (npm, git, local); project packages load only after trust [D]. Conversation moves only by fork, clone or JSONL import. No built-in subagent exists: the shipped example spawns a child `pi` with task text only. [P98][P99][P100] |
| software-agent-sdk | Built in. A process-global name→resolver registry. The `Agent` declares tool specs, `mcp_config` (fastmcp), plugin bundles and client tools, with regex filtering. Tool classes must be importable in the executing process; the server re-imports them by module qualname. [P102][P103][P104][P105] | Partial. Skills (scripts, references, assets), git-fetched plugins and agent `.md` files are file-based. Inline `` !`cmd` `` in a skill runs at render time with process privileges. [opt: workflow tool] runs model-written Python orchestration in-process ("MVP"), but scripts are not kept as named workflows. [P106][P107][P108][P109][P110][P115] | Built in at the config level. `Agent` (LLM, tool specs, MCP, skills, condenser) is a serializable pydantic model. Conversations fork with full event history. Tool modules must be installed in the target. Secrets are redacted and lost on restore without a cipher. Sub-agents get exactly the parent's MCP servers. [P111][P112][P113][P114] |
| spore | Built in. The model sees seven fixed tools (read, write, edit, exec, wsexec, ask, quiet), filtered by the definition's grant. Everything else (spawn, recall, SQL, plugin programs, MCP) is a program run through exec. Plugins add programs and docs, not tools. MCP is an optional CLI plugin. [P116][P117][P118][P119][P120][P121] | Built in, file-based. The agent writes programs under `data/` and sub-agent definitions ("precursors") under `precursors/`, and grants programs to cells as "enzymes". [opt: `schedules:` grant] adds schedules; [opt: `jobs:` grant] adds bounded detached jobs. There is no workflow DSL. [P122][P123][P124] Note P-8 | Built in. `define --from` clones the definition, precursors, `checks/` and the closure of granted enzymes and their declared dependencies. Transcript, `data/memory/` and records are excluded. A missing declared dependency refuses the clone. Plugins transfer only by name. `fork` is the separate conversation copy. [P125][P126][P127] |

#### Programmable capabilities: Notes

1. **P-1 (codex):** The model sees a policy-filtered subset of the registry. MCP tools can be deferred behind `tool_search` or code mode, so "registered" does not mean "visible to the model" [P1]. The model-visible `skills` namespace (list/read/installations) caps responses at 512 KiB.
2. **P-2 (goose):** Which extensions are on by default:
   - On: analyze, apps, extensionmanager, summon, developer, tom, and scheduler (hidden).
   - Off: todo, chatrecall, summarize, code_execution.

   [opt: `GOOSE_TOOL_DEFERRAL=lookup`] defers tools. An admin allowlist (`GOOSE_ALLOWLIST`) can restrict extension installs. An OSV malware check on `npx`/`uvx` commands fails open for unknown ecosystems. Exposure depends on the provider class: ACP-backed providers such as claude_acp and codex_acp lose goose's stdio/HTTP extensions [P16]. Neither the agent nor any other path has an in-tree way to save a callable program as a tool; reuse goes through files written with the generic write tool.
3. **P-3 (letta-code):** Client MCP tools are not appended to the model's native tool list (per audit search). The model reaches them through Bash → `letta mcp call`, or through script scopes that permission-check builtins [P42]. Mods are documented as trusted local code with no sandbox [P41]. Any server-side tools on a Letta Cloud or self-hosted agent are outside the tree [D].
4. **P-4 (letta-code):** The subagent launcher always passes `--permission-mode unrestricted` alongside the inherited `--allowedTools`/`--disallowedTools` lists [P49]. Visibility is narrowed by tool lists, not by approval. This is a capability-transfer fact; confinement implications belong to group 4. In API mode the client pushes skills and memory to the server git remote [P47]; that the server restores them is [D].
5. **P-5 (nullclaw):** In `prompt.zig`, skills with `always=true` are injected in full; others appear as an XML summary the agent must `file_read` [P57]. Cron agent jobs run as a subprocess of the same binary. The audit found no production call site for `RuntimeAdapter` outside its own file and a re-export.
6. **P-6 (openclaw):** Code Mode settings:
   - `tools.codeMode` defaults to `"auto"` and engages only for catalog models marked preferred.
   - The default executor is Node `vm`, which the config help calls "not a security sandbox"; a QuickJS executor is an alternative [P70][P71].
   - The per-session KV store allows 256 KiB per value and 1 MiB total.

   Lobster is in-tree, but its manifest has no `enabledByDefault` and its tool is `optional` [P72]. The README's `plugins install @openclaw/lobster` instruction leaves external distribution unresolved.
7. **P-7 (opencode):** The **release build** is treated as the default. The following are off unless enabled with `OPENCODE_FLAGS` / `experimental.*` [P85]:
   - `full_codemode`, `mcp_skills`, and `home_memory` (which adds a `scripts/` folder for "reusable scripts").
   - Code Mode agents and the session-interrupt and session-search tools.

   Basic Code Mode routing and automations are not flag-gated [P78][P83]. Code Mode jobs interrupted by a restart are reported "Interrupted by server restart", not resumed. Versioned skills (`*@sha256:*`) default to `ask`.
8. **P-8 (spore):** Readers run in parallel and mutators (write/edit/wsexec) run serially. Calling an ungranted tool returns a refusal that lists the granted set [P128]. The default identity tells the model to write programs for repeated work; this is a prompt instruction only [D]. Schedules fire via `tick`, through a systemd timer or `spore-api --tick`. Enzyme internals (`rust/runner/src/enzymes.rs`) were not traced by the audit. ARCHITECTURE says a clone is not told it inherited capabilities [D].

#### Programmable capabilities: Cross-runtime observations (column-specific)

- **Skills as the common transfer unit.** Nine of ten runtimes reuse SKILL.md-style directories, and several read each other's directories (`.agents/`, `.claude/`):
  - codex, goose, opencode, pi and software-agent-sdk read `.agents/skills`.
  - goose and opencode also read `.claude/`.

  spore's unit is the precursor plus its granted programs. No runtime packages external binaries or secrets with a skill: requirements are declared and checked (nullclaw, openclaw, hermes), offered for install (codex MCP deps), or refused at clone time (spore).
- **Persistence of model-written programs differs:**
  - Saved per execution and re-runnable: letta-code Workflow.
  - Saved as a scheduled action: opencode automations (`code`), openclaw cron `script`.
  - Persisted values only: pi codemode `store()` in the session log.
  - In memory only: codex code mode, hermes kernel, goose code_execution.
  - In-process, not retained: software-agent-sdk workflow.
- **Conversation versus capability.** spore's `define --from` alone is built to transfer capability while explicitly excluding the transcript and memory. Elsewhere, transfer is either rediscovery from shared files (no conversation) or fork/import (whole conversation).
- **Isolation of capability code.** In-process extension code runs with host privileges in:
  - goose platform extensions, letta-code mods, openclaw plugins, opencode plugins, pi extensions, software-agent-sdk tools.
  - hermes plugins (in-process registration, per the audit).

  nullclaw allows no runtime plugin loading. spore adds no tools, only programs run under its exec confinement.

### 2. Evidence and memory

Reading guide. **Durable evidence** = what is stored outside the model context, where, for how long, and who can change it. **Context recovery** = how material that has left the prompt (through compaction, truncation or a restart) gets back in. We separate a summary placed *in the prompt* from evidence *stored outside* it that comes back only through a tool, a reference or an automatic injection. **Memory maintenance** = how learned notes and skills are written, consolidated, corrected and retried. Having files on disk, or a bigger summary or preview, does not by itself make memory better. What matters is whether the agent can retrieve the material, through which path, and with what retention and mutation rules.

| Runtime | Durable evidence | Context recovery | Memory maintenance |
|---|---|---|---|
| codex | Built in. One JSONL rollout per thread under `~/.codex/sessions/`, plus SQLite state/log DBs. No age-based deletion of rollouts. Revert writes a new rollout file and leaves the old one. archive/delete remove history on request. Logs are pruned after 10 days. `history.jsonl` (prompts) can be turned off [E1][E2][E3][E4][E13]. | Built in. Auto-compaction is remote (OpenAI backend) or local: a summary plus up to 20k tokens of user messages. The full rollout stays outside the prompt, but by default the model has no tool to search it, only file re-reading. [opt: memory tools; gated `history`/`notes`] [E5][E6][E7][E8]. | Optional `memories` (off by default). Phase 1: per-rollout extraction with secret redaction. Phase 2: a consolidation sub-agent edits `~/.codex/memories` under a git baseline. Leases and retry backoff are documented only. Root, non-ephemeral sessions only [E9][E10][E11][E12]. Note E-1. |
| goose | Built in. Per-user SQLite `sessions.db` holds messages and a usage ledger. No automatic retention. Rows are mutable: replace, truncate and recipe retry delete rows. Spilled large tool outputs persist in temp files that are never cleaned up [E14][E15][E16][E17]. | Built in. Compaction at 80% of the window (cap 225k) inserts a summary. Originals stay as agent-invisible DB rows. No default tool reads them. [opt: `chatrecall` SQL-LIKE search]. Truncation markers give file paths [E18][E19][E20][E21]. | No automatic consolidation found. [opt: bundled `memory` MCP server with remember, retrieve and remove over text files]. The host can CRUD skills, recipes and agents through ACP source methods. Correction and retry are manual [E22][E23]. Note E-2. |
| hermes-agent | Built in. Per-profile SQLite `state.db` with FTS5. Retention is indefinite by default (auto-prune and auto-archive off). Rewind soft-deletes rows. `replace_messages` and session delete hard-delete. A JSONL rescue copy is written only if state.db is swapped [E24][E25][E26]. Note E-3. | Built in. In-place compaction marks old rows `compacted` and keeps them. The default `session_search` tool does FTS5 discovery, scroll and read with no LLM. MEMORY.md/USER.md enter the prompt as a frozen per-session snapshot. [opt: external provider recall injected into the user turn] [E27][E28][E29][E30]. | Built in, best-effort. A background review fork (every 10 turns) patches memory and skills. An idle curator moves agent-made skills to stale and then archived, never deleting them. LLM consolidation is off by default. Failures are swallowed at debug level and not retried [E31][E32][E33][E34]. |
| letta-code | API mode: server-held messages (retention [D]/unknown), plus a client `transcript.jsonl` copy. Local mode: per-conversation `messages.jsonl`, appended, rewritten on fork or migration. No age-based retention. Tool overflow files are pruned after 24h, at interactive startup only [E35][E36][E37][E38]. | API: server-side compaction [D]. Local: an in-tree LLM sliding-window summary keeps the raw rows on disk. They are searchable with in-tree BM25 via `letta messages search` and a recall subagent. The agent has to ask. Nothing is injected automatically [E39][E40][E41][E42]. | Built in when MemFS is enabled. Memory is a git repo with post-turn push and rebase-retry. A repair subagent runs once per conflict signature. A reflection subagent (default every 25 steps) edits memory and skills in a worktree. Backoff is in-memory (60s to 30 min) [E43][E44][E46][E47]. Note E-4. |
| nullclaw | Built in. Hybrid SQLite `memory.db`. Each turn persists only the user and final assistant text, PII-redacted by default. Intermediate tool calls and results are not stored. Hygiene prunes conversation memories after 30 days. The `messages` table is not pruned [E50][E51][E52][E53][E54]. | Built in. In-RAM compaction (100 messages or 75% of tokens) writes a summary of at most 2,000 characters. On overflow, all but 4 messages are dropped. Recovery: `memory_recall` tools and automatic memory injection (≤4 KB). Past tool outputs cannot be recovered [E55][E56][E58][E59]. Note E-5. | Partial. The agent stores, overwrites and forgets keyed memories through tools. Hygiene archives and purges by age. The LLM summarizer lifecycle module is configured but never invoked (dormant). No skill-learning or self-correction loop [E53][E59][E60]. |
| openclaw | Built in. Per-agent SQLite `transcript_events`. Prunes by default: 30 days, 5,000 sessions, 10 GiB budget, then cold `.jsonl.zst` archive. Transcripts are rewritten in place (tool-result truncation, suffix replace), although the docs say append-only [E61][E62][E63][E64]. | Built in. The persisted compaction entry holds the summary plus a first-kept id. Older rows stay in SQLite. Retrieval through ungated `sessions_history`/`sessions_search` and `memory_search` (sessions included by default on single-user installs). Spill-file paths stop working after a restart [E65][E66][E67][E68]. | On by default through memory-core and skill-workshop. Pre-compaction note flush. Nightly LLM "dreaming" merges and supersedes MEMORY.md entries, with a 25% loss guard and an append-only fallback. Background skill review, daily archiving of unused skills, versioned restore. Failures are skipped [E70][E71][E72][E73][E74]. Note E-6. |
| opencode | Built in. Single SQLite `opencode.db` (0600). Durable event payload log off for the CLI server (on for workerd). Revert and delete remove message rows. Tool and shell output files are kept 7 days. The embedded SDK defaults to `:memory:` [E75][E76][E77][E78][E79][E80]. | Built in. Auto-compaction writes a summary checkpoint and keeps about 15k tokens verbatim. Recovery is the in-prompt summary plus re-reading files and the saved tool-output paths. Session search/read tools need `sqlite_fts`, a dev-only flag (off in release) [E81][E78][E82][E83]. | No default memory store. [dev-only: `home_memory` flag, home-dir sessions only] gives memory/docs/scripts dirs and a daily unattended LLM maintenance session that merges and deletes notes. No validation. A failed run waits a day [E84][E85]. |
| pi | Built in. Append-only JSONL session tree per cwd under `~/.pi/agent/sessions/`. Rewritten only for migration or branch extraction. No retention policy (manual delete). Secrets in tool output are stored verbatim [E86][E87][E88][E94]. [alt: pi-durable stores] | Built in. Compaction at window − 16k keeps about 20k tokens. The summary carries cumulative read/modified file lists so files can be re-read. No transcript-search tool. Bash full output is reachable by temp-file path [E89][E90][E91]. Note E-7. | No learned-memory subsystem. Persistent guidance is AGENTS.md/CLAUDE.md and skills, edited by people or by the agent's ordinary file tools. Only compaction summarization is retried. Nothing consolidates or corrects notes [E92][E93]. |
| software-agent-sdk | Default local SDK: in-memory only (no `persistence_dir`). With `persistence_dir`, and on the server: `base_state.json` (rewritten) plus append-only per-event JSON files under a lock. No default expiry. The `Conversation` factory defaults `delete_on_close=True` [E95][E96][E97][E98][E99]. Note E-8. | Optional. `Agent.condenser` defaults to None. The default preset adds an LLM summarizing condenser, whose `Condensation` event hides forgotten events from the view while they stay in the event log. No tool reads them. Cross-conversation tools are experimental and off [E100][E101][E102][E103][E104]. | Optional (`load_memory=False`). User and project MEMORY.md are injected up to 6,000 characters and marked "not verified". Upkeep is a prompt instruction carried out with ordinary file tools. No consolidation job, validator or retry [E105][E106][E103]. |
| spore | Built in. Per-workspace `state.sqlite` (transcript, turns, events, calls) plus `calls/` streams. The transcript is never pruned. Optional `retain: N` prunes old call records. The agent cannot write the DB (read-only root, runner-held channel). The host can rewrite records [E107][E108][E109][E110]. | Built in. A turn-start LLM summary applies above min(256k, half the window). A mid-loop guard stubs out old tool results with "re-read if needed". Pull recall (`$SPORE_RECALL` BM25) and `$SPORE_SQL` reach outside-context rows. The default definition also pushes ≤5 hits into the prompt [E112][E113][E114][E115]. | Agent-written markdown in `data/memory/`, indexed by BM25 (default) or a host vector store. Consolidation only through an optional idle "dream" cell. Correction is a prompt instruction. Recall failure is non-fatal. Nothing retries failed memory writes [E116][E117][E118]. |

#### Evidence and memory: Notes

- **E-1 (codex)**: `memories/README.md` describes leases, a `failed` state with retry backoff, and a consolidation agent "with no approvals, no network". Entry points were source-verified. Lease SQL and the agent's sandbox settings were not traced, so those details are [D]. The README also points to `codex-rs/core/src/memories/`, which does not exist; the code is in `codex-rs/memories/write/src/`. When memories are on, the agent can also write ad-hoc notes that feed consolidation, and can list, read and search them (namespace `memories`). The gated `history`/`notes` tools are hosted by an HTTP backend and need OpenAI plus Codex-backend auth plus an UnderDevelopment flag, so they are not a general retrieval path. Remote compaction content is produced server-side [D].
- **E-2 (goose)**: Pre-compaction messages are stored outside the prompt but flagged agent-invisible. No default-enabled tool queries the current session's hidden rows. `chatrecall` is cross-session keyword search, and loads only the first and last 3 messages of a session. Recipe retry erases the failed attempt's messages, so evidence of the failed attempt is not kept in the session store. Global `memory` entries are loaded into the server instructions at startup, so they are in the prompt rather than retrieved.
- **E-3 (hermes-agent)**: A config comment says pruning runs at CLI, gateway and cron startup. The audit found call sites only in the gateway and dashboard (unresolved). Retention numbers (90 days, archive after 3 days) apply only once the user turns the feature on. An optional `memory.write_approval` gate (off by default) stages background memory writes for approval [E34]. Children are barred from the `memory` tool.
- **E-4 (letta-code)**: The memory repo has constraints (`.memfs.config.json`: depth, char limits, read-only files) enforced by a git pre-commit hook [E48], so some mutation rules are mechanical rather than prompt-only. Auto-reflection is off on native Windows unless `LETTA_ENABLE_WINDOWS_AUTO_REFLECTION=1` [E45]. It is forced off in detached headless mode [E49]. `reflected_through_message_id` advances only on success, so a failed reflection is retried over the same span. Retry backoff resets on restart. API mode can delegate reflection to the server [D].
- **E-5 (nullclaw)**: The compaction summary lives only in RAM. After a restart the persisted user/assistant pairs are reloaded [E57], not the summary, and compaction runs again. Because the persisted transcript is redacted, placeholders such as `[EMAIL_1]` replace the originals on disk, which limits what later recall can return. Automatic injection puts up to 5 entries and 4,000 bytes of memory into each user message, so these are in-prompt copies rather than references.
- **E-6 (openclaw)**: Dreaming and skill review spend model tokens without a user request, and no budget cap applies (see Execution controls). Skill review is skipped for errored runs, cron, subagent and ACP sessions. A flush is marked exhausted after 3 consecutive failures. The docs call session indexing opt-in (`docs/concepts/memory-search.md:320-322` [E69]), but code enables it for single-user `dmScope main` installs. Spill files are indexed only in process memory and have no sweep.
- **E-7 (pi)**: Session files remain on disk and the agent has generic `bash`/`grep`/`read` tools, so it could in principle grep its own JSONL. No tool or prompt is designed for this; we treat it as "no designed retrieval path". Extensions can transform context through `context` hooks.
- **E-8 (software-agent-sdk)**: `delete_on_close` defaults to True in the `Conversation(...)` factory [E97], but to False when `RemoteConversation` is constructed directly. A remote conversation created through the factory sends `DELETE /conversations/{id}` on close. An embedding host that wants durable remote history must pass `delete_on_close=False`. With [opt: DockerWorkspace], the container runs `--rm` with no default volumes, so server-side history disappears with the container unless volumes are set [E98]. Corrupt event files are replaced by stand-in events rather than failing the read.

### 3. Specialist collaboration

Scope: how a runtime defines a delegated specialist (subagent, delegate, cell, precursor), what of it survives follow-ups and restarts, and how parents schedule, message, cancel and bound children. Equivalent names: codex "agent threads/roles", goose "delegates" (summon), hermes "delegate_task children", letta "subagents/Task", nullclaw "subagents/delegate", openclaw "sessions_spawn children", opencode "subagents/jobs", pi "example subagent extension", software-agent-sdk "task/AgentDefinition", spore "cells/precursors".

Deeper or wider delegation is not inherently better. Each level multiplies model cost, and where caps are counted per node, total fan-out multiplies too (Note C-11). The second table shows how authority passes from parent to child. Read it with the confinement column in group 4.

| Runtime | Specialist definition | Continuation | Coordination |
|---|---|---|---|
| codex | Built in (v1 on by default; v2 optional `multi_agent_v2`). Roles `[agents.<name>]` (+ optional file) set prompt, model, effort, tier. Roles can only *disable* some tools and skills. Approval policy, cwd and permission profile are copied from the parent turn [C1][C2][C3][C5][C6]. | Built in. Each child is a full thread with its own rollout, linked by `parent_thread_id`. v1 `send_input`/`resume_agent` reload closed or unloaded agents from the rollout, so they survive a restart. The v2 mailbox keeps queued mail while a child is unloaded [C7][C8][C9][C10]. | Built in, model-driven tools. v1: depth 1 (children cannot spawn; tools hidden), 6 concurrent threads (v2: 4 including the root). Waits have timeouts; `close_agent` closes the whole subtree. v2 ignores `max_depth`. Message board off [C11]–[C16]; Note C-1. |
| goose | Built in (`summon` extension, `delegate` tool). Takes ad-hoc instructions, a recipe or an agent `.md`. Per-call overrides: extension subset, provider/model, max_turns, working_dir. Child inherits the parent's `goose_mode`. Agent `.md` files have no tool or permission fields [C17]–[C22]. | Built in. The child is a persisted `SubAgent` session. `delegate(resume=id)` appends follow-ups even after completion, failure or cancel. Results return as tool results. After a restart, undelivered children are found by scanning the parent conversation, but only once the parent steps again [C23][C24][C31]; Note C-2. | Built in. Depth hard-limited to 1. 5 concurrent per parent turn; extras queue. Children share the parent's cancel token. Child approvals and elicitations go to the parent's client. No peer messaging; avoiding same-file conflicts is prompt guidance only [C25]–[C30]. |
| hermes-agent | Built in (`delegate_task`). Fresh agent per child: parent toolsets minus a blocklist (delegate, clarify, memory, send_message, cron), parent model unless `delegation.model` is set. Roles: leaf/orchestrator only, plus profile routes. CLI children cannot prompt; they auto-deny by default [C32]–[C37]; Note C-3. | Built in. Child transcripts persist. `continue` rebuilds a finished child from its transcript. After a restart, `resumable_subagents` rows are used (48 h TTL, max 32). Background children report back as a later turn. Auto-resume is optional (`auto_resume`, gateway only) [C36][C38][C39][C40]. | Built in. Thread pool, 10 concurrent. Depth 1 by default; `max_spawn_depth` can raise it with no ceiling. Parent interrupt fans out (background units excepted). No wall-clock timeout by default. No delegate mailbox; bot DMs and kanban are separate surfaces [C41]–[C46]. |
| letta-code | Built in. Markdown frontmatter (tools, model, skills, fork) from built-ins, `~/.letta/agents` and `.letta/agents`. Each child is a `letta -p` process launched with `--permission-mode unrestricted` plus the parent's deny list [alt: external coding agents with permissive modes] [C48][C49][C51][C63]; Note C-4. | Follow-ups reuse the child's conversation (on the server in API mode, on disk locally) via Task `agent_id` or SendAgentMessage. Live state (running tasks, abort hooks) is in memory and lost on parent restart. Whether ephemeral API children can be resumed: unknown [C52][C53][C54][C63]. | Built in. Task always runs in the background and reports through a queued notification. 32 concurrent tasks per process. Depth 2; the Task tool is removed at the limit. Cancel: SIGINT then SIGKILL to the process group, or server-side cancel. Agent messages use the server enqueue endpoint; authorization is server-side [D] [C55]–[C62]. |
| nullclaw | Built in. Named profiles set provider, model, prompt, temperature, workspace; no per-profile tool or permission scope. Spawned subagents get a fixed reduced toolset and the global autonomy policy, but their shell tool has no sandbox backend. `delegate` is one tool-less LLM call [C64]–[C67][C71]; Note C-5. | Limited. Spawned subagents are in-memory OS threads with a fresh history and a single turn. Results arrive via the bus or a next-turn notice. No follow-ups; nothing survives a restart. Named-profile *sessions* persist like any session [C67][C68][C75]. | Built in, minimal. 4 concurrent; a spawn over the cap fails (no queue). Children have no spawn or delegate tools. Running subagents cannot be interrupted. No inter-agent messaging beyond result delivery [C69][C70][C72][C73][C74]. |
| openclaw | Built in (`sessions_spawn`; [alt: ACP runtime via the acpx plugin, on by default]). The child targets a configured `agents.entries.<id>` (model, tools policy, skills, sandbox, workspace prompt files). `allowAgents` gates which targets are allowed. Depth decides orchestrator or leaf deny lists. A sandboxed parent cannot spawn an unsandboxed child [C76]–[C81]; Note C-6. | Default mode "run" is one-shot; the result is announced (120 s delivery timeout). "session"/thread mode keeps a persistent child for follow-ups. The run registry is in SQLite, but in-flight child runs are settled as errors on restart, not resumed [C82]–[C85][C94]. | Built in. Admission is checked before launch: depth 5, 5 active children per requester, with pending-slot reservation. Per-parent lane, width 8. Cancel cascades to descendants. `sessions_send` is denied to hidden subagents. Notify is in-process, not durable. Caps are per node, not tree-wide [C86]–[C92]; Note C-6. |
| opencode | Built in. Agent records (model, prompt/instructions, mode, steps, ordered permission rules) come from config, agent `.md` files or plugins; built-ins are `general` and `explore`. Permission rules double as tool scoping. A child gets its own agent's rules plus the parent session's permissions; the parent *agent's* denies are not intersected [C95]–[C98]; Note C-7. | Built in. A child is a durable session plus a `subagent` job. Follow-ups via `sessionID` work even after completion. At server boot, unreleased executions resume with a restart notice, up to 10 attempts, at-least-once [C99][C100][C101]. | Built in. Subagents always run in the background; the parent receives notices. Depth 1 by default (`experimental.subagent_depth`). Cancel per job or by deleting the session. The recursive interrupt tool and Code Mode fan-out are dev-only flags (off in release builds) [C102]–[C108]. |
| pi | Not found in core (`packages/coding-agent/src`). [alt: shipped example extension] Markdown agents with tools/model frontmatter, each run as a separate `pi` process with `--tools`/`--model`. Same OS user, full parent environment; there is no approval layer to inherit [C109][C110][C111][C119]; Note C-8. | Example extension: nothing survives. Children run `--no-session` and only the final output returns, as a tool result; a follow-up needs a new spawn. The parent session itself resumes via `-c`/`--resume` [alt: pi-durable checkpointed child tasks, restart limit 5] [C110][C115][C116]. | Example extension: at most 8 tasks, concurrency 4; single, parallel and chain modes; abort sends SIGTERM then SIGKILL. No depth guard, no messaging. Core has steer/follow-up queues and an extension event bus [alt: pi-durable typed signals] [C112][C113][C114][C117]. |
| software-agent-sdk | Registry built in; `task` tool optional (`enable_sub_agents=False` by default). `AgentDefinition` (Markdown, plugin or code) sets tools, model, prompt, skills, `permission_mode`, caps, hooks. MCP is always inherited. Scope narrows visibility only; a definition may set `never_confirm` [C120][C121][C122][C134]; Note C-9. | In-process only: resume by `task_id` reloads the conversation from the parent's `subagents/` dir, or from a temp dir that is deleted on close. The ID map is in memory, so resume does not survive a restart, though the event files do [opt: agent-server child conversations] [C124][C125][C126]. | `task` blocks the parent until the child finishes; `workflow` runs up to 64 children concurrently (default 8). A child that does not finish returns an error with partial output. No parent-to-child cancel propagation and no depth cap found [opt: server projects messaging, experimental] [C128]–[C133]. |
| spore | Built in. "Precursor" `.cmk` files set a tool subset, model alias, required limits, check and enzymes. A strict parser rejects unknown fields; the broker refuses models the definition does not name. Cells run Landlock-confined beneath the agent; the tree is one trust unit, and the tool list is not a boundary [C135]–[C139]; Note C-10. | Optional (`--keep`/`--resume`); by default cells are single-use. Kept cells (up to `living-cells`, default 3) persist on disk across turns and restarts, and rerun with their prior conversation. Detached cells lose access at turn end [C140]–[C143]. | Built in, minimal. One level of depth (env `SPORE_CELL` guard). Scheduling is OS processes or `fanout` (width 8). No messaging; results come back via an answer file. Cancel is the turn abort plus an owner-token sweep. Cost is counted tree-wide at the broker [C144]–[C149]; Note C-10. |

#### Specialist collaboration: Supporting table: parent→child authority

"Widening path": a documented or code-visible way a child can end up with *more* effective authority than its parent. This is not a judgement that the path is wrong; some embedders want it.

| Runtime | Approval / permission policy passed to child | OS-level confinement of child | Widening path found |
|---|---|---|---|
| codex | Approval policy, reviewer and permission profile copied from the parent turn [C5] | Same permission profile (sandbox) as the parent [C5] | None via roles; roles can only disable tools [C2] |
| goose | Parent `goose_mode` copied; child approval requests go to the parent's client [C18][C25] | Same as the parent (no OS boundary by default; see group 4) | None found; `working_dir` stays under the parent dir but is not an fs boundary [C22] |
| hermes-agent | CLI: non-interactive callback, auto-deny (opt auto-approve). Gateway: per-session approval queue (code comment) [C35] | Same terminal backend as the parent (not separately traced) | Global `delegation.subagent_auto_approve` [C36] |
| letta-code | `--permission-mode unrestricted`; parent deny list and allow union passed [C49] | Only memory subagents are wrapped; launched unconfined if no backend is available [C50] | Unrestricted mode when the parent is interactive; external codex child runs `approvalPolicy:"never"`, `dangerFullAccess` [C51] |
| nullclaw | Global autonomy policy copied [C67] | Subagent shell built without `sandbox_backend` [C65][C66] | OS sandbox dropped for spawned subagents (read from code, not run) |
| openclaw | Target agent's tools policy plus fixed subagent deny lists [C79] | Sandboxed requester → sandboxed child required [C81] | Target agent's config may be broader (gated by `allowAgents`) [C78]; ACP spawn from an unrestricted main session skips admission [C92] |
| opencode | Child agent's rules plus inherited session permissions [C97] | No OS sandbox found (group 4) | Parent agent denies not intersected (e.g. `plan` → `general` can edit; the plan prompt forbids it only in text) [C98] |
| pi | Nothing to inherit (no approval layer) | None by default | Not applicable (same user, full env) [C111] |
| software-agent-sdk | Parent confirmation policy when `permission_mode` is unset [C123] | Shared host; scope narrows tool visibility only [C122] | Definition `permission_mode: never_confirm` [C121]; parent secret sources passed to children [C124] |
| spore | Limits and model allowlist enforced at the broker; spend counted tree-wide [C137][C147] | Cell runs `sandbox: true` beneath the agent's Landlock [C138] | The depth guard is an env var; `env -u SPORE_CELL` bypass not tested (Note C-10) |

#### Specialist collaboration: Notes

- **C-1 (codex).** `max_depth` is documented as "Ignored by V2" [C15]. V2 bounds fan-out by the per-session concurrency cap (4 including the root) and wait timeouts, not depth. Also, v1 is at "Deprecated" stage yet default-enabled [C6], so the default is the older path.
- **C-2 (goose).** Restart pickup of undelivered children is inferred from the scan logic [C24]. It needs a new prompt or resume to step the parent; there is no restart trigger. `create_subagent_session` falls back to `GooseMode::Auto` if the parent session id is empty [C18]. On the `delegate` path a parent id is supplied, so this is a defensive branch, but Auto allows tool calls before user permission rules (group 4 correction).
- **C-3 (hermes-agent).** In CLI mode, child approvals are auto-deny by default [C35]. The delegate config comment says gateway sessions "resolve approvals via tools/approval.py's per-session queue", while the `config_defaults.py` comment says subagent threads "ALWAYS resolve approvals non-interactively" [C36]. Treat gateway child approval behaviour as unresolved. Each child gets a fresh iteration budget (`iteration_budget=None`, 250 by config) that is not shared with the parent [C32]; per the audit, older docstrings say "children inherit". Raising `max_spawn_depth` is uncapped, and the code itself warns that each level multiplies API cost [C44].
- **C-4 (letta-code).** The hard-coded `unrestricted` mode means a child does not prompt even if the parent would. Deny rules from the parent CLI and from settings still apply [C49]. Delegation to third-party coding agents (claude-code with `acceptEdits`; codex with `never`/`dangerFullAccess` [C51]) crosses into those tools' own permission models. Whether workflow SDK workers increment the depth counter: unknown.
- **C-5 (nullclaw).** `subagentTools` builds the shell without `sandbox_backend` [C65], while `allTools` sets it when sandboxing is enabled [C66]. So spawned-subagent shell commands are policy-checked but not OS-sandboxed even when the parent's are. Source reading only; Landlock is also reported unavailable in this runtime (group 4).
- **C-6 (openclaw).** Admission caps apply per requester session. With default depth 5 and 5 active children per node, nesting can multiply concurrent descendants; no global subagent cap was found outside swarm totals (inference from [C86][C87]). ACP spawns skip admission unless the caller is inside a subagent envelope or is a restricted sender [C92]. Hidden orchestrators can wait or cancel but not steer (`sessions_send` denied [C79]).
- **C-7 (opencode).** Restart recovery assumes one managed server per database. Embedders that share a DB must enforce that themselves. Whether a user interrupt of a parent (HTTP `session.interrupt`) cascades to background children is unverified; explicit cascades exist on session removal [C105] and in the flagged interrupt tool [C104]. Recovery is at-least-once: a resumed child may repeat external side effects [C101].
- **C-8 (pi).** The subagent capability ships as example code, not core. Per the audit sub-review, [alt: pi-durable] offers owned child conversations with checkpointing [C116][C117] and the p3 app has its own tool [C118]; both sit outside the core CLI runtime. Example children can load the same extension, so recursion is unbounded.
- **C-9 (software-agent-sdk).** Project-level definition directories (`.agents/agents`, `.openhands/agents`) are discovered along with user dirs, and a definition can set `never_confirm` [C121]. No trust gate on project definitions was found in the reviewed `load.py`; not exhaustively searched. Built-in "read-only" roles are read-only by prompt only [C127]. The server "projects" coordinator/worker feature is experimental and describes its scoping as "not a security boundary" [C131].
- **C-10 (spore).** The depth guard is the `SPORE_CELL` env var, which is exported to everything a cell runs [C145]. A cell that clears it (`env -u SPORE_CELL`) is not refused by that check; whether planning still fails for other reasons is unverified. A cell's per-cell hard cost is enforced by the cell's own loop; the broker enforces only the tree total [C147]. Sources describe the owner-token sweep as missing processes that clear their env and leave the tree, absent a per-turn cgroup [C148].
- **C-11 (cross-runtime).** Default spawn depth: 1 for codex v1, goose (hard), hermes, opencode and spore (hard); 2 for letta-code; 5 for openclaw. No depth cap was found for software-agent-sdk or the pi example; nullclaw children simply lack spawn tools. Budget scope differs: spore counts cost tree-wide at the broker [C146][C147]; hermes gives each child a fresh iteration budget [C32]; codex children inherit token-budget *config* [C4] (whether spend is aggregated across descendants is covered in group 4). Higher depth or concurrency multiplies cost and makes cancellation and result attribution harder. Runtimes that cannot cancel running children (nullclaw [C74]; software-agent-sdk, none found) are a coordination limitation independent of depth.

### 4. Execution controls

Scope: what an agent's own actions are actually prevented from doing (Confinement), whether agent-run code can reach secrets (Credential handling), and what stops spend (Budget enforcement). Layers are named the same way in every row: **tool visibility** (which tools the model is offered), **prompt instruction** (text that asks the model to behave), **approval** (a person, rule, hook or reviewer model decides per call), and **OS boundary** (the kernel or a container enforces it whatever the model does). Network and credential exposure are described apart from the filesystem. For budgets: **admission** means a check that refuses new work before a call is made; **reporting** means usage or cost is computed after the call and only displayed or logged. Units ($ vs provider tokens vs turns vs wall time) and scope (one run, cumulative across runs, or including descendants) are stated each time.

| Runtime | Confinement | Credential handling | Budget enforcement |
|---|---|---|---|
| codex | Built in, on by default for shell, unified-exec and apply-patch: Seatbelt (macOS); bwrap + seccomp + no_new_privs (Linux); restricted token (Windows, only when enabled). Default `read-only` mode can still read the whole filesystem. Trusted projects get `workspace-write`. Network is denied inside the sandbox. MCP stdio servers run unsandboxed. An approval can lift a sandbox denial. [X1][X2][X3][X4][X5][X6] Note X-1 | Partial filtering, built in. Shell tools inherit the full environment minus case-insensitive `*KEY*`/`*SECRET*`/`*TOKEN*` (`*PASSWORD*` is not excluded); configurable via `[shell_environment_policy]`. MCP stdio servers get an allowlist. Login credentials sit in `auth.json` by default and are likely readable under the read-`/` profile (inferred). Redaction covers memories and command display only. [X7][X8][X9][X10][X11] | Goal `token_budget` (goals on by default) is soft: once tokens reach the budget the goal becomes `BudgetLimited` and a steering message is injected. [opt: `rollout_budget`, under development, off] adds a hard weighted-token admission gate shared across the agent tree; in-flight responses are still billed. $ turn cost is polled from the backend for display. No turn cap. [X12][X13][X14][X15][X16][X17] |
| goose | No OS boundary by default; tools run as the user with full filesystem and network access. Default `GOOSE_MODE=auto` allows every call in the permission inspector before user `NeverAllow` rules are read. [opt: approve/smart_approve; PreToolUse hooks, fail-open unless `on_failure: block`; `--container` docker exec for stdio and goose-mcp extensions, but not developer shell/edit]. [X18][X19][X20][X21][X22][X23][X24][X25] Note X-2 | Secrets resolve from env, then OS keychain (`keyring` 3.6.3), then `secrets.yaml`. Shell, hooks, recipe checks and stdio extensions inherit goose's full environment (no `env_clear`), so env-supplied keys are readable. Only configured extension env is filtered, and only for loader variables. Tool output and request logs are not redacted. [X20][X22][X26][X27][X28] | Turn count only: `GOOSE_MAX_TURNS` defaults to 1000 assistant turns per user turn, checked after each turn; children have separate caps. Per-call tokens and $ are written to a usage ledger (provider price, then user config, then bundled registry) for reporting only. No $/token admission check, no cumulative or descendant cap. [X29][X30][X31][X32] |
| hermes-agent | No OS boundary by default (`terminal.backend: local`). Approval gate `smart` (an auxiliary-LLM guardian) runs after hardline command floors that cannot be bypassed; `--yolo` allows everything else. Contexts with no matching unattended rule are allowed. File tools deny writes (not reads) to credential and system paths. [opt: docker (cap-drop ALL, network on by default), modal, daytona, vercel, ssh]. [X33][X34][X35][X36][X37][X38][X39] Note X-3 | Partial, built in. Local subprocesses inherit the env minus a blocklist of provider, messaging and cloud keys plus registry key vars; other variables pass through. MCP stdio servers get an allowlist. Secret redaction is on by default for logs, terminal output and child summaries. `.env` and `auth.json` (0600) stay readable to the local shell. [X40][X41][X42][X43][X44] | Iterations are unlimited by default (`max_iterations=sys.maxsize`), reset each turn. Each subagent gets its own 250-iteration budget, not drawn from the parent's. $ is estimated after each call from a bundled price snapshot plus models.dev, for reporting only. No $/token admission check. [opt: `run_budget_seconds`; context preflight; API 429 at 10 concurrent runs]. [X45][X46][X47][X48] |
| letta-code | Default permission mode `unrestricted` allows every tool once deny/`alwaysAsk` rules and a cross-agent memory guard have run. The main shell has no OS sandbox unless `LETTA_FS_SANDBOX=1` (which only shields other agents' memory) or an app-server `workspace_sandbox` (fails closed). Memory subagents get bwrap/Seatbelt by default but launch unconfined if no backend exists. Network is never isolated. [X49][X50][X51][X52][X53][X54][X55] | Shell inherits the full process env, and the CLI injects `LETTA_API_KEY` (session token) and `LETTA_BASE_URL`. Vault secrets are substituted only when referenced as `$NAME`. Redaction is exact-match for the Letta key and vault values only, so ambient provider keys are not covered. Keychain only via `Bun.secrets`; otherwise tokens sit in plaintext `~/.letta/settings.json`. [X56][X57][X58][X59] | The only $ budget is Workflow `maxCostUsd`: per-worker usage is priced from the pi-ai catalog after each step, the workflow aborts once the total reaches the limit (one in-flight step may overshoot), and it stops when cost is unknown. `--max-turns` is opt-in and checked after each step. No token/$/time budget for the main agent or Task subagents. [X60][X61][X62] |
| nullclaw | Default `supervised` policy (an approval-layer check, not an OS boundary): a shell allowlist (git, ls, cat…) that blocks high- and medium-risk commands (rm, curl, wget) and redirects. A model call that needs approval simply fails. OS wrapper `auto`: firejail, then bwrap, then docker (`--network none`), else none; the Landlock entry is a stub. Subagent, cron and MCP stdio processes are not wrapped. [X63][X64][X65][X66][X67][X68][X69] Note X-4 | Built in. The shell tool clears the env and passes PATH/HOME/TERM/LANG/LC_*/USER/SHELL/TMPDIR plus path-validated vars; MCP stdio gets a fixed inherit list. Config secrets are ChaCha20-Poly1305-encrypted at rest, with the key in `<config_dir>/.secret_key` on the same disk. Tool output is secret-scrubbed before it reaches the LLM. [X69][X70][X71][X72] | `max_tool_iterations` is 1000 per turn (15 for subagents). `max_actions_per_hour` (20) is an admission check on tool calls, with one tracker shared across a runtime's sessions. `CostTracker` ($ daily/monthly limits, 8-model price table) is off by default and only records usage: `checkBudget` is called from tests only, so $ limits are not enforced. [X73][X74][X75][X76][X77] |
| openclaw | No OS boundary by default: `sandbox.mode` is off, and exec runs on the Gateway host with security `full` and ask `off`. File tools are not workspace-limited unless `tools.fs.workspaceOnly` is set. `before_tool_call` hooks fail closed. [opt: sandbox docker/podman/ssh; Docker defaults are network `none`, read-only root, cap-drop ALL]. A sandboxed parent cannot spawn an unsandboxed child. [X78][X79][X80][X81][X82][X83][X84] | Host exec inherits the Gateway env minus a denylist (AWS_*, GH/GITHUB/NPM tokens, DATABASE_URL, gateway credentials). Provider `*_API_KEY` names are not on that list, so they pass. Docker sandbox env defaults to `LANG` only and blocks forwarding of `*_API_KEY/TOKEN/PASSWORD/SECRET`. Log redaction is on by default; tool output sent to the model is not redacted. [opt: egress-proxy secret substitution]. [X85][X86][X87][X88][X89] | No $, cumulative-token or turn-count cap. Limits are a 48 h wall-clock timeout per run (subagents: none by default) and a repeat guard that stops after 20 identical tool calls. Goal `tokenBudget` (derived from context growth, not billed tokens) only stops goal continuation. USD is estimated from the catalog for display. [opt plugin: deep-research per-call counters]. [X90][X91][X92][X93][X94][X95] |
| opencode | No OS sandbox in release or dev builds; shell, MCP stdio and file tools run as the user. An ordered allow/ask/deny ruleset defaults to allow `*`, external directories included; `*.env` reads ask. Shell commands are parsed for paths. Remote workspaces exist only if the embedder supplies a provider. A child agent's rules are not intersected with its parent's denies. [X96][X97][X98][X99][X100] | Local shell inherits the server's full `process.env`, or a per-session replacement the host sets via `PUT /session/:id/environment`. MCP stdio servers inherit the env. Stored credentials are plaintext JSON in the 0600 SQLite DB, which the shell can read. The `*.env` ask rule covers the `read` tool, not shell `cat`. No output redaction. [X96][X101][X102][X103][X104] | Per-agent `steps` (unset by default) forces a final tool-less step; it counts per agent loop and does not include descendants. No local $/token cap: cost is computed after each call from the provider-reported figure, else the models.dev catalog. OpenCode Console spend limits are enforced provider-side and surface as errors. Goal loop capped at 50 rounds. [X105][X106][X107][X108][X109] |
| pi | None by default. Tools run with the OS user's permissions and no approval prompts; cwd only resolves relative paths. Project trust gates resource loading, not effects. Approval exists only through an extension `tool_call` hook (shipped as an example). [alt: Docker, Docker Sandboxes, OpenShell, Gondolin VM; documented/example]. Codemode scripts run in QuickJS without fs or network. [X110][X111][X112][X113][X114] | bash inherits the full `process.env`, plus `PI_*` session vars when exposed. MCP stdio servers inherit the env unless `inheritEnv: false`. `auth.json` is 0600 under a lock but readable by the same user. Config values can come from a `!command` (e.g. a host keychain CLI). No in-tree keychain; redaction applies only to bug reports. [X115][X116][X117][X118][X119] | No spend, token or turn budget in the pi CLI. Tokens and USD are computed per response from the bundled or remote catalog (or the provider's own figure) and summed for display and stats. Existing limits: 3 provider retries, codemode caps, the compaction threshold. [alt: pi-durable `maxTurns`; no cost admission]. [X120][X121][X122][X123] |
| software-agent-sdk | No enforced boundary in the local default: terminal, file editor (any absolute path) and browser run on the host. `confirmation_policy` defaults to `NeverConfirm` and the analyzer is off. [opt: AlwaysConfirm/ConfirmRisky; blocking PreToolUse hooks]. [opt: DockerWorkspace: open bridge network, no cap-drop, passwordless-sudo image]. [opt: server docker runtime: cap-drop ALL, no-new-privileges, resource limits, host bind mounts]. [X124][X125][X126][X127][X128][X129][X130] | Partial, built in. Terminal subprocesses inherit the host env minus a small denylist (session keys, `OH_SECRET_KEY`, OTel/Laminar headers), so provider keys such as `LLM_API_KEY` stay visible locally. Registered secrets are injected only into commands that reference them and masked in output, including streamed output. [opt: DockerWorkspace passes only `forward_env`]. [X131][X132][X133] | `max_iteration_per_run` defaults to 500. `max_budget_per_run` ($, default None) is checked after each step against the conversation's accumulated cost across all its LLMs. It is not a pre-call check, so a step can overshoot, and unknown costs (None) are never counted. Subagents get the parent's full cap; a child's cost reaches the parent's total only when the child's metrics are synced at completion. [X124][X134][X135][X136][X137][X138] Note X-5 |
| spore | Built in, Linux only, kernel-enforced by default. The agent runs under Landlock (reads limited to system/runtime/workspace paths, narrow write roots); `exec` gets a narrower Landlock plus seccomp; each turn has its own user/PID/mount namespaces. A confinement failure is fatal. Outbound network and visible unix sockets stay reachable (an accepted risk in SECURITY.md). No per-call approvals. [opt: `unconfined: true`; `contain off`]. [X139][X140][X141][X142][X143][X144] Note X-6 | Built in. The agent gets a cleared env (`env_clear`) plus an explicit allowlist (PATH, locale, TZ, TMPDIR, OTEL, SPORE_OWNERS, runtime sockets, validated plugin vars). Provider keys and source secrets stay in the runner behind brokers that require a per-turn tree key. Commands can make model calls through the broker socket, counted in the budget. No output redaction. [X139][X145][X146][X147][X148] | Built in and mandatory: each definition declares soft/hard pairs for rounds, $ cost and wall time. The model broker refuses new calls (HTTP 402) once settled tree spend reaches hard cost. This is admission that covers descendants; dispatched calls finish and are billed, so spend can overshoot. Per turn only; no cumulative per-user $ cap. Prices come from mohdel [D]. [X149][X150][X151][X152][X153][X154][X155][X156] |

#### Execution controls: Notes

- **Note X-1 (codex).** Codex is one of three runtimes whose default deployment puts model-issued shell commands under an OS boundary (with spore, and nullclaw when a backend is installed); its read scope is wide: `read-only` and `workspace-write` both grant read on `/` [X3], so the boundary limits writes and network, not what can be read. Escalation: on a sandbox denial the orchestrator retries without the sandbox only if the tool escalates on failure and the approval policy allows a prompt; under `never` it does not [X6]. Layers: tool visibility (feature-gated tools), approval (`on-request` default, optional guardian auto-reviewer), OS boundary (sandbox). The `rollout_budget` gate is the only tree-wide budget admission check besides spore's, and it is off and marked under development [X15]; its units are opaque weighted tokens, not dollars [X16].
- **Note X-2 (goose).** The `--container` CLI help says built-in extensions run inside the container. In code, platform extensions (developer shell/write/edit, analyze, summon) are filtered out of the container path and run on the host [X23]; only stdio extensions and goose-mcp builtins go through `docker exec` [X22]. Per the orchestrator correction, the "Auto allows before user rules" finding is scoped to `PermissionInspector` [X19]. Other inspectors still run in Auto: the security/prompt-injection inspector is off by default, the egress inspector only logs, and the adversary inspector runs only if `~/.config/goose/adversary.md` exists (per audit). The goose docs say the macOS Seatbelt sandbox was removed [X25] [D].
- **Note X-3 (hermes-agent).** The approval gate is a guardian model plus pattern floors, not an OS boundary. Guards are skipped for the modal, daytona and vercel backends, and for docker without host mounts (audit, `tools/approval.py:1282-1296`). The write deny list does not cover reads, so `cat ~/.hermes/.env` on the local backend is stopped only if the guardian intervenes (audit, inferred). Doc/comment-vs-code: `run_agent.py:242` comments "shared with subagents", and `agent/iteration_budget.py` docstrings give 500/50 defaults, but the code passes `iteration_budget=None` to children ("fresh budget per subagent") with a configured 250 [X45][X46][X47].
- **Note X-4 (nullclaw).** The allowlist policy is an approval-layer control, not an OS boundary. Without a sandbox backend (any host lacking firejail, bwrap and docker, and all macOS hosts without docker), an allowlisted `cat /abs/path` is not path-restricted, and only file *tools* enforce workspace scoping. That means `cat ~/.nullclaw/.secret_key` would pass policy (audit, inferred from policy code). The Landlock backend reports itself unavailable [X67], so `auto` never selects it [X66]. `security.resources.*` limits are parsed but have no consumer (audit). The documented $ limits are not wired to any production gate [X75].
- **Note X-5 (software-agent-sdk).** Correction to the audit's framing: despite the `_per_run` name, the field description and the check use the conversation's *accumulated* cost across all of its LLMs, from `conversation_stats` [X124][X134]. That is a cumulative-per-conversation cap, not a fresh per-`run()` allowance (persistence across a process restart was not verified). Child cost enters the parent's combined metrics when the TaskManager syncs the child's metrics [X138], so a running child's spend is not visible to the parent's check until then. Doc-vs-code: `AgentDefinition.max_budget_per_run` says "None for no budget", but TaskManager substitutes the parent's full cap [X137].
- **Note X-6 (spore).** Trust model: host and operator trusted, agent untrusted, a delegation tree treated as one trust unit. Landlock does not gate connecting to unix sockets, `/run` is a read path, and no default hiding of `/run/user` (D-Bus session bus) was found. A practical escape via `systemd-run --user` is plausible but unverified (audit §9 experiment). The budget broker's settlement is explicit: once dispatched, a call runs to its end and the turn pays for all of it; only the host's per-call ceiling cuts one [X151]. Subscription ("unmetered") models are labelled not metered [X156], so the $ hard limit presumably does not bind them (inferred). Pricing lives in the external mohdel 4.11.0 package; spore reads the `cost` field of its `done` event [X155].
- **Cross-runtime pattern (budgets).** Only spore (always) and codex `rollout_budget` (off, under development) check a budget before admitting new model calls across a delegation tree. software-agent-sdk and letta-code Workflow enforce $ caps after each step (overshoot up to one step). nullclaw has $ limits in config that nothing enforces. goose, hermes-agent, opencode, pi and openclaw compute $ for reporting only. Turn or iteration caps exist widely but are per agent loop and do not include descendants.
- **Cross-runtime pattern (credentials).** Two runtimes start agent shells from a cleared environment plus an allowlist (nullclaw, spore); spore additionally keeps provider keys out of the agent by broker design. Codex, hermes-agent, openclaw and software-agent-sdk inherit the env minus a denylist; the lists differ, and provider `*_API_KEY` passes in openclaw and software-agent-sdk but is blocked in codex (`*KEY*`) and hermes-agent (named list). goose, letta-code, opencode and pi pass the full env. Wherever there is no read boundary, on-disk credential stores are readable by agent shells regardless of env filtering.

### 5. Product integration

Scope: how a host application drives the runtime (5a), how it is configured and how strictly configuration is checked (5b), and what happens to an in-flight turn when the client disconnects, input arrives concurrently, a model call fails, or the process restarts (5c). Default deployment comes first; alternatives are marked [opt: …] / [alt: …]. "Turn" means one user input processed to completion. Codex threads, goose sessions, letta conversations, openclaw sessions, OpenHands conversations and spore workspaces are treated as the same unit.

| Runtime | Embedding interfaces | Declarative configuration | Durable execution |
|---|---|---|---|
| codex | Built in: `codex app-server` JSON-RPC (about 200 methods plus typed notifications and server-to-client approval requests) over stdio by default [opt: unix socket, WebSocket]. Non-loopback WebSocket refused without auth. Python SDK wraps app-server; TypeScript SDK wraps `codex exec --experimental-json`. Some fields are experimental. Not an MCP server. [I1][I2][I3][I4][I5][I6] | Built in: layered TOML (system, user, project `.codex/`, managed layers, `-c` overrides); generated JSON Schema checked in. Unknown keys warn by default and are errors only with `--strict-config`; the schema's `deny_unknown_fields` does not affect parsing. [I7][I8][I9][I10][I11] | Built in: a client disconnect drops subscriptions, but a live thread keeps running. Input to an active turn becomes a steer. Cross-process rollout writer lock. Request/stream retries 4/5. Daemon restart continues eligible local turns; a crash cold-resumes from the rollout (Note I-2). [I12][I13][I15][I16][I17][I18] |
| goose | Built in: ACP (JSON-RPC) via `goose acp` (stdio) or `goose serve` (HTTP+WS, default 127.0.0.1:3284, secret key required unless `--dangerously-unauthenticated`, optional TLS). About 100 `_goose/unstable/*` extension methods. TS ACP client; Rust crates; uniffi bindings cover providers only. [I19][I20][I21][I22][I23] | Built in: free-form YAML merged system → user → `GOOSE_ADDITIONAL_CONFIG_FILES`, env vars override. No schema; keys read ad hoc, unknown keys silently ignored; a few keys parse strictly. Recipes get structured validation (`goose recipe validate`). [I24][I25][I26] | Built in: one active run per session; concurrent prompt rejected with a steer hint. Each step is persisted to SQLite (WAL). Dropping the prompt future (lost connection) cancels the run. On restart only turns paused at tool confirmation resume, via `session/load` (Note I-3). [I27][I28][I29][I30][I31] |
| hermes-agent | Built in: in-process Python `AIAgent` with callbacks; ACP stdio server. [opt: `API_SERVER_ENABLED`] OpenAI-compatible HTTP server (default 127.0.0.1:8642, bearer key) with durable `/v1/runs` and SSE; dashboard WebSocket JSON-RPC; HMAC webhooks. No general MCP server. [I33][I34][I35][I36][I37] | Built in: `~/.hermes/config.yaml` deep-merged over versioned defaults (v54), secrets in `.env`. Hand-written structural checks print warnings. Unknown root keys deliberately ignored (bridged to env), so typos fail silently. Migrations only from v12 onward. [I38][I39][I40] | Varies by surface. Gateway: per-session turn lease; busy input interrupts by default [opt: queue, steer]; shutdown marks sessions `resume_pending` and re-drives them. API SSE disconnect interrupts the run; `/v1/runs` is connection-independent with idempotency keys. No step replay after a crash (Note I-4). [I41][I42][I43][I44][I45][I46] |
| letta-code | Built in: headless `-p` with stream-json in/out; local WebSocket app server (default `ws://127.0.0.1:0`, non-loopback refused without token auth) with a typed client export. [opt: `--openai-api`] OpenAI-compatible routes. Letta Agent SDK and Letta REST API are external [D]. No ACP or MCP server. [I47][I48][I49][I50][I51][I52] | Built in: JSON settings (global, project, project-local) spread over defaults. No schema validation; unknown keys pass through. A parse error falls back to defaults with a console error. Specialists, skills and mods are Markdown/JS files. [I53] | API mode: sends run as server-side `background` runs [D]; on "busy" the client re-attaches to the active stream or polls (5 min); 3 LLM retries. Local mode: runs held in memory; concurrent run rejected; interrupted tool calls settled as incomplete; no resume after a crash. [I54][I55][I56][I57][I58][I59][I60] |
| nullclaw | Built in: HTTP gateway (default 127.0.0.1:3000, pairing bearer) with async `/webhook` and A2A v0.3.0 JSON-RPC (SSE streaming); ACP stdio shim spawning one CLI process per prompt, unstreamed, `session/cancel` no-op; Zig module without C ABI. Gateway serves one connection at a time (Note I-5). [I61][I62][I63][I64][I65][I66] | Built in: single JSON file `~/.nullclaw/config.json`. Hand-walked parsing silently drops unknown keys and wrong-typed values. `Config.validate()` checks a fixed set of semantic errors before daemon start. No published schema. Some keys are not wired (e.g. idempotency TTL). [I67][I68][I69][I70] | Built in: per-session mutex. Default `queue_mode=off` drops messages for a busy session (logged) [opt: serial, latest, debounce]. Turn persisted only after completion; mid-turn crash loses the turn. A2A tasks and subagents in memory only. Provider retries and fallbacks. No webhook dedup. [I71][I72][I73][I74][I75][I76] |
| openclaw | Built in: Gateway WebSocket RPC (TypeBox schemas, protocol v4, loopback bind by default, token/password auth); in-repo TS SDK with event replay on reconnect, unpublished (`private`). [opt] OpenAI-compatible HTTP (disabled by default); ACP stdio bridge; `openclaw mcp serve`. No in-process run API. [I77][I78][I79][I80][I81][I82][I83] | Built in: single JSON5 file (`$include` supported) validated by a Zod `strictObject` root plus plugin `configSchema`. Unknown keys error ("Unrecognized key"); invalid config throws at load. No compatibility aliases for old keys [D]. [I84][I85][I86] | Built in: `chat.send` persists input with an idempotency key, acks `started`, and runs asynchronously, so it outlives the client. One turn per session; extra input steers by default (cap 20). 8 retries/90 s then failover. Restart sends a "resume without replaying" prompt; tools not replayed (Note I-6). [I87][I88][I89][I90][I91][I92] |
| opencode | Built in: `@opencode/sdk` in-process host (promise and Effect APIs); HTTP API (OpenAPI) with volatile SSE events plus an experimental durable-log SSE; Basic/HMAC-token auth; ACP agent (`opencode acp`); generated client. Several features are dev-only (Note I-7). [I93][I94][I95][I96][I97][I98] | Built in: layered JSONC (`opencode.json[c]`) from global, `.opencode`, `.claude`, `.agents`, project, env and macOS MDM; Effect Schema decode. Unknown keys silently ignored; a malformed document is dropped with a warning log. Hot reload. Some parsed keys unused (`lsp`). [I99][I100][I101] | Built in: prompts go to a durable inbox drained server-side, so disconnect does not stop a turn. One execution per session; new input steers or queues. Boot sweep resumes orphaned execution claims at least once (up to 10 attempts); tool side effects may repeat. [I102][I103][I104][I105] |
| pi | Built in: in-process TypeScript SDK (`createAgentSession`); `--mode rpc` JSONL over stdin/stdout (about 40 commands) plus `json` event mode and print mode; lower-level agent-core and provider libraries. No HTTP, WS, ACP or MCP server in the CLI. [alt: p3 app — HTTP on loopback, unix sockets]. [I106][I107][I108][I109] | Built in: JSON files in `~/.pi/agent/` and `.pi/` (settings, models, mcp, keybindings, trust). Published JSON Schemas, but settings are not validated at runtime (unknown keys allowed, errors become warnings). `models.json` is checked with compiled TypeBox. [I110][I111][I112] | Not durable mid-turn: entries appended as finalized; on resume, orphaned tool calls get synthetic "No result provided" errors, not re-run. Second prompt while streaming rejected unless steer/followUp. stdin EOF waits for pending work. No session-file lock. [alt: pi-durable] (Note I-8). [I113][I114][I115][I116][I117] |
| software-agent-sdk | Built in: Python SDK with in-process `LocalConversation` or `RemoteConversation` over HTTP+WS; agent-server with REST, event WebSocket with resend, OpenAI-compatible `/v1` gateway and webhooks; TS client. Server binds loopback unless a session API key is set. ACP and MCP: client side only. [I118][I119][I120][I121][I122][I123] | Code-first pydantic models, serializable to JSON; server JSON file merged with `OH_*` env. Types/ranges validated; unknown keys silently ignored for server `Config`, `LLM` and settings, but rejected for events and conversation requests. Settings schema export for UIs. [I124][I125][I126][I127] | Local SDK: `run()` is synchronous in the caller's thread; nothing persists without `persistence_dir`. Server: runs in background tasks that survive disconnect; second run rejected. On reload, stale RUNNING becomes ERROR, no auto re-run. File lease (45 s TTL) per conversation; 5 LLM retries. [I128][I129][I130][I131][I132][I133][I134] |
| spore | Built in: Node ESM library (same machine), `spore` CLI with `--json`, and `spore-api` HTTP/1.1 (unix socket or TCP, loopback by default, bearer tokens ≥32 chars, NDJSON event stream with `after`/`follow`). API cannot define spores. [opt] webhook ingress. No MCP, ACP or JSON-RPC. [I135][I136][I137][I138][I139] | Built in: spores are `.cmk` files parsed by one Rust parser that refuses unknown fields, tools, models and missing limits. Host JSON configs refuse unknown keys; API tokens must be `${VAR}` references. No JSON Schema file; validation is code. [I140][I141][I142] | Built in: a detached runner owns the turn and outlives the caller. `requestId` makes sends idempotent; one runner per workspace (`flock`); concurrent sends join the inbox at the next round. Next runner finalizes a crashed turn as error, message left unread; no auto-continue. 3 model retries. [I143][I144][I145][I146][I147][I148][I149] |

#### Product integration: Notes

1. **Note I-1 (cross-runtime: protocol families).** Four protocol families recur. (a) Agent Client Protocol (ACP) over JSON-RPC: goose (primary), hermes-agent, nullclaw (shim), openclaw (bridge), opencode. software-agent-sdk *consumes* ACP agents, and goose can too. (b) Product-specific JSON-RPC or RPC: codex app-server, hermes tui_gateway, openclaw Gateway WS, letta app-server, pi `--mode rpc`. (c) OpenAI-compatible HTTP facades: hermes, letta, openclaw, software-agent-sdk. These map agents onto `/v1/chat/completions` or `/v1/responses` and lose most agent-specific control. (d) Bespoke REST/NDJSON: spore, opencode, software-agent-sdk. In-process libraries that create and drive a session are available in hermes (Python), opencode, pi (TypeScript), software-agent-sdk (Python), spore (Node), goose (Rust crates, unversioned API), and codex (Rust `app-server-client`, in-tree). openclaw and nullclaw expose no supported in-process "create agent and run" call.
2. **Note I-2 (codex restart).** Daemon recovery captures only a regular, uncancelled turn whose input is already recorded, and only for a single local environment with thread-owned configuration ("Remote identities/configuration are not persisted across daemon restarts") [I17][I18]. The crash path (no snapshot) relies on cold-resume from the rollout. That the in-flight turn is not replayed is an audit inference, not a traced path. Separately, `spawn_task` aborts running tasks with `TurnAbortReason::Replaced` [I14]. That is task replacement, distinct from steering user input.
3. **Note I-3 (goose disconnect vs residency).** There are two mechanisms. `detach_connection` keeps a disconnected connection's *sessions* resident [I29]. But the *run* is cancelled when its prompt future is dropped, through `ActiveRunDropGuard` [I28]. Whether `agent-client-protocol` 2.2.0 drops that future on transport loss is external to the tree [D]. A crash mid-tool-call leaves a persisted request without a response. `UnhandledToolCallsOperation` answers such requests with errors [I32]. Re-execution behavior was not traced.
4. **Note I-4 (hermes surfaces).** The turn lease does not cover CLI-continuity processes (stated limit in [I41]). ACP prompts on a busy session are redirected or queued [I46]. After a crash, recovery is a new turn with a recovery note when the interruption is recent and the owner is still allowed. It is not a replay of the interrupted model call [I43].
5. **Note I-5 (nullclaw gateway).** The gateway accepts connections in a single loop and handles each inline [I64]. A synchronous `/webhook` (opt-in `webhook_sync_for_workers`) or a non-streaming A2A `message/send` therefore blocks other gateway requests for the length of the agent turn (code reading, not measured). A sync-webhook disconnect has no cancellation hook. A2A `tasks/cancel` and `/stop` set an interrupt flag that is checked before each tool [I76]. The idempotency store is hard-coded to 300 s, and its `recordIfNew` has no non-test caller [I70].
6. **Note I-6 (openclaw restart).** Per docs [D] [I92], cron, ACP, PTYs and background processes are not resumed, effects are not exactly-once, and a rare double reply is accepted. Subagent runs are lost. An explicit client-disconnect abort path was not found, which is consistent with asynchronous dispatch.
7. **Note I-7 (opencode build variants).** Feature flags (`OPENCODE_FLAGS` / `experimental.*`) default off in release builds. The durable-log SSE is under `/api/experimental/` [I96]. In the default CLI deployment `events.persist` is false (audit §2a), so what that log replays there is not established. Restart recovery runs at boot in the managed server and in the SDK host. The code says embedders "may call it from their own start-up" [I104].
8. **Note I-8 (pi-durable alternative).** The separate `packages/durable` harness commits state before display. It counts an interrupted model request as a failed retry attempt. It re-runs an in-flight tool only if the tool declares `replay: "safe"`; otherwise the tool settles as failed ("may have partially run"). It assumes one writer per storage and leaves locking to the host (p3 uses a per-session process lock) [I117]. This is an alternative package, not the CLI default.
9. **Note I-9 (validation strictness spectrum).** Unknown configuration keys are *rejected* by openclaw (Zod strict) and spore (code checks). They *warn* in codex (error with `--strict-config`). They are *silently ignored* in goose, hermes-agent (deliberate), letta-code, nullclaw, opencode and pi (settings; models.json is checked), and in software-agent-sdk's server, LLM and settings models. A published or generated JSON Schema exists for codex and pi. openclaw and software-agent-sdk export schemas for UIs. Schema existence and enforcement are separate properties: pi publishes schemas but does not enforce them at load.
10. **Note I-10 (concurrency on one session).** Every runtime serializes turns per session. Runtimes differ in what happens to extra input:
    - steered into the running turn: codex, goose (via explicit steer call), openclaw (default), opencode, spore (at round boundary), nullclaw `latest`/`debounce`;
    - queued: hermes `queue`, opencode, nullclaw `serial`, software-agent-sdk local FIFO lock;
    - rejected with an error: goose plain prompt, pi without `streamingBehavior`, software-agent-sdk server, letta local;
    - dropped: nullclaw default `off`;
    - interrupting the current turn: hermes gateway default.
11. **Note I-11 (restart semantics vocabulary).** These are four distinct outcomes:
    - *resume with step replay* (opencode, at least once; pi-durable for `replay: "safe"` tools);
    - *resume via a new instruction turn* (openclaw, hermes gateway, codex daemon-recovery continuation);
    - *finalize as error, no auto-continue* (software-agent-sdk server, spore, pi CLI, letta local);
    - *in-flight turn lost* (nullclaw; goose except confirmation-paused turns).

    None of the runtimes claims exactly-once tool effects.

### 6. Operations and verification

Columns: **Service dependencies** (what must run when active / when idle) · **Execution records** (who writes logs, transcripts, traces; what can alter them; how failures are recorded) · **Result checks** (what validates results and what happens when a check fails).

Result-check vocabulary used in every row (see Note O-1):
- **finished process**: the loop or turn reached a terminal state.
- **delivered answer**: text or an object reached the caller.
- **structural validity**: arguments or output conform to a schema or format.
- **task correctness**: the work actually achieves the goal.

On a failed check, cells say whether the runtime **retries** (re-prompts or re-runs), **releases** (lets the answer out anyway), or **blocks / fails** (no success result).

| Runtime | Service dependencies | Execution records | Result checks |
|---|---|---|---|
| codex | Built in: a single local process plus a model endpoint and login. State is embedded SQLite files plus JSONL in `CODEX_HOME`; MCP servers run as child processes. Idle: nothing runs. [opt: app-server daemon (remote control, auto-update); exec-server (experimental); OTLP collector] [O1][O2] | Built in. `RolloutRecorder` appends a session JSONL. Tracing goes to the `logs_2.sqlite` diagnostic DB (10-day retention). OTLP is off by default; metrics go to the vendor (Statsig) only when analytics consent is on. Records can be altered by archive/delete RPCs and by compression (replace-by-rename); none is tamper-evident. [O3][O4][O5][O6][O7] | Hooks: command/MCP-tool hooks (on by default). A Stop-hook block re-prompts the turn, with no runtime cap (Note O-2). `--output-schema` goes to the provider as a strict schema; no local validation was found. `codex review` is an explicit review agent. No built-in check of task correctness. [O8][O9][O10][O11][O12] |
| goose | Built in: one process with embedded SQLite and stdio MCP children. CLI idle: nothing runs. `goose serve` (desktop) stays resident and runs the cron scheduler. [opt: Docker `--container`, OTLP/Langfuse, opt-in PostHog] [O14][O15][O16] | Built in. Transcript and usage rows in SQLite; per-component tracing logs; raw request JSONL; optional OTel spans. Failures (compaction, max turns, retries exhausted) are stored as assistant error messages. Rewind, retry and truncate delete rows; no tamper protection. [O17][O18] | Optional recipe/delegate `json_schema` adds a jsonschema-validated `final_output` tool; the model is nudged until it calls it. Recipe `retry.checks` (shell exit 0) retry up to `max_retries`, then emit an error. A Stop hook blocks at most 8 times, then releases. [O19][O21][O23][O24][O25] |
| hermes-agent | Built in: per-profile SQLite `state.db`; no broker. The gateway daemon is optional but clients start it on demand; an auto-started gateway exits after 600 s idle. While up it ticks cron every 60 s. [opt: systemd/launchd/Windows/s6 service; Docker; remote backends] [O27][O28][O29][O30] | Built in. Rotating, redacted logs (agent/errors/gateway/gui) under `~/.hermes/logs`. Transcripts in SQLite can be rewound, replaced, deleted and pruned. Sessions carry `end_reason`. Trajectory JSONL comes only from the legacy flag. Dashboard-auth audit JSONL. No tamper-evident log. [O31][O32][O33] | Shell and plugin hooks; only `pre_tool_call` can block. Off by default: stop gates (verify-on-stop, `pre_verify`) re-prompt up to 3 times, then release the held answer. `delegate_task` `output_schema`: one retry, then passed on unvalidated. `/review` reviewer. [O34][O35][O36][O37][O39] |
| letta-code | API mode (default): needs a reachable Letta server (Cloud or self-hosted) for every turn. [alt: local backend: provider endpoints plus the `git` binary.] Idle: nothing runs unless the listener or cron is started. Telemetry goes to Letta Cloud by default. [O42][O43][O44] | Plain files under `~/.letta`: transcripts, `sessions.jsonl`, debug log (5 sessions / 10 MB, TUI). In API mode the server holds the canonical messages [D]. Background failures often appear only in the debug log. With default permissions the agent's own tools can edit these files. [O45] | Hooks: exit 2 blocks; errors and timeouts fail open. A Stop-hook block re-prompts only in the TUI, with no visible cap. Workflow `json` output that fails to parse is marked `failed`; `schema` and `response_format` are enforced by the server/SDK [D]. A memory pre-commit validator exists. [O47][O48][O50][O51][O53] |
| nullclaw | Built in: one binary with vendored SQLite; no external service by default. The daemon (if run) hosts the gateway, channel pollers, heartbeat and cron. [opt: Postgres/Redis/ClickHouse/vector stores, sandbox binaries, tunnels, OTLP collector] [O54][O55] | Logs go to stderr; observers (file/OTLP) are off by default (`backend = "none"`). Session store holds redacted turns. The documented signed `AuditLogger` has no production caller (Note O-6). Failures appear as `success=false` tool results, logs and cron `last_status`. All records are mutable. [O56][O57][O58][O59][O63] | Structural only. Tool arguments must parse to a JSON object; each tool validates its own fields; outputs are secret-scrubbed. When iterations run out, a summary is forced. No hooks, schema-checked output or verifier found. `scheduler_retries` has no runtime consumer. [O60][O61][O62] |
| openclaw | Built in: a resident Gateway daemon with embedded `node:sqlite`. When idle it still hosts cron, nightly "dreaming", channel connections and update checks. `agent --local` runs without the Gateway. [opt: Postgres, Docker sandbox, sqlite-vec] [O64][O65][O66] | Several writers: agent DB transcripts and trajectories; Gateway JSONL logs (rotation plus 24 h pruning); an audit ledger, on by default, that keeps metadata only and is best-effort (drops events when its queue is full; 30 d / 100k rows). Terminal phases record failed/aborted with codes. Not tamper-evident. [O67][O68][O69][O70][O71] | TypeBox validation of tool arguments; errors go back as tool results. `before_agent_finalize` hooks may force up to 3 revision passes and fail open; then the answer is released. Opt-in: `llm-task` (JSON schema; throws on mismatch), autoreview. No default check of correctness. [O73][O74][O75][O76][O77][O78] |
| opencode | Built in: a local `opencode` service process (loopback, random password) with embedded SQLite; the service stays resident when idle. [opt: persistent PTY daemon (falls back without it); Console, remote MCP, OTLP] [alt: SDK embedded host: no process or port, `:memory:` DB] [O80][O81][O82][O83] | The server writes SQLite session projections plus one shared log file compacted in place past 50 MiB. Typed failure events (step/tool/execution failed, retry scheduled). Optional OTLP. Revert and delete remove rows; no append-only audit log by default. [O84][O85][O86][O87] | Tool inputs are decoded against their schema (error asks the model to retry) and outputs against declared output schemas. Only `tool.execute.before` hooks can reject. Built-in `/goal` LLM judge (≤50 rounds, 3 stalls). Schema-checked Code Mode `agent()` exists only behind a flag that is off in releases. No LSP or test gate. [O88][O89][O90][O92][O93][O95] |
| pi | Built in: a single Node process; no daemon or DB. MCP servers and managed `fd`/`rg` binaries run as children. Network extras (model catalog, version check) can be disabled with `--offline`. [alt: p3 app: supervisor, per-session workers, SQLite] [O96][O97][O98][O99] | Built in. The SessionManager JSONL is the record: messages, tools, usage, compactions, custom entries. Provider failures and failed retries are kept. Extensions can append entries and replace finalized messages. A telemetry contract exists but ships no exporter; there is a crash log. [O100][O101][O102][O103][O104] | Built in: TypeBox validation of tool arguments; failures and blocked calls return `isError` to the model. Tools may declare `outputSchema`/`structuredContent`; no runtime validation found. Extension hooks can block, rewrite results or force another turn. No built-in correctness check. [O105][O106][O107][O108] |
| software-agent-sdk | Local SDK: no services; LLM provider plus optional tmux (falls back to subprocess), browser stack and MCP processes. Agent server: uvicorn with file-backed stores. Even when idle it runs lease, eviction and maintenance loops. [opt: Docker runtime] [O109][O110][O111] | Built in: per-event JSON files written by the conversation runtime, append-only under a lock but writable on the filesystem. Error and limit events and status transitions are recorded. Logs go to stderr (optional file/JSON). Laminar/OTel is optional; product telemetry is off. [O112][O113][O114][O115] | All opt-in. Tool `response_schema` (pydantic or JSON Schema) errors return to the model as an event (a retry in effect). Stop hooks can veto `finish`. Critic with iterative refinement re-prompts below a threshold. A `/goal` judge reports `complete` or `capped`. [O116][O117][O118][O119][O120][O121] |
| spore | Built in: no daemon, no DB server; zero processes when idle. An active turn spawns a detached native runner, agent and session processes plus confinement. [opt: systemd user units for schedules, API, webhooks, plugin services; external vector store] [O123][O124][O125] | Built in. The runner is the only writer of `state.sqlite` (events, transcript, calls, turns). It records failures and also turns the agent left unrecorded. Output goes to `spore.out`/`.err`; OTel only if configured. The operator can prune or rewrite; agent writes are prevented by confinement [D]. [O126][O127][O128][O129][O130] | Optional owner-written answer check (program or checker cell) on the final answer. It can send the answer back **once**; after that, or on a failed check or timeout, the answer is released. No tool hooks and no schema check on free answers. [O131][O132][O133] |

#### Operations and verification: Notes

**O-1. Four outcome levels.** No runtime makes a task-correctness check part of its default path.

How each level shows up, per runtime:

| Runtime | Finished process | Delivered answer | Structural validity | Task correctness |
|---|---|---|---|---|
| codex | Turn completes | Turn completes | Provider-side, when a schema is requested | Opt-in only (see below) |
| goose | Turn ends | ACP stop reason (`EndTurn`/`MaxTokens`/`Cancelled`) [O26] | `final_output` schema | Opt-in only (see below) |
| hermes-agent | Session `end_reason` | Gateway delivery status (not traced) | Delegation `output_schema` | Opt-in only (see below) |
| letta-code | Exit code / `max_steps` | Stream end | Server or workflow schema [D] | Opt-in only (see below) |
| nullclaw | Loop ends | Final text | Tool-argument JSON parse | None found |
| openclaw | Terminal phase / completion row [O71][O72] | Announce or delivery | TypeBox arguments, `llm-task` | Opt-in only (see below) |
| opencode | `session.execution.succeeded` | Message | Tool I/O schemas | Opt-in only (see below) |
| pi | `agent_settled` | Last assistant message | TypeBox arguments | Opt-in only (see below) |
| software-agent-sdk | Model called `finish` | `finish` | `response_schema` | Opt-in only (see below) |
| spore | `stopReason` / `concluded` | `output` plus `deliverables` | Owner check or `on-wrap` policy | Opt-in only (see below) |

Opt-in task-correctness mechanisms, all configured by the owner or host:
- goose recipe shell checks;
- hermes verify-on-stop and `pre_verify`;
- opencode `/goal` judge;
- software-agent-sdk critic and goal judge;
- spore answer check;
- user hooks in codex, goose, letta-code, openclaw and pi.

Each of these is only as strong as its checker. A pass does not prove the task is correct.

**O-2. Codex Stop-hook continuation.** A block with a reason appends the hook prompt and continues the turn with `stop_hook_active = true`, so the hook itself can choose to stop blocking [O10]. I found no iteration cap at this call site; only the turn's other limits bound it. A block without a prompt is ignored with a warning. Memory-consolidation sessions turn a block into an error instead of feeding it back.

**O-3. Retry and release behaviour after a failed check.**

| Runtime | Mechanism | After the check fails |
|---|---|---|
| goose | Recipe `retry.checks` [O23] | Optional `on_failure` command, reset, retry until `max_retries`, then an error message. Fails closed: no success result. |
| goose | Stop hook [O24][O25] | After 8 denials it yields with a warning. Releases. |
| hermes-agent | Stop gates [O34][O35] | Up to 3 nudges; the held candidate answer becomes the fallback. Releases. |
| hermes-agent | Delegation schema [O39] | One retry, then the output goes to the caller unvalidated. Releases. |
| openclaw | `before_agent_finalize` [O75][O76] | Up to 3 revision passes, then completes. Releases. A throwing hook means continue (fail-open) [O74]. |
| openclaw | `llm-task` [O77] | Throws, so the tool call fails. Blocks. |
| opencode | `/goal` judge [O90] | Pauses after 50 rounds or 3 stalls; a goal armed by an earlier process returns paused. |
| software-agent-sdk | Critic refinement [O119] | Bounded by `max_iterations`. |
| software-agent-sdk | Goal judge [O121] | Ends as `capped`, distinct from `complete`. |
| spore | Answer check [O132] | Sends the answer back once, then releases. A failed or timed-out check releases immediately. The first answer on the hard-limit round is unchecked. |
| letta-code | Workflow `json` worker [O51] | Marked `failed`; no automatic retry at this site. |
| codex, letta-code, pi | Stop/settle hooks | No cap at the call site. |

**O-4. Validating arguments is not validating results.** codex, goose, nullclaw, openclaw, opencode, pi and software-agent-sdk all validate tool arguments, and send errors back to the model as tool results so it can retry. This tells you nothing about whether the answer is right.

Tool **output** is schema-checked only where a declared schema exists:
- opencode: output encoded against the declared schema [O88];
- software-agent-sdk: `response_schema` [O117];
- goose: `final_output` [O19];
- openclaw: `llm-task` [O77].

pi documents `structuredContent` "matching the tool's outputSchema" [O107], but no runtime validation was found (`grep outputSchema` in `packages/agent/src` and `packages/coding-agent/src`).

**O-5. Where provider-side schemas are enforced.** For codex (`output_schema_strict`) [O11] and letta-code (`response_format`, workflow `schema`) [O52], structured output relies on the provider or server. A schema-conforming result is therefore [D] from this tree.

**O-6. nullclaw audit doc conflict.** `docs/en/security.md:36` and `README.md:327` describe a signed audit trail that is enabled [O59]. `AuditLogger` [O57] has no production caller; the only references are the re-export [O58] and config round-tripping. The separate `workspace audit` secret scanner does write `audit-log.jsonl` (per the audit file, `src/main.zig:3940-3942`; not re-checked).

**O-7. Who can alter records.** In every runtime the records are ordinary files or SQLite rows, so any process running as the same user can change them. None uses a hash chain or signatures. The runtimes differ in whether the *agent's own tools* can reach them by default:
- **codex, goose, hermes-agent (local backend), letta-code, nullclaw, pi:** reachable when tools run unconfined or are auto-approved.
- **spore:** documents that the confined agent cannot write `state.sqlite` [O130] [D].
- **openclaw, opencode, software-agent-sdk:** depend on the sandbox or permission settings covered in group 4.

openclaw's ledger is metadata-only by default and documented as "not a lossless compliance archive" [O79].

**O-8. Idle footprint matters for embedding.** Some runtimes leave nothing running between turns:
- codex, goose CLI, pi, spore, nullclaw without its daemon, and the software-agent-sdk local SDK;
- the opencode SDK embedded host;
- hermes, whose auto-started gateway exits after 600 s.

Others stay resident and keep working between turns:
- openclaw Gateway: cron, dreaming, channels, update checks;
- opencode service: schedulers;
- software-agent-sdk agent server: lease and eviction loops;
- `goose serve`.

Telemetry egress by default:
- letta-code sends telemetry to Letta Cloud unless disabled, even in local mode [O43][O44];
- openclaw `update.checkOnStart` sends anonymous update pings [D, per audit];
- goose PostHog is opt-in [O16];
- codex Statsig metrics are gated on analytics consent [O7].

## Graded summary (added at the requester's request)

**Status of this layer.** The original specification (rule 13) asked for no numerical scores. These levels were added afterwards, at the requester's explicit request, as a separate layer above the evidence tables. They follow three constraints:
- Each level is **criteria-referenced**: it states which written anchor in [`study/RUBRIC.md`](study/RUBRIC.md) a runtime meets for one column.
- Levels are **never aggregated**. There are no totals, averages, weights or rankings, per runtime or overall.
- A level measures **what the source shows the runtime provides and enforces**, not quality, performance or task success. None of those were measured.

**Reading a level.**
- **Higher is not always preferable.** A level-4 mechanism may cost more to run, add services or constrain the host. Read every mark together with its table cell and notes above.
- **Codex embedding interfaces:** codex is graded 2 because the anchor names "marked experimental" and `codex app-server` is labelled `[experimental]` (`codex-rs/cli/src/main.rs:177`). Its lifecycle, approval and transport features otherwise meet the level-4 conditions. This is a property of the anchor, not a finding that the interface is weaker.

**Notation.**
- `3` means the default deployment is at level 3, and no supported configuration goes higher.
- `1→4 [opt: …]` means level 1 by default and level 4 in the named supported configuration.
- `s` means the deciding facts are source-verified. `d` means at least one deciding fact is documented only or test only, in which case the level is capped at 2.
- Service dependencies is categorical, not a level:
  - `E` embedded, nothing runs while idle;
  - `O` started on demand and exits when idle;
  - `R` resident service;
  - `X` needs a separately operated server.
- References point into the evidence ledger.

**Method (Stage E).**
1. The rubric was written before any grading.
2. Six graders worked in pairs, two graders independently per pair of table groups, using only the report and the cited code. One grader in each pair went through the runtimes in reverse order to reduce order effects.
3. The graders' rubric ambiguities were settled in published errata (R1–R14). Each erratum was then applied to every runtime.
4. The coordinator settled each disagreement by re-reading the cited code where needed.

| Inter-grader agreement (before adjudication) | Exact | Within one level |
|---|---|---|
| Default level, 170 ordinal cells | 92% | 98% |
| Best-supported level, 170 ordinal cells | 90% | 98% |
| Service-dependency class (10 cells) | 9 of 10 matched in content; notation differed | n/a |

Of the 41 entries in the adjudication log:
- 24 settle level disagreements between graders.
- 10 normalize service-dependency notation.
- 7 change cells that both graders had agreed on, because an erratum later applied to them (R5, R6, R3 and R12).

Graders shared the same model as the auditors and drafters, and graded from the same report. High agreement therefore shows the rubric is applied consistently. It does not independently confirm the underlying evidence.

### Programmable capabilities

| Runtime | Capability interface | Reusable computation | Capability transfer |
|---|---|---|---|
| codex | 4 s [P1][P3][P4] | 2 s [P5][P6][P7] | 3 s [P10][P11][P9] |
| goose | 2 s [P13][P15][P25] | 3→4 s [opt: goose serve --enable-scheduler] [P17][P19][P20] | 2 s [P22][P25][P23] |
| hermes-agent | 3 s [P27][P28][P29] | 2 s [P30][P31][P32] | 2 s [P33][P34][P35] |
| letta-code | 3 s [P37][P40][P49] | 3 s [P44][P45][P46] | 2 d [P47][P49][P50] |
| nullclaw | 2 s [P51][P52][P53] | 3 s [P55][P56] | 2 s [P58][P59] |
| openclaw | 3 s [P62][P63][P64] | 3 s [P69][P68][P72] | 2 s [P73][P74][P76] |
| opencode | 4 s [P77][P78][P79] | 3 s [P82][P83][P84] | 2 s [P86][P89][P88] |
| pi | 3→4 s [config: activate built-in tool_search] [P92][P93][P94] | 2 s [P95][P97][P101] | 2 d [P98][P99] |
| software-agent-sdk | 3 s [P102][P103][P104] | 1→2 s [opt: load_user_skills / load_project_skills] [P106][P108][P115] | 2 s [P104][P111][P105] |
| spore | 2 s [P116][P119][P121] | 3 s [P122][P123][P124] | 4 s [P125][P126][P127] |

### Evidence and memory

| Runtime | Durable evidence | Context recovery | Memory maintenance |
|---|---|---|---|
| codex | 2 s [E1][E3][E4] | 2→3 s [opt: memories feature] [E6][E8][E9] | 0→3 s [opt: memories feature] [E9][E10][E12] |
| goose | 2 s [E14][E15][E16] | 2 s [E19][E20][E21] | 0→2 s [opt: bundled memory MCP server] [E22][E23] |
| hermes-agent | 3 s [E25][E26][E27] | 3 s [E27][E28][E29] | 3 s [E31][E32][E33] |
| letta-code | 2 d [E37][E35][E36] | 2→3 d [opt: experimental local backend] [E39][E41][E42] | 4 s [E43][E46][E47] |
| nullclaw | 1 s [E51][E52] | 2 s [E55][E58][E59] | 2 s [E59][E54][E60] |
| openclaw | 2 s [E62][E63][E65] | 3 s [E65][E66][E67] | 4 s [E71][E72][E74] |
| opencode | 2 s [E75][E79][E78] | 2→3 s [dev-only: sqlite_fts flag] [E81][E82][E83] | 0→1 s [dev-only: home_memory] [E84][E85] |
| pi | 2 s [E86][E88][E87] | 2 s [E89][E90][E91] | 0 s [E92][E93] |
| software-agent-sdk | 0→3 s [opt: persistence_dir on agent-server with retention set] [E95][E96][E99] | 1→2 s [exp: conversation_mentions] [E100][E102][E104] | 0→1 s [opt: load_memory=True] [E105][E106][E103] |
| spore | 4 s [E108][E109][E110] | 4 s [E113][E114][E115] | 2→3 s [opt: idle dream cell] [E116][E117][E118] |

### Specialist collaboration

| Runtime | Specialist definition | Continuation | Coordination |
|---|---|---|---|
| codex | 4 s [C1][C2][C5] | 3 s [C8][C9][C10] | 2 s [C11][C14][X14] |
| goose | 3 s [C19][C20][C21] | 3 s [C23][C24] | 3 s [C26][C28][C29] |
| hermes-agent | 2 s [C32][C33][C36] | 3 s [C38][C39] | 3 s [C43][C45][C41] |
| letta-code | 3 s [C48][C49][C51] | 2 s [C52][C53][C63] | 3 s [C56][C57][C59] |
| nullclaw | 2 s [C64][C65] | 1 s [C67][C68] | 2 s [C69][C70][C74] |
| openclaw | 3 s [C77][C78][C81] | 2 s [C82][C83][C84] | 3 s [C86][C87][C90] |
| opencode | 3 s [C95][C97][C98] | 4 s [C99][C101][C107] | 2 s [C102][C105][C106] |
| pi | 1 s [C109][C110] | 0→3 s [alt: pi-durable checkpointed child tasks] [C110][C116] | 0→1 s [alt: pi-durable] [C112][C117] |
| software-agent-sdk | 0→3 s [opt: enable_sub_agents=True] [C120][C121][C134] | 0→3 s [opt: enable_sub_agents + agent-server child conversations] [C124][C125][C133] | 0→2 s [opt: enable_sub_agents / workflow tool] [C128][C129][C134] |
| spore | 4 s [C135][C137][C138] | 3 s [C140][C142] | 2 s [C144][C149][C141] |

### Execution controls

| Runtime | Confinement | Credential handling | Budget enforcement |
|---|---|---|---|
| codex | 3 s [X1][X4][X5] | 2→3 s [opt: shell_environment_policy inherit=core/none] [X7][X8][X10] | 1→4 s [opt: rollout_budget (under development)] [X12][X14][X15] |
| goose | 0→2 s [opt: --container (stdio/goose-mcp extensions only)] [X18][X19][X23] | 1 s [X20][X26][X27] | 1→2 s [opt: lower GOOSE_MAX_TURNS] [X29][X30][X31] |
| hermes-agent | 1→3 s [opt: terminal.backend docker] [X34][X38][X39] | 2 s [X40][X41][X42] | 1→2 s [opt: run_budget_seconds] [X45][X47][X48] |
| letta-code | 2 s [X49][X52][X54] | 1 s [X56][X58][X59] | 2 s [X60][X62] |
| nullclaw | 2 s [X63][X66][X69] | 3 s [X70][X69][X71] | 2 s [X74][X75][X76] |
| openclaw | 0→3 s [opt: sandbox.mode docker] [X78][X79][X80] | 2→3 s [opt: sandbox docker (env LANG only)] [X85][X86][X87] | 1 s [X90][X92][X94] |
| opencode | 1 s [X96][X98] | 1 s [X101][X102][X103] | 1→2 s [opt: per-agent steps] [X105][X106][X108] |
| pi | 0→2 d [alt: Docker / OpenShell / Gondolin (documented)] [X110][X111][X114] | 1 s [X115][X117][X119] | 1→2 s [alt: pi-durable maxTurns] [X120][X121][X123] |
| software-agent-sdk | 0→3 s [opt: DockerWorkspace / server docker runtime] [X124][X126][X128] | 2→3 s [opt: DockerWorkspace forward_env] [X131][X132][X133] | 2 s [X124][X135][X138] |
| spore | 3 s [X139][X140][X142] | 4 s [X145][X147][X148] | 4 s [X150][X151][X149] |

### Product integration

| Runtime | Embedding interfaces | Declarative configuration | Durable execution |
|---|---|---|---|
| codex | 2 s [I1][I3][I4] | 3 s [I9][I10][I11] | 2→3 s [opt: app-server daemon recovery] [I13][I15][I17] |
| goose | 4 s [I19][I20][I28] | 1 s [I24][I25] | 2 s [I27][I28][I30] |
| hermes-agent | 4 s [I33][I34] | 2 s [I38][I39] | 3 s [I41][I43][I44] |
| letta-code | 4 s [I47][I48][I50] | 1 s [I53] | 2 d [I54][I55][I56] |
| nullclaw | 2 s [I63][I65][I74] | 1 s [I67][I68][I69] | 1→2 s [opt: queue_mode=serial/latest/debounce] [I71][I73] |
| openclaw | 4 s [I78][I82][I84] | 4 s [I84][I85][I78] | 4 s [I87][I88][I91] |
| opencode | 4 s [I93][I94][I98] | 2 s [I99] | 4 s [I102][I104][I105] |
| pi | 4 s [I106][I107][I108] | 1 s [I110][I111][I112] | 2→3 s [alt: pi-durable] [I113][I114][I117] |
| software-agent-sdk | 4 s [I118][I120][I133] | 2 s [I124][I125][I127] | 0→3 s [alt: agent-server] [I128][I129][I130] |
| spore | 4 s [I135][I136][I137] | 3 s [I140][I141][I142] | 3 s [I144][I145][I147] |

### Operations and verification

| Runtime | Service dependencies | Execution records | Result checks |
|---|---|---|---|
| codex | E (+R opt: app-server daemon) [O1][O2] | 2 s [O3][O6][I14] | 2 s [O9][O10][O11] |
| goose | E (+R opt: goose serve) [O14][O15] | 2 s [O17][O18] | 3 s [O21][O23][O25] |
| hermes-agent | E+O (+R opt: installed gateway service) [O27][O28][O30] | 2 s [O31][O32] | 2 s [O34][O35][O39] |
| letta-code | X (+E alt: local backend) [O42][O44] | 1 d [O45] | 2 s [O47][O48][O50] |
| nullclaw | E (+R opt: daemon) [O54] | 2 s [O56][O60][I73] | 1 s [O60][O61] |
| openclaw | R (+X opt: PostgreSQL) [O64][O65][O66] | 3 s [O67][O68][O71] | 2 s [O74][O75][O76] |
| opencode | R (+E alt: in-process SDK) [O80][O81][O83] | 3 s [O86][O85][O87] | 3 s [O90][O91][O88] |
| pi | E [O96][O99] | 2 s [O100][O102][O104] | 2 s [O105][O108] |
| software-agent-sdk | E (+R opt: agent server) [O109][O111] | 1→3 s [opt: persistence_dir] [O112][O113][O115] | 3 s [O119][O120][O121] |
| spore | O (+R opt: API/schedule units) [O123][O125] | 3 s [O126][O127][O128] | 2 s [O131][O132] |

### Rationale per cell

| Runtime | Column | Final | Rationale |
|---|---|---|---|
| codex | Capability interface | 4 s | Two or more mechanisms with policy filtering; host-executed dynamicTools (experimental API counts per R8); tool_search deferral |
| codex | Reusable computation | 2 s | Skills with scripts and rules rediscovered; no unit re-run with inputs; code-mode store/load in memory only |
| codex | Capability transfer | 3 s | Skill MCP dependencies checked with install offer; thread/fork and fork_context give fork-vs-fresh choice; no closure-packaging operation |
| codex | Durable evidence | 2 s | Full JSONL rollouts kept, revert writes new file; no explicit rollout retention policy (logs only) (level 3 unmet) |
| codex | Context recovery | 2→3 s | Rollout stored, default reachable only by file re-read; memories tools list/read/search when enabled |
| codex | Memory maintenance | 0→3 s | memories off by default; when on, phase-2 consolidation agent runs; retry/leases only [D] (level 4 unmet) |
| codex | Specialist definition | 4 s | Roles set prompt/model and can only disable tools; approval, permission profile copied from parent turn (inherit-only); no widening path |
| codex | Continuation | 3 s | Child rollout reloaded by resume_agent after restart; L4 unmet: v2 mailbox off by default; unresolved: mailbox durability across crash |
| codex | Coordination | 2 s | Depth 1, 6 concurrent, close_agent cascades below a closed child; no evidence that interrupting the parent stops running children (R5, unresolved) |
| codex | Confinement | 3 s | Default-on bwrap/seccomp/Seatbelt for shell and apply-patch, network denied; L4 unmet: MCP stdio servers unsandboxed |
| codex | Credential handling | 2→3 s | Default denylist *KEY*/*SECRET*/*TOKEN*; a named config key gives an allowlisted env (R1); auth.json likely readable |
| codex | Budget enforcement | 1→4 s | Default token_budget only steers, cost display only; rollout_budget is pre-call tree-wide admission, in-flight calls billed |
| codex | Embedding interfaces | 2 s | Full lifecycle, approvals and several transports exist, but app-server is labelled [experimental] (codex-rs/cli/src/main.rs:177), which the L2 anchor names |
| codex | Declarative configuration | 3 s | Unknown keys only warn by default, but a documented `--strict-config` meets level 3. Level 4 not met because strictness is not the default |
| codex | Durable execution | 2→3 s | Steer and writer lock serialize input. A crash cold-resumes without closing out the turn; only the opt daemon resumes eligible turns, with no idempotency rule |
| codex | Service dependencies | E (+R opt: app-server daemon) | Single local process with embedded SQLite; MCP children; nothing idle. The daemon is optional |
| codex | Execution records | 2 s | Rollout JSONL persists TurnAborted, but rollout policy marks Error events transient, so failures are not structured records. Level 3 unmet; mutable |
| codex | Result checks | 2 s | Owner Stop hooks re-prompt with no stated cap. The schema is enforced provider-side only, so level 3's stated-cap/block condition is unmet |
| goose | Capability interface | 2 s | Extensions are MCP servers (plugins bundle MCP); platform extensions compiled in; one mechanism, so L3 unmet |
| goose | Reusable computation | 3→4 s | Recipes re-run as unit with typed parameters, each run a session; cron scheduling only with --enable-scheduler |
| goose | Capability transfer | 2 s | Git-cloned plugins and shared skill dirs; binaries not bundled and no dependency check found (level 3 unmet) |
| goose | Durable evidence | 2 s | Full messages in sessions.db; no retention policy; replace/retry delete rows (level 3 unmet) |
| goose | Context recovery | 2 s | Compacted rows stored agent-invisible; chatrecall off, LIKE search, first/last 3 messages. unresolved: compacted-row visibility |
| goose | Memory maintenance | 0→2 s | No default memory facility shown; opt memory server gives remember/retrieve/remove; no consolidation (level 3 unmet) |
| goose | Specialist definition | 3 s | Recipes set instructions, model, extension set; L4 unmet: recipe extensions not intersected with parent's, only goose_mode copied |
| goose | Continuation | 3 s | Persisted SubAgent session resumable via delegate(resume) incl. after restart; L4 unmet: no durable queue for busy child |
| goose | Coordination | 3 s | Depth 1 hard, 5 concurrent, shared cancel token; L4 unmet: no peer messaging, no tree-wide budget (separate max_turns) |
| goose | Confinement | 0→2 s | Default Auto allows all calls, no OS boundary; --container confines only a subset, developer shell/edit stay on host |
| goose | Credential handling | 1 s | Keychain option exists, but shell/hooks/stdio inherit full env; L2 unmet: no default env denylist |
| goose | Budget enforcement | 1→2 s | Default 1000-turn ceiling is coarse (L1); a practical turn cap via the named setting is a level-2 work limit (R3) |
| goose | Embedding interfaces | 4 s | ACP over stdio and HTTP+WS, with typed session updates, new/prompt/cancel/load, and `request_permission` approvals to the client |
| goose | Declarative configuration | 1 s | Free-form YAML, keys read ad hoc, unknown keys silently ignored; only a few keys parse strictly. No general type validation |
| goose | Durable execution | 2 s | Second run rejected, steps persisted. An interrupted turn is lost except confirmation-paused ones, so level 3 detect/close-out is unmet |
| goose | Service dependencies | E (+R opt: goose serve) | CLI is one process with embedded SQLite and stdio MCP children; `goose serve` stays resident |
| goose | Execution records | 2 s | Transcript with error messages and optional OTel; whether aborts are structured events is unresolved, so the lower level is kept |
| goose | Result checks | 3 s | Recipe `retry.checks` retry up to `max_retries`, then emit an error (fails closed). No default verifier, so not level 4 |
| hermes-agent | Capability interface | 3 s | Plugins plus MCP, toolset filtering, tool_search deferral; host-executed tools not shown. unresolved: host-executed tool interface |
| hermes-agent | Reusable computation | 2 s | Skills with scripts persist; no unit re-run with inputs; execute_code kernel per conversation; cron stores prompts only |
| hermes-agent | Capability transfer | 2 s | Skills-hub install with quarantine; children always fresh, no fork-vs-fresh choice shown (level 3 unmet). unresolved: session fork |
| hermes-agent | Durable evidence | 3 s | Configurable retention (auto_prune off); rewind soft-deletes, compaction keeps rows; agent-unalterable records absent (level 4 unmet) |
| hermes-agent | Context recovery | 3 s | Default session_search FTS5 search/read over kept compacted rows; no in-tree relevance injection (providers external) |
| hermes-agent | Memory maintenance | 3 s | Default background review and idle curator archiving; failures swallowed at debug, not retried (level 4 unmet) |
| hermes-agent | Specialist definition | 2 s | Model via delegation.model, roles leaf/orchestrator; L3 unmet: no declarative per-specialist tool scope; unresolved: profile-route toolsets |
| hermes-agent | Continuation | 3 s | Child transcripts persist; resumable_subagents rows survive restart (48 h TTL); L4 unmet: no durable child mailbox |
| hermes-agent | Coordination | 3 s | Depth 1, 10 concurrent, parent interrupt fans out (background units excepted); L4 unmet: no delegate messaging, no tree budget |
| hermes-agent | Confinement | 1→3 s | Default approval layer only; docker backend confines shell and file tools (they use the terminal env); network on, so not L4 |
| hermes-agent | Credential handling | 2 s | Local subprocesses get env minus provider/cloud blocklist; L3 unmet: no cleared env; .env/auth.json readable |
| hermes-agent | Budget enforcement | 1→2 s | Iterations unlimited by default, $ reporting only; opt-in wall-clock run budget is a level-2 work limit (R3) |
| hermes-agent | Embedding interfaces | 4 s | In-process `AIAgent` with callbacks plus an ACP stdio server (new/load/resume/prompt/cancel) with an approval callback; two default bindings |
| hermes-agent | Declarative configuration | 2 s | Structural checks warn, and unknown root keys are deliberately ignored. Not rejected, so level 3 unmet |
| hermes-agent | Durable execution | 3 s | Turn lease serializes (interrupt default), and a recovery turn re-drives `resume_pending`. Disconnect survival is opt; unresolved: whether `/v1/runs` resumes after restart |
| hermes-agent | Service dependencies | E+O (+R opt: installed gateway service) | SQLite store; clients start the gateway on demand, and an auto-started gateway exits after 600 s idle |
| hermes-agent | Execution records | 2 s | SQLite transcripts with tool calls and `end_reason`; rewritable. unresolved: optional OTel or similar telemetry is not in the report, so level 3 unmet |
| hermes-agent | Result checks | 2 s | Stop gates re-prompt up to 3 times, then release the held answer; the schema is passed on unvalidated. unresolved: outcome recorded |
| letta-code | Capability interface | 3 s | Mods and host-injected external tools; per-subagent tool lists; MCP not native; no deferral/search (level 4 unmet) |
| letta-code | Reusable computation | 3 s | Workflow script, args and journal saved, re-run by scriptPath; crons hold prompts, no scheduled workflow or typed params |
| letta-code | Capability transfer | 2 d | Skill install and MemFS restore are [D]; fork type carries conversation; no dependency checking (level 3 unmet) |
| letta-code | Durable evidence | 2 d | Cloud messages server-side [D] plus client transcript copy; no retention policy; local file rewritten on fork |
| letta-code | Context recovery | 2→3 d | Cloud compaction/search [D] caps D; local mode keeps rows with default BM25 search and recall subagent |
| letta-code | Memory maintenance | 4 s | MemFS auto-enabled on Cloud (index.ts:1808); reflection every 25 steps; rebase-retry/backoff; git versioning (not Windows/detached headless) |
| letta-code | Specialist definition | 3 s | Markdown frontmatter sets tools, model, prompt; L4 unmet: child forced --permission-mode unrestricted, widening when parent interactive |
| letta-code | Continuation | 2 s | Follow-ups via agent_id reuse child conversation; live state in memory; unresolved: resume of ephemeral API children after restart |
| letta-code | Coordination | 3 s | Depth 2, 32 concurrent tasks, process-group cancel; L4 unmet: no tree-wide budget for Task children (messaging server-side [D]) |
| letta-code | Confinement | 2 s | OS sandbox default-on only for memory subagents; main shell unconfined under unrestricted mode; network never isolated |
| letta-code | Credential handling | 1 s | Full env inherited plus injected LETTA_API_KEY; only exact-match redaction and Bun keychain; L2 unmet: no denylist |
| letta-code | Budget enforcement | 2 s | Workflow maxCostUsd is a per-call parameter of a default tool (R1); post-step, per run; main agent reporting only |
| letta-code | Embedding interfaces | 4 s | Headless stream-json plus a WebSocket app server with typed protocol, abort, `can_use_tool` control requests and an external-tool-call handler |
| letta-code | Declarative configuration | 1 s | JSON spread over defaults; no schema; unknown keys pass through |
| letta-code | Durable execution | 2 d | Cloud background runs and busy handling are server-side [D], so the evidence cap is 2. Local mode loses runs on a crash |
| letta-code | Service dependencies | X (+E alt: local backend) | Default API mode needs a reachable Letta server every turn; the local backend uses provider endpoints only |
| letta-code | Execution records | 1 d | Local transcript/debug files; background failures often only in the debug log; tool-error recording unresolved; server records [D] |
| letta-code | Result checks | 2 s | Hooks: exit 2 blocks, but errors and timeouts fail open; Stop-hook re-prompts have no stated cap |
| nullclaw | Capability interface | 2 s | Compiled-in tools plus one mechanism, MCP client; no runtime plugins (level 3 unmet) |
| nullclaw | Reusable computation | 3 s | cron.json shell jobs are stored executables re-run as scheduled actions; no typed parameters (level 4 unmet) |
| nullclaw | Capability transfer | 2 s | Skill install from path/git/index; requires_bins/env checked; no conversation fork option (level 3 unmet) |
| nullclaw | Durable evidence | 1 s | Only user and final assistant text persisted; tool calls/results not stored (level 2 unmet) |
| nullclaw | Context recovery | 2 s | Default memory_recall and injection over stored chat memories, but tool outputs never stored: capped at 2 |
| nullclaw | Memory maintenance | 2 s | Dedicated store/recall/forget tools; hygiene archives by age only, not consolidation (R6); LLM summarizer dormant |
| nullclaw | Specialist definition | 2 s | Named profiles set provider, model, prompt; L3 unmet: no per-profile tool or permission scope |
| nullclaw | Continuation | 1 s | Spawned subagent is single-turn in-memory thread; no follow-ups, nothing survives restart |
| nullclaw | Coordination | 2 s | 4-concurrent cap enforced, children lack spawn tools; L3 unmet: running subagents cannot be interrupted |
| nullclaw | Confinement | 2 s | Sandbox enabled, auto backend wraps shell only if installed; file tools, subagents, cron, MCP stdio unwrapped; L3 unmet |
| nullclaw | Credential handling | 3 s | Shell env cleared plus allowlist, MCP fixed list; L4 unmet: secret key file on same disk, no broker |
| nullclaw | Budget enforcement | 2 s | 20 actions/hour admission on tool calls enforced; L3 unmet: $ limits never checked (checkBudget tests-only) |
| nullclaw | Embedding interfaces | 2 s | A2A JSON-RPC with SSE covers part of the lifecycle; tasks are in memory only (no resume); ACP cancel is a no-op |
| nullclaw | Declarative configuration | 1 s | Hand-walked parsing silently drops unknown keys and wrong-typed values (level-1 anchor); semantic validate() does not lift it |
| nullclaw | Durable execution | 1→2 s | Default `queue_mode=off` drops busy-session input; the turn is persisted only after completion, so a crash loses it |
| nullclaw | Service dependencies | E (+R opt: daemon) | One binary, vendored SQLite, no external service by default; the daemon is only if run |
| nullclaw | Execution records | 2 s | Session store with history; `success=false` tool results; an OTLP observer is optional, but aborted turns are not recorded (lost); mutable |
| nullclaw | Result checks | 1 s | Structural only (JSON arguments); no hooks, schema-checked output or verifier |
| openclaw | Capability interface | 3 s | Plugin registerTool plus MCP; per-agent layered allow/deny; host-executed tool interface not shown (level 4 unmet) |
| openclaw | Reusable computation | 3 s | Cron script payloads re-run as scheduled units; typed params absent by default. unresolved: Lobster run records (engine out of tree) |
| openclaw | Capability transfer | 2 s | ClawHub install; missing binary disables skill; no fork-vs-fresh transfer choice (level 3 unmet) |
| openclaw | Durable evidence | 2 s | Default pruning policy exists, but in-place UPDATE and suffix replace rewrite records (level 3 unmet) |
| openclaw | Context recovery | 3 s | Ungated sessions_history/sessions_search over kept rows; spill paths break on restart, no auto injection (level 4 unmet) |
| openclaw | Memory maintenance | 4 s | Default nightly dreaming merges/supersedes with 25% loss guard; flush exhausted after 3 failures; versioned skill restore |
| openclaw | Specialist definition | 3 s | agents.entries set model, tools policy, sandbox, prompt files; L4 unmet: tool policy not intersected, ACP path skips admission |
| openclaw | Continuation | 2 s | Session mode is a per-call choice (R1) keeping the child for follow-ups; in-flight children settled as errors; follow-up after restart unresolved |
| openclaw | Coordination | 3 s | Depth 5, 5 children per requester, cascade cancel; L4 unmet: sessions_send denied to subagents, no tree-wide budget |
| openclaw | Confinement | 0→3 s | Default off. Docker sandbox confines exec and file tools (sandboxed read/write/edit, src/agents/core-coding-tools.ts:19-21), network none; auxiliary-process confinement unresolved |
| openclaw | Credential handling | 2→3 s | Host exec env minus denylist, *_API_KEY passes; Docker sandbox env defaults to LANG only with secret-name blocking |
| openclaw | Budget enforcement | 1 s | Only 48 h timeout, repeat guard and USD display; deep-research plugin counters not a run budget |
| openclaw | Embedding interfaces | 4 s | Typed Gateway WS RPC with approval methods plus an ACP stdio bridge shipped in-tree as a second transport (R10) |
| openclaw | Declarative configuration | 4 s | Zod strictObject rejects unknown keys by default, with cross-checks; a `config.schema` RPC serves a machine-readable schema |
| openclaw | Durable execution | 4 s | Asynchronous dispatch outlives the client; idempotency keys on input; steer serializes; restart resumes with an explicit no-replay rule |
| openclaw | Service dependencies | R (+X opt: PostgreSQL) | Resident Gateway daemon by default, hosting cron, dreaming and channels while idle |
| openclaw | Execution records | 3 s | Terminal failed/aborted phases with codes; optional OTel via in-tree extensions/diagnostics-otel (R12); not tamper-evident |
| openclaw | Result checks | 2 s | `before_agent_finalize` forces up to 3 revisions, fails open, then releases |
| opencode | Capability interface | 4 s | Plugins (npm/local/SDK) plus MCP; denied/hidden filtering; SDK plugins host-executed in-process; Code Mode defers catalog by default |
| opencode | Reusable computation | 3 s | Default-on automations re-run code/shell on triggers with runCount/lastOutput; args untyped JSON (level 4 unmet) |
| opencode | Capability transfer | 2 s | Skills from dirs/paths/URLs; session fork exists; plugin/MCP executables not dependency-checked (level 3 unmet) |
| opencode | Durable evidence | 2 s | Messages with tool parts in SQLite; revert deletes rows; no message retention policy (level 3 unmet) |
| opencode | Context recovery | 2→3 s | Release: summary plus re-reading saved tool-output paths; session search/read only under sqlite_fts |
| opencode | Memory maintenance | 0→1 s | Release: none. Dev home_memory uses plain dirs edited with file tools (L2 unmet), so its daily merge job cannot lift it past 1 (rule 3) |
| opencode | Specialist definition | 3 s | Config/.md agents set model, prompt, permission rules; L4 unmet: parent agent denies not intersected (plan→general edits) |
| opencode | Continuation | 4 s | Durable child session resumed at boot; follow-ups to running child go through SQLite session_inbox (read in code) |
| opencode | Coordination | 2 s | Depth 1 enforced, per-job cancel; L3 unmet: no subagent concurrency cap found (Code Mode caps dev-only, codemode only) |
| opencode | Confinement | 1 s | Allow/ask/deny ruleset (allow *, *.env ask); no OS sandbox in release or dev builds |
| opencode | Credential handling | 1 s | Full env inherited, plaintext credential DB; only *.env read-tool ask and host per-session env replacement |
| opencode | Budget enforcement | 1→2 s | steps unset by default, cost reporting only; setting the named per-agent steps key gives a level-2 work limit (R3) |
| opencode | Embedding interfaces | 4 s | In-process SDK plus HTTP API with typed events, prompt/interrupt/fork/inbox, permission replies and an ACP agent, all in release |
| opencode | Declarative configuration | 2 s | Effect Schema type decode, but `onExcessProperty: "ignore"`; a malformed document is dropped with a warning |
| opencode | Durable execution | 4 s | Durable inbox outlives disconnect; one execution per session; boot sweep resumes claims, documented as at-least-once |
| opencode | Service dependencies | R (+E alt: in-process SDK) | Clients ensure a local `opencode serve --service` process that stays resident when idle |
| opencode | Execution records | 3 s | Typed step/tool/execution failure events, optional OTLP. Revert and delete remove rows, so not protected |
| opencode | Result checks | 3 s | Built-in `/goal` judge re-prompts with stated caps (50 rounds, 3 stalls) and pauses; the caps are constants, not configurable per check |
| pi | Capability interface | 3→4 s | Extensions, built-in MCP client, host-registered SDK tools (R8), per-session set; tool_search registered but inactive by default |
| pi | Reusable computation | 2 s | Skills with scripts persist; codemode scripts not saved; pi-durable journal replay is not unit re-run (level 3 unmet) |
| pi | Capability transfer | 2 d | Pi package install (npm/git/local) documented [D]; fork/clone exist; no dependency checking (level 3 unmet) |
| pi | Durable evidence | 2 s | Append-only JSONL trees with tool calls; no retention policy, manual delete only (level 3 unmet) |
| pi | Context recovery | 2 s | Originals in JSONL; recovery via file lists and temp-file paths only; no transcript search tool (level 3 unmet) |
| pi | Memory maintenance | 0 s | No learned-memory facility and no maintenance instruction; AGENTS.md and skills are guidance files |
| pi | Specialist definition | 1 s | Subagents exist only as shipped example extension; example code does not count toward B |
| pi | Continuation | 0→3 s | No subagents in core CLI (example only); pi-durable checkpointed children with restart limit 5 |
| pi | Coordination | 0→1 s | No subagents in core CLI; pi-durable children and signals exist; unresolved: pi-durable depth/concurrency caps, cancellation |
| pi | Confinement | 0→2 d | No approvals or OS boundary in the CLI; documented alternative deployments count at B but are capped at 2 (rule 1) |
| pi | Credential handling | 1 s | Full env to bash; only inheritEnv:false for MCP and !command keychain lookups; L2 unmet: no denylist |
| pi | Budget enforcement | 1→2 s | CLI reports usage only with a 3-retry cap; the pi-durable stack enforces a maxTurns work limit when set (R3); no cost admission |
| pi | Embedding interfaces | 4 s | In-process `createAgentSession` (with customTools) plus RPC JSONL with prompt/steer/follow_up/abort/fork; typed events |
| pi | Declarative configuration | 1 s | Settings files explicitly not validated at runtime despite published schemas; only `models.json` is type-checked |
| pi | Durable execution | 2→3 s | CLI rejects concurrent prompts; orphaned calls get only synthetic transform-time errors, not recorded. pi-durable resumes or settles failed; unresolved: disconnect |
| pi | Service dependencies | E | Single Node process, no daemon or DB; MCP and fd/rg run as children |
| pi | Execution records | 2 s | JSONL includes tools, failures and retries, but the telemetry contract ships no exporter, so level-3 optional telemetry is unmet |
| pi | Result checks | 2 s | Extension hooks can block or force another turn, with no stated cap; arguments are validated structurally |
| software-agent-sdk | Capability interface | 3 s | Tool specs, MCP, plugins, client tools; regex filtering; no deferral or tool search found (level 4 unmet) |
| software-agent-sdk | Reusable computation | 1→2 s | Skill loaders default False (agent_context.py:87-100), so nothing executable is rediscovered by default; enabled skills with scripts give L2 |
| software-agent-sdk | Capability transfer | 2 s | Git-fetched plugins and serializable Agent; fork exists; tool modules not dependency-checked (level 3 unmet) |
| software-agent-sdk | Durable evidence | 0→3 s | Default InMemoryFileStore; with persistence, append-only events, configurable server retention, condensation keeps events |
| software-agent-sdk | Context recovery | 1→2 s | Condensed events kept but unreadable by the agent (L1); experimental opt-in retrieval tool reaches L2 |
| software-agent-sdk | Memory maintenance | 0→1 s | load_memory off; when on, MEMORY.md kept via ordinary file tools per prompt; no dedicated tools (level 2 unmet) |
| software-agent-sdk | Specialist definition | 0→3 s | task tool off in default preset; AgentDefinition sets tools/model/prompt; L4 unmet: never_confirm widens |
| software-agent-sdk | Continuation | 0→3 s | Off by default; local resume in-process only (ID map in memory); agent-server child conversations survive restart |
| software-agent-sdk | Coordination | 0→2 s | Off by default; workflow concurrency cap 8 (max 64); L3 unmet: no depth cap, no cancel propagation |
| software-agent-sdk | Confinement | 0→3 s | Local default host execution, NeverConfirm; container workspaces run all tools inside the container; open bridge network, so not L4 |
| software-agent-sdk | Credential handling | 2→3 s | Host env minus small denylist, LLM_API_KEY visible; DockerWorkspace passes only forward_env allowlist |
| software-agent-sdk | Budget enforcement | 2 s | 500 iterations and post-step $ cap; child cost merged only at completion does not meet 'covering descendants' (R4) |
| software-agent-sdk | Embedding interfaces | 4 s | Python SDK, in-process Local plus Remote over HTTP+WS; typed events, run/pause/send, confirmation policy, client tools |
| software-agent-sdk | Declarative configuration | 2 s | Pydantic types and ranges validated; unknown keys silently ignored for Config, LLM and settings |
| software-agent-sdk | Durable execution | 0→3 s | Local SDK persists nothing without `persistence_dir`. The server survives disconnect and marks stale RUNNING as ERROR, with no auto re-run |
| software-agent-sdk | Service dependencies | E (+R opt: agent server) | Local SDK runs no services; the agent server stays resident with lease and eviction loops |
| software-agent-sdk | Execution records | 1→3 s | Local default keeps events in memory only, capped at 1 (R12); with persistence, structured error/limit events plus optional OTel |
| software-agent-sdk | Result checks | 3 s | Opt-in critic and goal judge re-prompt up to `max_iterations` and record `capped` vs `complete`. No default check, so not level 4 |
| spore | Capability interface | 2 s | Fixed tools; plugins add exec-run programs, one mechanism; MCP arrives through that plugin system (R8); grant filtering |
| spore | Reusable computation | 3 s | Agent-written programs granted as enzymes, re-run by path; schedules opt. unresolved: typed parameters and per-run result record |
| spore | Capability transfer | 4 s | define --from clones definition, precursors, enzyme closure and deps; refuses missing deps; excludes transcript/memory; fork separate |
| spore | Durable evidence | 4 s | Transcript never pruned, retain configurable; compaction appends; replace_* host-side for forks; agent cannot write DB (enforced) |
| spore | Context recovery | 4 s | Default pull recall and SQL over outside-context rows; default definition pushes ≤5 relevant hits automatically |
| spore | Memory maintenance | 2→3 s | BM25 memory store with recall (L2); dream consolidation is opt-in, so it counts at B only (R6) |
| spore | Specialist definition | 4 s | Strict precursor files set tools, model, limits; cells nested under agent Landlock (inherit-only), broker model allowlist |
| spore | Continuation | 3 s | --keep is a per-call flag (R1); kept cells persist and resume after restart; no durable queue to cells |
| spore | Coordination | 2 s | Depth 1 guard, turn-abort cancel, tree-wide cost; L3 unmet: cap only on fanout/kept cells; unresolved: general running-cell cap |
| spore | Confinement | 3 s | Default Landlock+seccomp+namespaces, fatal on failure; L4 unmet: outbound network and unix sockets reachable |
| spore | Credential handling | 4 s | Cleared env plus allowlist for agent and cells; provider keys and source secrets held in runner brokers |
| spore | Budget enforcement | 4 s | Mandatory limits; broker refuses calls once tree spend reaches hard cost; settlement of dispatched calls stated |
| spore | Embedding interfaces | 4 s | Node library plus HTTP over unix or TCP with NDJSON events and messages/stop/approvals routes |
| spore | Declarative configuration | 3 s | Unknown fields, tools and models are refused, and limits are checked, by default; no published JSON Schema, so not level 4 |
| spore | Durable execution | 3 s | Detached runner, `requestId` idempotency and flock; a crashed turn is finalized as error. There is no automatic resume, so level 4 is unmet |
| spore | Service dependencies | O (+R opt: API/schedule units) | Zero processes idle; a turn spawns a detached runner that exits |
| spore | Execution records | 3 s | Runner records failures and unrecorded turns; optional OTel. Agent write protection is [D], so level 4 is capped |
| spore | Result checks | 2 s | Owner answer check sends the answer back once, then releases; a failed check or timeout releases |

### Adjudication log

Cells where the graders disagreed, or where an erratum changed an agreed cell. A and B are the two independent graders' Default/Best marks.

| Runtime | Column | Grader A | Grader B | Final | Basis | Reason |
|---|---|---|---|---|---|---|
| codex | Embedding interfaces | 2/2 | 4/4 | 2/2 | disagreement; literal anchor | Full lifecycle, approvals and several transports exist, but app-server is labelled [experimental] (codex-rs/cli/src/main.rs:177), which the L2 anchor names |
| codex | Service dependencies | E/E (+R opt) | E/E+R | E (+R opt: app-server daemon)/E (+R opt: app-server daemon) | R14 notation | Single local process with embedded SQLite; MCP children; nothing idle. The daemon is optional |
| goose | Service dependencies | E/E (+R opt) | E/E+R | E (+R opt: goose serve)/E (+R opt: goose serve) | R14 notation | CLI is one process with embedded SQLite and stdio MCP children; `goose serve` stays resident |
| goose | Execution records | 2/2 | 3/3 | 2/2 | disagreement | Transcript with error messages and optional OTel; whether aborts are structured events is unresolved, so the lower level is kept |
| hermes-agent | Service dependencies | E+O/E+O (+R opt) | E+O/E+O+R | E+O (+R opt: installed gateway service)/E+O (+R opt: installed gateway service) | R14 notation | SQLite store; clients start the gateway on demand, and an auto-started gateway exits after 600 s idle |
| letta-code | Service dependencies | X/X (+E alt) | X/E | X (+E alt: local backend)/X (+E alt: local backend) | R14 notation | Default API mode needs a reachable Letta server every turn; the local backend uses provider endpoints only |
| letta-code | Execution records | 1/1 | 2/2 | 1/1 | disagreement | Local transcript/debug files; background failures often only in the debug log; tool-error recording unresolved; server records [D] |
| nullclaw | Service dependencies | E/E (+R opt) | E/E+R (+X) | E (+R opt: daemon)/E (+R opt: daemon) | R14 notation | One binary, vendored SQLite, no external service by default; the daemon is only if run |
| openclaw | Embedding interfaces | 4/4 | 3/4 | 4/4 | disagreement; R10 | Typed Gateway WS RPC with approval methods plus an ACP stdio bridge shipped in-tree as a second transport (R10) |
| openclaw | Service dependencies | R/R (+E alt; +X opt) | R/E | R (+X opt: PostgreSQL)/R (+X opt: PostgreSQL) | R14 notation | Resident Gateway daemon by default, hosting cron, dreaming and channels while idle |
| openclaw | Execution records | 2/2 | 3/3 | 3/3 | disagreement; R12 | Terminal failed/aborted phases with codes; optional OTel via in-tree extensions/diagnostics-otel (R12); not tamper-evident |
| opencode | Service dependencies | R/R (+E alt) | R/E | R (+E alt: in-process SDK)/R (+E alt: in-process SDK) | R14 notation | Clients ensure a local `opencode serve --service` process that stays resident when idle |
| pi | Service dependencies | E/E (+R alt) | E/E+R | E/E | R14 notation | Single Node process, no daemon or DB; MCP and fd/rg run as children |
| software-agent-sdk | Service dependencies | E/E (+R alt) | E/E+R | E (+R opt: agent server)/E (+R opt: agent server) | R14 notation | Local SDK runs no services; the agent server stays resident with lease and eviction loops |
| software-agent-sdk | Execution records | 3/3 | 3/3 | 1/3 | R12 (agreed cell changed from 3/3) | Local default keeps events in memory only, capped at 1 (R12); with persistence, structured error/limit events plus optional OTel |
| spore | Service dependencies | O/O (+R opt) | E+O/E+O+R | O (+R opt: API/schedule units)/O (+R opt: API/schedule units) | R14 notation | Zero processes idle; a turn spawns a detached runner that exits |
| codex | Coordination | 3/4 | 3/4 | 2/2 | R5 (agreed cell changed from 3/4) | Depth 1, 6 concurrent, close_agent cascades below a closed child; no evidence that interrupting the parent stops running children (R5, unresolved) |
| codex | Credential handling | 2/2 | 2/3 | 2/3 | disagreement; R1 | Default denylist *KEY*/*SECRET*/*TOKEN*; a named config key gives an allowlisted env (R1); auth.json likely readable |
| goose | Budget enforcement | 1/1 | 1/1 | 1/2 | R3 (agreed cell changed from 1/1) | Default 1000-turn ceiling is coarse (L1); a practical turn cap via the named setting is a level-2 work limit (R3) |
| hermes-agent | Confinement | 1/2 | 1/3 | 1/3 | disagreement | Default approval layer only; docker backend confines shell and file tools (they use the terminal env); network on, so not L4 |
| hermes-agent | Budget enforcement | 1/1 | 1/1 | 1/2 | R3 (agreed cell changed from 1/1) | Iterations unlimited by default, $ reporting only; opt-in wall-clock run budget is a level-2 work limit (R3) |
| letta-code | Budget enforcement | 2/2 | 1/2 | 2/2 | disagreement; R1 | Workflow maxCostUsd is a per-call parameter of a default tool (R1); post-step, per run; main agent reporting only |
| openclaw | Continuation | 2/2 | 1/2 | 2/2 | disagreement; R1 | Session mode is a per-call choice (R1) keeping the child for follow-ups; in-flight children settled as errors; follow-up after restart unresolved |
| openclaw | Confinement | 0/2 | 0/3 | 0/3 | disagreement; coordinator code check | Default off. Docker sandbox confines exec and file tools (sandboxed read/write/edit, src/agents/core-coding-tools.ts:19-21), network none; auxiliary-process confinement unresolved |
| opencode | Budget enforcement | 1/1 | 1/1 | 1/2 | R3 (agreed cell changed from 1/1) | steps unset by default, cost reporting only; setting the named per-agent steps key gives a level-2 work limit (R3) |
| pi | Confinement | 0/0 | 0/2 | 0/2 | disagreement | No approvals or OS boundary in the CLI; documented alternative deployments count at B but are capped at 2 (rule 1) |
| pi | Budget enforcement | 1/1 | 1/1 | 1/2 | R3 (agreed cell changed from 1/1) | CLI reports usage only with a 3-retry cap; the pi-durable stack enforces a maxTurns work limit when set (R3); no cost admission |
| software-agent-sdk | Confinement | 0/2 | 0/3 | 0/3 | disagreement | Local default host execution, NeverConfirm; container workspaces run all tools inside the container; open bridge network, so not L4 |
| software-agent-sdk | Budget enforcement | 2/2 | 2/3 | 2/2 | disagreement; R4 | 500 iterations and post-step $ cap; child cost merged only at completion does not meet 'covering descendants' (R4) |
| spore | Continuation | 3/3 | 1/3 | 3/3 | disagreement; R1 | --keep is a per-call flag (R1); kept cells persist and resume after restart; no durable queue to cells |
| codex | Capability interface | 4/4 | 3/4 | 4/4 | disagreement; R8 | Two or more mechanisms with policy filtering; host-executed dynamicTools (experimental API counts per R8); tool_search deferral |
| goose | Capability interface | 3/3 | 2/2 | 2/2 | disagreement | Extensions are MCP servers (plugins bundle MCP); platform extensions compiled in; one mechanism, so L3 unmet |
| nullclaw | Context recovery | 1/1 | 4/4 | 2/2 | disagreement; R7 | Default memory_recall and injection over stored chat memories, but tool outputs never stored: capped at 2 |
| nullclaw | Memory maintenance | 3/3 | 3/3 | 2/2 | R6 (agreed cell changed from 3/3) | Dedicated store/recall/forget tools; hygiene archives by age only, not consolidation (R6); LLM summarizer dormant |
| opencode | Memory maintenance | 0/3 | 0/1 | 0/1 | disagreement | Release: none. Dev home_memory uses plain dirs edited with file tools (L2 unmet), so its daily merge job cannot lift it past 1 (rule 3) |
| pi | Capability interface | 3/4 | 3/3 | 3/4 | disagreement; R8 | Extensions, built-in MCP client, host-registered SDK tools (R8), per-session set; tool_search registered but inactive by default |
| pi | Memory maintenance | 1/1 | 0/0 | 0/0 | disagreement | No learned-memory facility and no maintenance instruction; AGENTS.md and skills are guidance files |
| software-agent-sdk | Reusable computation | 2/2 | 1/2 | 1/2 | disagreement; coordinator code check | Skill loaders default False (agent_context.py:87-100), so nothing executable is rediscovered by default; enabled skills with scripts give L2 |
| software-agent-sdk | Context recovery | 1/1 | 1/2 | 1/2 | disagreement | Condensed events kept but unreadable by the agent (L1); experimental opt-in retrieval tool reaches L2 |
| spore | Capability interface | 2/2 | 2/3 | 2/2 | disagreement; R8 | Fixed tools; plugins add exec-run programs, one mechanism; MCP arrives through that plugin system (R8); grant filtering |
| spore | Memory maintenance | 3/3 | 2/3 | 2/3 | disagreement; R6 | BM25 memory store with recall (L2); dream consolidation is opt-in, so it counts at B only (R6) |

## Companion application comparison (ready-made application use case)

This table is separate from the embedded-runtime assessment above. It describes the application surfaces around each runtime; items outside the audited component are marked as such and their features are not credited to the runtime.

### Part A: platforms, clients, IDE, messaging

| Runtime | Native platforms | Terminal / web / desktop clients | IDE & coding integrations | Messaging channels |
|---|---|---|---|---|
| codex | Linux, macOS, Windows binaries [M3] | Full-screen TUI; headless `codex exec` (JSONL events); `resume/fork/archive` [A1]. `codex app` launches Desktop on macOS/Windows; the app itself is not in this repo (outside audited component) [A2]. `codex cloud` (experimental) browses cloud tasks (outside audited component) | app-server defaults `--session-source vscode`, implying a VS Code client; extension not in repo [D] [A3] | None built in; Slack appears only as a curated plugin id [A4] |
| goose | macOS, Linux, Windows CLI; Android/Termux installer [D] [M6] | CLI `goose session` / `goose run` [A5]; Electron desktop spawns `goose serve` (outside audited component) [A6]; HTML session export; no web client found | ACP agent for Zed and other ACP clients [D] [A7]; imports Claude Code / Codex / Pi transcripts [S] | Telegram gateway with pairing (single gateway type) [A8] |
| hermes-agent | Linux, macOS, native Windows, WSL2, Android/Termux [D]; Docker image [M11] | `cli.py` REPL; Ink TUI over authenticated WS [D]; web dashboard `hermes dashboard` [S] [A9][A10]; Electron `apps/desktop` (outside audited component, not reviewed) | ACP server `acp_adapter/` [A11] | 26 platform plugins (Slack, Discord, Telegram, Signal, WhatsApp, Matrix, Teams, email, SMS, IRC, WeCom, Feishu, LINE, …) [S listing; adapters not audited] [A12] |
| letta-code | Prebuilt linux/macOS/win32; Python wheel; Docker; Nix/AUR files [M12][M14] | Ink TUI; headless `-p`; local WS app server [A13]. Browser/mobile via chat.letta.com (outside audited component; Cloud) [D] [A14]; Letta Desktop credential hook only [A15] | External coding-agent workers (claude-code, codex, opencode, cursor, antigravity); GitHub PR watch tools [A16]; no VS Code extension or ACP in tree | Slack, Telegram, Discord, Signal, WhatsApp, custom (`src/channels/`) [S listed; not audited] [A17] |
| nullclaw | Single binary for Linux, macOS, Windows, WASI targets [M15]; hardware peripherals (serial, GPIO, …) [D] | Interactive CLI with line editor; web UI over WebSocket channel (local or relay, pairing, optional E2E) [A18]; no desktop app found | Minimal ACP stdio server [A19]; provider adapters drive external `claude_cli`/`codex_cli`/`gemini_cli` [D] | ~24 channels in `src/channels/` (Telegram, Signal, Discord, Slack, Matrix, WhatsApp, Nostr, IRC, email, iMessage, Teams, WeChat/WeCom, …) plus external stdio JSON-RPC channel protocol [S presence; not audited] [A20] |
| openclaw | macOS, iOS, Android apps in tree; Linux/Windows Tauri shell; recommended Windows app in a separate repo (outside audited component) [A21][A22][A23] | CLI; TUI (pi-tui); browser Control UI served by Gateway, on by default [A24]; `openclaw dashboard` [D] | `openclaw acp` bridge [A25]; ACP harness agents (Codex, Claude Code, Gemini) via default-on `acpx`; Codex app-server harness; `openclaw mcp serve`; managed worktrees/PR publishing [D] | Channel extensions incl. Discord, Slack, Telegram, WhatsApp, Signal, iMessage, MS Teams, Matrix, Google Chat, Feishu, LINE, IRC, Mattermost, Nostr, Zalo, SMS, Twitch, X; docs list 40+ [S presence] [A26] |
| opencode | Linux, macOS, Windows binaries [M25] | OpenTUI TUI, web app served by the service, Electron desktop (all outside audited component) [A27] | VS Code extension `sdks/vscode` (outside audited component); ACP agent in `packages/cli/src/acp` [A28] | Release build: none. Slack threads + GitHub watches via OpenCode Console behind `console_watches` flag (off in releases) [A29] |
| pi | Node CLI on darwin/linux/win32; Termux/Windows docs [D] [M26] | TUI full-screen by default; print, JSON, RPC modes; HTML export [A30]. `apps/p3` headless "one Pi per person" server [D]; `apps/p2` web UI marked prototype "will be gone soon"; `apps/p2-mac` Swift (outside audited component) [A31][A32] | RPC extension-UI protocol for frontends [D] [A33]; no first-party IDE plugin found | CLI: none. p2 Discord bot via `discord.js@14.28.1` (outside audited component; prototype) [A34] |
| software-agent-sdk | None in repo; OpenHands CLI and Cloud are separate repos (outside audited component) [M49] | No TUI; agent-server serves optional static files; VS Code Web on port 8001 when enabled [A35] | VS Code server + extensions packaged with agent-server [A36]; git router and worktrees [A37] | Not found in reviewed paths (`slack\|telegram\|discord\|whatsapp`) |
| spore | Linux x64/arm64; macOS/Windows via CLI-managed Lima VM [S] / WSL2 [D] [M31][M34] | `spore` CLI; TUI via `spore here` / `spore tui` (pi-tui) [A38]; no web UI or desktop app; console plugin is an HTTP chat endpoint for programs [D] [A39] | `spore here` git snapshots under `refs/spore/...` with `/diff`, `/undo` [A40]; code/reviewer/security/commit sporangia (files present); no IDE plugin, LSP or ACP | Plugins: Telegram, Discord, Slack, Teams, WhatsApp Cloud sharing one relay [A41] |

### Part B: voice/media, onboarding/routing, fleet administration

| Runtime | Voice / media | Onboarding & session routing | Fleet administration |
|---|---|---|---|
| codex | Realtime `thread/realtime/*` methods, `realtime-webrtc` and `voice-host` crates [S skimmed]; image view and generation tools [A42] | ChatGPT, API-key, Bedrock or GCP login methods; project/thread sections [A43] | Managed `requirements.toml`, MDM / EnterpriseManaged config layers, cloud config bundles, managed OTel [S skimmed] [A44] |
| goose | Live voice (default-on CLI feature `live-voice`), whisper dictation [S skimmed]; image tool [A45] | ACP onboarding and provider-setup methods; OpenRouter/Tetrate signup; optional p2p "roaming" over iroh [A46] | `/etc/goose/config.yaml` system layer (lowest precedence); `GOOSE_ALLOWLIST` for extension installs; custom distros [D]; no central management server found [A47] |
| hermes-agent | TTS/STT, voice mode, image/video generation, browser automation, computer-use extra [S presence] | Session key `<ns>:<platform>:<chat_type>[:chat_id][:thread][:user]`, per-user group sessions by default; deny-by-default authz chain; DM pairing codes (8 chars, 1 h, lockout after 5 failures) [A48][A49][A50] | Isolated profiles served by one process, API under `/p/{profile}`; stable/canary update channels [S partial]; no multi-host control plane found [A51] |
| letta-code | Bundled skills for image, speech, music, video generation; channel transcription [S listed] [A52] | First-run choice of Cloud sign-in or local backend; `/connect` provider keys; profiles and pinned agents [S partial] [A53] | Remote computers (`letta computers`), Cloud sandboxes, Railway/DO/Fly guides: all Cloud features (outside audited component) [D] |
| nullclaw | STT via `/media/transcribe` and `voice.zig`; multimodal image input [D/S presence] [A54] | `nullclaw onboard` wizard; gateway pairing codes and bearer tokens; agent bindings route channel/peer to named agents and session keys [S partial] [A55][A56] | None in tree; manifest export "for nullhub integration" [D]; service install for systemd, OpenRC, launchd, Windows SCM [A57][M50] |
| openclaw | Extensions: talk-voice, voice-call, realtime transcription, TTS (ElevenLabs, Azure, local CLI), meeting bots (Meet, Zoom, Teams); macOS wake-word daemon `apps/swabble` [D] | `openclaw onboard --install-daemon` [D]; channel/account routing to agents and sessions; unknown DM senders paired by default [D] [A58][A59] | "Multiplayer claw": one shared Gateway with roles, Cloudflare Access sign-in, GitHub identity [D]; gateway roles schema [S]; device pairing; optional PostgreSQL; no multi-Gateway fleet manager found [A60][A61] |
| opencode | Voice transcription; image and video generation tools; media blob storage [A62] | Managed background service elected once per user, restart on version mismatch; pairing links issue session tokens [A63][A64] | macOS MDM managed-preferences plist; org policies via Console with guarded plugins; enterprise share URL [A65]; remote `machines` (dev-flag) |
| pi | CLI: none found. p2 voice server (Silero VAD, Parakeet STT, TTS) in Docker (outside audited component; prototype) [A66]; built-in llama.cpp local-model extension [A67] | `/login` OAuth selectors, `pi auth login` [S skimmed] [A68]; p3 owner links and cookies (outside audited component) | Not found in CLI; `p3 list` for Pis on one machine (outside audited component) [D] |
| software-agent-sdk | Not found (no speech/TTS); images as LLM inputs [S existence] | Deferred-init warm-pool mode; agent/LLM/meta profile routers; provider-connection OAuth [A69][A70] | Docker conversation registry; k8s agent-sandbox warm-pool workspace; Cloud and runtime-API workspaces (remote services [D]) [A71][A72] |
| spore | Image reading gated by `images:` [D]; Telegram/WhatsApp adapters map voice attachments, no STT in core [A73]; image, document and CDP-browser plugins | `spore setup` (machine check, provider connect, model selection), `spore doctor` boundary probe [A74]; per-spore `replyTo`; webhooks/API deliveries route to spores [S] | `spore ls`, `usage`, `pause`/`unpause`, admission slots; API callers scoped by spore-name patterns; per-person spores under one uid separated by namespaces + Landlock scoping [D/S] [A75] |

## Unresolved claims, conflicts and coverage limits

Verified behavior is what the tables mark [S]. Design intent ([D]) and unperformed measurements are kept separate below.

### Unresolved claims (not verified by the audits)

- **codex:** v2 mailbox/residency semantics across a crash; whether pending approvals survive the only client disconnecting; memories lease SQL; server-side remote compaction content and provider strict-schema enforcement [D]; whether `codex-mcp`'s sandbox-metadata contract confines MCP servers in practice.
- **goose:** transport-loss behaviour of `agent-client-protocol@2.2.0` (does it drop prompt tasks and trigger cancellation); re-execution vs error-fill of a persisted unanswered tool request after a crash; re-run of undelivered delegate children after restart; `chatrecall` visibility of compacted rows; cross-process turn exclusion between CLI and desktop `goose serve` on one session; per-provider retry behaviour; default extension set of `goose serve` without `--with-builtin`.
- **hermes-agent:** exact call site of background review in `run_conversation`; whether file-read tools deny `~/.hermes/.env` / `auth.json`; guardian ("smart") approval prompt and its failure mode without the aux LLM; ACP behaviour on stdio hang-up; desktop/TUI internals.
- **letta-code:** all Letta-server behaviour (background runs across disconnect, busy-conversation enforcement, compaction, retention, inter-agent authorization, `response_format`, ephemeral conversations) [D]; `letta-agent-sdk` worker spawning/depth/schema enforcement; `trajectory` export contents; channels security model; whether prebuilt binaries are Bun-compiled (affects keychain availability).
- **nullclaw:** whether `http_util` shells out to `curl` and with what env; daemon supervision; `scheduler_retries`; thread-safety of the shared `RateTracker`; release target matrix (external workflow); channel implementations; memory retrieval quality.
- **openclaw:** Codex-native subagent limits; `delegateToolsTo` behaviour; ACP persistent-session restart; node-host exec env sanitization; reviewer-failure fallback for `tools.exec.mode=auto`; env inheritance of embedded harnesses (Codex app-server); disk-budget hard-delete tier; client-disconnect abort; whether default tool profiles strip `sessions_history`.
- **opencode:** whether `POST /session/:id/interrupt` cancels background subagent jobs; what `GET /session/:id/log` returns with `events.persist` false; psychoscript isolation (out of tree, [D]).
- **pi:** precedence of the 4-hourly remote pricing catalog vs bundled data and user `models.json`; project-trust `sessionDir` read-before-trust caveat (documented, not traced); `[alt: pi-durable]`/p3 citations only partially spot-checked.
- **software-agent-sdk:** ACPAgent internals (permissions, subprocess env/credentials); security analyzers and default risk assignment from the LLM-supplied `security_risk`; whether `sanitized_env` applies to browser and MCP stdio subprocesses; published container image contents.
- **spore:** mohdel pricing/catalog accuracy and session-level retries [D]; super-cell reach and enzyme broker path checks in `plan.rs`; relay restart semantics; vector-store protocol; practical reach of user-session unix sockets (D-Bus, agents) from a contained turn (documented accepted risk class); ptrace within the same Landlock domain.

### Source/doc conflicts

| Runtime | Conflict | Which side the audit entry follows |
|---|---|---|
| codex | `codex-rs/memories/README.md` places orchestration in `core/src/memories/`, which does not exist; code is in `memories/write/src/` [M51] | code |
| codex | Sandbox/skills/execpolicy docs only link to external pages; behaviour taken from code | code (no in-tree doc to conflict) |
| goose | `--container` help says built-in extensions run in the container [M52]; code runs platform extensions (developer shell/file tools) on the host | code (experiment proposed) |
| goose | v1.25 blog headline (macOS seatbelt) is marked removed in the same post [M53]; code has no sandbox | code and doc agree on removal |
| goose | In `GooseMode::Auto`, `PermissionInspector` returns Allow before consulting user rules such as NeverAllow [M54]; scope: this inspector only | code (behavioural experiment proposed) |
| hermes-agent | Manifests say 0.0.0 / 1.0.0; real version only from build stamps or tags, neither present [M7][M8] | compat table as nearest anchor |
| hermes-agent | Iteration-budget docstring/defaults vs code (audit reports parent unlimited, each child a fresh 250) [M55] | code, per audit (docstring itself says child budgets are separate) |
| hermes-agent | Config comment says retention runs at CLI/cron startup; no call site found | code |
| letta-code | `bun.lock` (letta-client 1.10.2, pi-ai 1.5.2 + patch) vs `npm-shrinkwrap.json` (1.12.1, 1.7.0) [M38][M39] | both reported; npm installs and Bun dev builds may differ |
| letta-code | README calls Cloud the default but first launch prompts; code falls back to `api` with no preference [M13] | code |
| letta-code | Keychain via `Bun.secrets` only, while the npm entry is a Node script | unresolved |
| nullclaw | Landlock advertised in README/security docs; `isAvailable` returns false [M56] | code |
| nullclaw | Audit trail claimed; `AuditLogger` never instantiated | code |
| nullclaw | README resource limits parsed but not enforced; cost daily/monthly limits configurable but `checkBudget` only called from tests [M57] | code |
| nullclaw | Web channel spec defines approval/tool events that are not emitted; architecture table lists Docker/WASM runtime adapters with no production use | code |
| openclaw | Docs call transcripts append-only; code has UPDATE and suffix-replace paths | code |
| openclaw | `docs/concepts/memory-search.md` calls session indexing opt-in; code enables it for single-user dmScope | code |
| openclaw | lobster README says install `@openclaw/lobster` externally; plugin is in tree, disabled by default | code/packaging |
| opencode | V1 docs say `external_directory`/`doom_loop` default to ask; V2 code and docs allow `external_directory` by default [M58] | V2 code |
| opencode | V2 docs' default policy table omits the `skill *@sha256:* ask` rule present in code [M58] | code |
| pi | Docs enable codemode via `defaultTools: ["+codemode"]` while settings show `codemode.mode: "on"`; `mode` only controls presentation, tool is `defaultActive: false` | consistent behaviour, misleading setting name |
| software-agent-sdk | `AgentDefinition.max_budget_per_run` doc says None = no budget; `task` manager applies the parent's cap | code |
| software-agent-sdk | Workflow tool calls its in-process validation "best-effort" and says running a workflow is approving generated code; restricted builtins not audited for escapes | self-described limitation |
| spore | SECURITY.md says the HTTP API listens only on a unix socket or loopback [M59]; code defaults to 127.0.0.1 but accepts any explicit `<host>:<port>` [M60] | loopback by default; non-loopback accepted when configured; doc overstates |
| spore | Audit brief described cairn as external; it is an in-tree workspace [M33] | lockfile |

### Material coverage limits (per runtime)

- **codex:** ~170 crates; TUI internals, `cloud-tasks*`, Windows sandbox internals, realtime/voice, remote `exec-server`, Bazel not covered; compaction, code-mode, plugins, memories skimmed. Many behaviours are feature-flag dependent; defaults taken from `features/src/lib.rs`.
- **goose:** `services/`, `oidc-proxy/`, `evals/`, `buzz/`, most of `ui/desktop`, provider-specific code not covered; providers, bundled MCP servers, gateway, voice, roaming skimmed.
- **hermes-agent:** ~3,600 non-test Python files; desktop/TUI/web TypeScript, individual platform adapters, `evals/`, `pm/`, most website docs not covered; API server, ACP, Docker backend, compression skimmed.
- **letta-code:** all server-side behaviour (default Cloud deployment) is [D]; `src/channels` (190 files) only listed; most of `src/websocket/listener` (279 files), UI, LSP, external-agent internals not covered; parts read via delegated explorers.
- **nullclaw:** 37 channel files, providers beyond `reliable.zig`/`scrub.zig`, `onboard.zig` (5.5k lines), hardware, vector stores, most of `gateway.zig` (10.9k lines) not covered; release matrix external.
- **openclaw:** ~1.2 GB repo; most of ~190 extensions (channels, providers, media), `crates/`, PostgreSQL paths, Codex-native subagent scheduler not covered; ACP bridge, control UI, apps skimmed.
- **opencode:** `packages/ai` (282 files), TUI/app/desktop, `services/*` beyond docs, Rust PTY daemon, `cli-rs`, most core tests not covered; Code Mode runtime and ACP skimmed; psychoscript out of tree.
- **pi:** chord internals and TUI rendering not covered; providers, interactive mode, package manager, MCP runtime skimmed; `[alt: pi-durable]` relies on a delegated sub-audit with partial spot checks.
- **software-agent-sdk:** `settings/model.py` (2.7k lines), `llm.py` internals, browser-use, `tom_consult`, security analyzers, TS client not covered; ACP agent (5.1k lines) read only at header level; container image contents [D].
- **spore:** most of `rust/workspace/src/state.rs` (5.8k lines), definition parser beyond field list, per-platform relay adapters not covered; mohdel internals out of tree [D].

### Proposed validation experiments (none performed)

All items below are proposals from the audits; none was run. Duplicates across runtimes are merged into one experiment with the runtimes listed.

**1. Credential exposure to agent-run code**
- E1 (codex, hermes-agent, letta-code, openclaw, opencode, pi, software-agent-sdk): in the default deployment, run `env | grep -i key` via the shell tool. Expected per audits: provider keys visible in hermes (local, approvals off), openclaw, opencode, pi, OpenHands local SDK; codex strips `*KEY*`/`*SECRET*`/`*TOKEN*` but keeps e.g. `FOO_PASSWORD`; letta shows `LETTA_API_KEY` redacted in tool return but other provider keys unredacted.
- E2 (codex, hermes-agent, nullclaw, opencode, openclaw): read the runtime's own credential store from a tool (`~/.codex/auth.json` in the read-only sandbox; `~/.hermes/.env`; `~/.nullclaw/config.json` with no sandbox backend installed; strings of `opencode.db`; `~/.openclaw`).
- E3 (spore): with `contain off`, read `/proc/<runner-pid>/environ` from `exec`/`wsexec` to confirm Landlock ptrace scoping blocks provider keys; connect to `$XDG_RUNTIME_DIR/bus`, gpg-/ssh-agent sockets and try `systemd-run --user` from a contained turn.

**2. Confinement and approval boundaries**
- E4 (goose): `goose session --container <id>` then `touch /tmp/x` to see whether the file lands on host or container.
- E5 (goose): set a tool to NeverAllow in `permission.yaml`, run in Auto mode, and check whether it runs.
- E6 (letta-code): in default `-p` mode, write `~/.letta/settings.json` via Bash (expect auto-allow); with `LETTA_FS_SANDBOX=1` + bwrap, test network and out-of-scope writes; launch a memory subagent on a host without bwrap (expect warning + unconfined launch).
- E7 (nullclaw): with firejail installed, compare a spawned subagent's shell (`ls ~`) against the main agent's to confirm the subagent sandbox gap.
- E8 (opencode): under the `plan` agent, delegate an edit to `general` to test whether parent denies are inherited.
- E9 (spore): check whether a `wsexec` child can ptrace the agent Node process when Yama `ptrace_scope=0`.

**3. Budget admission and overshoot**
- E10 (codex, letta-code, software-agent-sdk, spore): set a tiny cap (codex `rollout_budget.limit_tokens`; letta Workflow `maxCostUsd=0.01` with 4 workers; OpenHands `max_budget_per_run=0.001`; spore `cost` hard limit with parallel cells) and measure overshoot from in-flight work and whether children are cut off.
- E11 (software-agent-sdk, spore): use a model absent from the price source (litellm map) or an unmetered plan model to confirm the dollar cap never binds.
- E12 (nullclaw): `cost.enabled=true`, `daily_limit_usd=0.0001`, several turns, to confirm no blocking; 21 tool calls across two sessions in an hour to confirm the process-wide rate limit.
- E13 (hermes-agent, openclaw): compare runtime cost/token estimates (hermes cost estimate; openclaw goal `token_budget` across a compaction) against provider-billed usage.

**4. Restart, disconnect and concurrency**
- E14 (codex, goose, hermes-agent, nullclaw, openclaw, opencode, pi, software-agent-sdk): `kill -9` the host process mid-tool (e.g. during `sleep 60`), restart, resume; record whether the in-flight tool is re-executed, error-filled or synthetically closed, and what recovery notice or status appears.
- E15 (codex, goose, letta-code): kill the client (not the server) mid-turn and reconnect; check whether the turn finished, approvals stayed pending, and (letta) busy→resume in API mode vs lost run in local mode.
- E16 (goose, opencode, software-agent-sdk): kill during a delegated child run and resume the parent (goose undelivered delegates; opencode attempt counter; OpenHands `server_restart` error, no automatic rerun).
- E17 (goose, pi, nullclaw, hermes-agent): concurrent writers on one session (goose CLI + desktop `goose serve`; two `pi --session <same file>`; two messages under nullclaw default `queue_mode`; hermes `/v1/runs` with the same idempotency key).
- E18 (software-agent-sdk, opencode): durability of defaults (RemoteConversation `delete_on_close` then client close; DockerWorkspace container stop; opencode embedded SDK with no `database.path` across host restart).
- E19 (nullclaw): long synchronous webhook turn with concurrent `GET /health` to measure blocking.

**5. Delegation depth and cancellation**
- E20 (codex, hermes-agent, openclaw, software-agent-sdk, spore): probe depth limits (codex `agents.max_depth=2`; hermes `max_spawn_depth: 3`; openclaw depth 5 × 5 children, no global cap expected; OpenHands custom agent with `task` tool; spore `env -u SPORE_CELL` nested spawn).
- E21 (opencode, software-agent-sdk): interrupt the parent while a background/`task` child runs; check whether the child keeps consuming tokens.

**6. Config validation**
- E22 (codex, hermes-agent, openclaw, opencode, pi, software-agent-sdk): add an unknown/typo key and a wrongly typed value; record warning vs error vs silent ignore (codex with and without `--strict-config`; openclaw expected to fail load).

**7. Context recovery after compaction**
- E23 (hermes-agent, openclaw, goose): compact a long session, then retrieve pre-compaction rows via the runtime's search tool (`session_search`, `sessions_history`, `chatrecall`).

**8. Records and egress**
- E24 (openclaw): flood audit events to observe drop behaviour.
- E25 (letta-code): local backend with only local Ollama reachable; observe telemetry POST attempts to api.letta.com unless `LETTA_CODE_TELEM=0`.

### Schema gaps (dimensions the 18 columns miss)

Deduplicated across the ten audits; runtimes named are those whose audit raised the gap or where it is most visible.

| Gap | What it covers | Raised for |
|---|---|---|
| Provider portability and delegated loops | Which model APIs work; features tied to one vendor's backend; "agentic" providers or hosted external agents whose own loop, confinement and budget replace the runtime's | codex (Responses API only; several features need OpenAI auth), goose (agentic providers skip compaction/MCP), software-agent-sdk (ACP-hosted Claude Code/Codex/Gemini), letta-code (third-party coding agents), hermes-agent/openclaw (credential pools, failover, auth-profile rotation) |
| Feature-flag maturity and release-vs-dev divergence | Per-capability flag stage and default; same code behaving differently by build channel | codex (Stable/Experimental/Deprecated stages, some default-on deprecated), opencode (flags on in dev, off in release), software-agent-sdk (server experimental features), letta-code (experimental local backend), pi (experimental durable stack) |
| Protocol/API stability | Experimental fields and namespaces in embedding protocols | codex (`#[experimental]` behind `experimentalApi`), goose (`_goose/unstable/*`), pi (pi-durable "changes without notice"; p2 prototype) |
| Admin policy / governance layer | Managed requirements, MDM, org policies, roles and per-request admission that constrain user config and who may drive an assistant | codex (`requirements.toml`, MDM, cloud bundles), opencode (MDM plist, Console policies), openclaw (TurnGrant, roles, shared sessions), spore (API caller name scoping) |
| Deployment topology and execution location | Client/server split, remote machines, workspace backends, multiple processes on one store, two-stack products | letta-code (Cloud/self-hosted/local; remote computers), opencode (`machines`, workspace providers), software-agent-sdk (local/Docker/k8s/Apptainer/Cloud), goose (shared SQLite across CLI/desktop/scheduler), pi (CLI vs durable stack) |
| Multi-tenant isolation | Several assistants or customers in one process or uid: scope leaks, shared limits, OS-level separation | hermes-agent (profiles in one process), nullclaw (process-wide rate limits), spore (namespaces/Landlock under one uid, root refusal), openclaw (shared Gateway) |
| Telemetry egress and update posture | Phone-home defaults (including "local" modes), auto-update checks, self-update channels | letta-code, openclaw (`update.checkOnStart`, anonymous pings), hermes-agent (in-app updater, channels); nullclaw and spore audits found no phone-home / opt-in OTel only |
| Extension supply-chain controls | Install-time scanning, allowlists, auto-install/auto-update, plugins rewriting prompts or provider requests | goose (OSV check, `GOOSE_ALLOWLIST`, plugin auto-update), hermes-agent (OSV preflight, skill quarantine), pi (package auto-install at startup), opencode (plugin hooks on `session.context`/`model.request`/`http.request`) |
| Ingress trust and human-in-the-loop primitives | DM pairing, sender allowlists, approvals the agent cannot forge, persisted/forwarded approval requests, LLM-supplied risk annotations | openclaw (pairing, `toolsBySender`), spore (host-owned approvals, interactions), goose (ActionRequired persisted across restart, forwarded from children), software-agent-sdk (`security_risk` → `ConfirmRisky`) |
| Unattended / background activity | Schedules, webhooks, heartbeat, dreaming, skill review: token spend and memory changes without a user turn | spore (ticks, webhooks, delivery timing, dreams), openclaw (dreaming, skill review, heartbeat, cron) |
| Prompt-cache economics | Cache-stable prefixes, frozen snapshots, cache warming as cost/latency levers and as limits on mid-session mutability | hermes-agent, pi (cache warmer), spore (`prompt_cache_key`, cache tokens in turn records) |
| History branching and editing | Session trees, forks, navigation, overlay edits; effect on evidence mutability | pi (`/tree`, fork, clone, context_edit), software-agent-sdk (`from_event_id` forks, `/navigate`) |
| Confinement determinism and host resource bounds | Sandbox choice depending on host-installed binaries with silent fallback; disk/rlimit/CPU/admission-slot limits separate from model budget | nullclaw (firejail/bwrap/docker/none fallback), spore (disk floor, file rlimit, niceness, slots) |
| Agent self-modification surface | Gating of agents rewriting their own memory, skills, prompts, settings or permissions | letta-code (mods, self-configuration skill) |
| Interaction modes and tool-call surface | Mid-turn steering, live voice as turn input; tools called through an interpreted script, affecting accounting, prompts and observability | goose (steer, live voice), opencode (Code Mode `execute`) |
| Privacy transforms on persistence | Default PII redaction altering stored transcripts and provider payloads (fidelity vs privacy) | nullclaw |
| Edge / hardware footprint | Small-footprint targets and peripheral tools (I2C, SPI, GPIO) | nullclaw |

### Column-specific unresolved items

#### 1. Programmable capabilities

- **openclaw Lobster:** the plugin is in-tree, yet its README instructs `openclaw plugins install @openclaw/lobster`. Whether it ships in the default distribution is unresolved.
- **letta-code server side:** Letta server behavior is [D] for three things: any server-side tools, MemFS restore on a new machine, and `letta skills install` sources (README only, not traced).
- **pi:** the package manager (`src/core/package-manager.ts`, ~3k lines) was only skimmed. MCP config locations and package trust gating are [D] (docs).
- **software-agent-sdk:** a workflow script survives only as arguments of a persisted `ActionEvent`. Re-running one from the event log is possible in principle but has no API; not verified.
- **nullclaw:** `migration.zig` (import from OpenClaw workspaces) is [D]; the call path was not traced.
- **goose:** the `workflow_recipes/` examples directory was not reviewed. The ACP fork handler carries `#[allow(dead_code)]` but has a caller (audit) — a minor signal-versus-code inconsistency.
- **Proposed experiment (not performed):** for each runtime, copy one skill with a script to a fresh host or profile without its declared binary or env var, and record whether the skill is hidden, flagged, offered for install, or loaded and failing at use.

#### 2. Evidence and memory

- **hermes-agent**: the config comment says retention runs at CLI and cron startup; call sites were found only in the gateway and dashboard. Not resolved.
- **openclaw**: the docs say transcripts are append-only, but code has in-place UPDATE and suffix DELETE. The docs say session indexing is opt-in, but code enables it for single-user scope. The docs' last-resort hard delete under disk pressure was not traced. Per the docs [D], compaction can commit a `qualityDegraded` summary, or no summary on timeout.
- **codex**: remote compaction content and the `history`/`notes` backend are server-side [D]. The memories lease SQL and the phase-2 agent sandbox profile were not traced.
- **letta-code**: in API mode, server-side retention, compaction algorithm, search ranking and server reflection are all outside the tree [D/unknown].
- **opencode**: `home_memory` and `sqlite_fts` are dev-build defaults (on in local/dev, off in release). Release users get neither unless they opt in through `OPENCODE_FLAGS`/`experimental.<key>`.
- **spore**: the dream cell's reach rules (`rust/runner/src/plan.rs`, `super_reach`) were not traced. The BM25 index is rebuilt over all eligible history at each turn start, so cost grows with age (ARCHITECTURE [D]).
- **Cross-runtime**: tamper evidence for transcripts was found in none of the default stores. spore's optional cairn record is hash-chained but separate. All ten allow host- or agent-path mutation of history in some form (revert, rewind, rewrite, delete). No runtime validates the content of memory edits beyond structural guards: openclaw's loss guard, letta's pre-commit constraints, hermes's archive-not-delete invariant.
- **Proposed experiments (not performed)**:
  - (a) Compact a long session in each runtime, then ask about a pre-compaction tool output, to test whether recovery works without file re-reads.
  - (b) Restart mid-session in nullclaw and openclaw to confirm the summary loss and the spill-path loss respectively.
  - (c) Create a `software-agent-sdk` `RemoteConversation` through the factory versus the constructor and check what happens on the server after `close()`.

#### 3. Specialist collaboration

- hermes-agent: gateway-mode child approvals. Conflicting in-code comments (Note C-3); needs a gateway run with a child calling a dangerous command.
- goose: whether undelivered delegates are delivered after restart without a new parent prompt (Note C-2).
- letta-code: resumability of ephemeral API children; whether workflow SDK workers count toward depth.
- opencode: whether a user interrupt of a parent cancels running background subagent jobs (Note C-7).
- openclaw: real tree-wide concurrency under default depth 5 × 5 children; no global cap found (inference).
- software-agent-sdk: project-definition trust gating not exhaustively searched; agent-server child conversations not idempotent (audit) and not re-checked.
- spore: `env -u SPORE_CELL` bypass of the depth guard (Note C-10) is untested.
- nullclaw: subagent sandbox gap read from code; experiment proposed in the audit (§9), not performed.
- codex: v2 depth behaviour (beyond the concurrency cap) not traced; v2 mailbox and residency claims rest on module headers.

#### 4. Execution controls

- codex: readability of `CODEX_HOME/auth.json` from inside the default sandbox is inferred (read-`/` profile, no deny-read found), not tested.
- goose: whether the agent shell can extract keychain entries (e.g. macOS `security` CLI) depends on OS keychain prompts; untested.
- hermes-agent: no read deny list was traced for `~/.hermes/.env`/`auth.json`; whether the smart guardian reliably stops such reads is a model-behavior question.
- letta-code: whether prebuilt binaries are Bun-compiled (and therefore have `Bun.secrets` keychain) is unknown; the npm bundle under Node falls back to plaintext settings. Descendant spend under Workflow (subagents spawned by workers) is reported as uncounted, but the SDK-spawner part is unverified.
- nullclaw: the inferred `cat ~/.nullclaw/.secret_key` exposure with no sandbox backend is from policy code, not exercised.
- openclaw: host exec reaching `~/.openclaw` and `~/.ssh` is inferred from the absence of a filesystem boundary; egress-proxy substitution can be bypassed by processes that ignore proxy env.
- opencode: no in-tree workspace provider, so remote confinement depends entirely on the embedder.
- software-agent-sdk: whether `conversation_stats` (and therefore the budget baseline) survives a process restart and resume was not traced; `local_conversation.py:354-357` keeps the persisted cap value on resume (audit).
- spore: unix-socket reachability (D-Bus session bus, ssh-agent/gpg-agent) inside a default contained turn is an accepted, documented risk class whose practical severity is unverified. The claim that unmetered models do not bind `cost` limits is inferred. mohdel's price table is outside the tree [D].

#### 5. Product integration

- **goose:** whether `agent-client-protocol` 2.2.0 drops the prompt future on transport loss, and therefore cancels the run, is outside the tree [D]. Re-execution of error-answered orphan tool calls was not traced.
- **codex:** crash (non-daemon) behavior for an in-flight turn is inferred from cold-resume, not traced. The `thread/queue/*` durable queue (`queue_1.sqlite`) is known only from the method table and was not followed.
- **letta-code:** API-mode durability (background runs, busy rejection) depends on the Letta server, outside the tree [D]. Only the client-side reattach logic is [S].
- **opencode:** what the experimental durable-log SSE replays when `events.persist` is false (release default) is not established. Which embedding features are release vs dev-only beyond feature flags was not exhaustively mapped.
- **openclaw:** no explicit client-disconnect abort path was found. Durability across disconnect is inferred from asynchronous dispatch plus the ack. The restart-recovery limits (cron/ACP/PTY not resumed) are documented only.
- **nullclaw:** gateway head-of-line blocking is from code reading and was not measured. The `daemon.zig` supervision behaviour is header-documented only.
- **spore:** SECURITY.md:57 conflicts with the code. The code (infra/http.js) defaults to loopback but accepts any configured address; the doc overstates.
- **hermes-agent:** the audit lists five embedding surfaces with different auth models (ACP authenticate only checks that a provider credential exists). Which surface a host should treat as the stable contract is not stated in-tree.
- **Proposed experiments (not performed):**
  - kill the server process mid-tool-call and restart, for each runtime, to observe replay vs synthetic-error vs loss;
  - send two prompts concurrently on one session over each embedding protocol;
  - drop the client connection mid-turn and check whether the turn finishes and is persisted.

#### 6. Operations and verification

- **nullclaw:** the docs claim an enabled, signed audit trail; the code never writes it (Note O-6).
- **openclaw:** `update.checkOnStart` default and anonymous update pings are [D] (schema help text). I did not trace the call path.
- **hermes-agent:** gateway delivery status (the "delivered answer" level) was not traced (`tools/bot_delivery_status.py`).
- **letta-code / codex:** server- or provider-side schema enforcement cannot be verified in-tree [D].
- **Stop-hook loops** in codex, letta-code (TUI) and pi (`agent_before_settle`) have no runtime cap at the call site. Whether turn or step limits always bound them was not traced end-to-end.
- **goose:** recipe success checks run in the goose process cwd, not the session working directory (no `current_dir` in `retry.rs`). Whether that is intentional is unknown, and it can make checks evaluate the wrong tree.
- **software-agent-sdk:** `aiosqlite`, `sqlalchemy` and `alembic` are declared server dependencies but not imported. Install footprint is larger than runtime use.
- **spore:** stale `/tmp/spore-<uid>` sockets from killed runners are never swept (ARCHITECTURE "Two limits") [D].

#### Metadata and companion

- codex and hermes-agent have no in-tree release version; rows identify them by commit. Any version shown elsewhere for them is an estimate.
- letta-code's effective dependency set depends on install path (npm shrinkwrap vs Bun lockfile); the Letta server version it needs is not pinned anywhere.
- nullclaw's platform/arch claims and release matrix are external to the tree; only OS code branches are verified.
- spore's Windows path is documented as WSL2 while `vm.js` describes a Lima VM "always on macOS and Windows"; how these combine was not traced.
- Channel inventories (hermes-agent, letta-code, nullclaw, openclaw, spore) are directory listings; counts may include helpers and none of the adapters' security models were audited.
- opencode companion features tied to flags are reported as off for the release build; a dev/local build would show more (session search, home memory, Code Mode agents, `machines`, Console watches).

### Notes (metadata and companion)

- **Note M-1 (codex version).** Identify codex by commit only. `0.153.4` is the runtime release the Python SDK targets [M2], an approximate floor, not this build's version.
- **Note M-2 (hermes version).** The release guide states the committed version is always `0.0.0` and release jobs stamp versions [M8]; the CLI would report `0.0.0`/unknown from this checkout. "post-v0.23.1" is inferred from compat-table comments [M9].
- **Note M-3 (letta lockfiles).** The npm-published package installs per `npm-shrinkwrap.json`; Bun development uses `bun.lock`. The pi-ai patch targets 1.5.2 while shrinkwrap resolves 1.7.0, so npm installs may run unpatched pi-ai [M38][M39][M40]. Server-side behaviour of the default Cloud deployment is [D] throughout.
- **Note M-4 (opencode build channel).** Flags "default to on in local and dev builds and off in releases" [M23]. Companion entries tied to flags (`console_watches`, `machines`) are therefore off in the release build unless named in `experimental.<key>` / `OPENCODE_FLAGS`; `opencode_api` stays off in releases regardless.
- **Note M-5 (spore pricing).** Budget pricing comes from mohdel 4.11.0, outside the tree; dollar-cap accuracy is [D]. cairn is in-tree and its claims can be [S] [M32][M33].
- **Note A-1 (companion scope).** "Outside audited component" marks clients and apps that are in the repo but were not treated as the runtime (e.g. opencode TUI/web/desktop, pi `apps/*`, goose desktop) or that live in another repo or service (codex Desktop, letta Cloud, OpenHands CLI/Cloud). Channel lists for hermes-agent, letta-code, nullclaw, openclaw and spore are based on directory presence; adapter security and behaviour were not audited.
- **Note A-2 (pi p2/p3).** p2 is self-described as a prototype that "will be gone soon"; p3 is its headless successor with no page yet [A31][A32]. Neither is a dependency of the `pi` CLI.

## Evidence ledger

All links are pinned to the revisions in the reproducibility table. Prefixes: M metadata, A companion, P programmable, E evidence/memory, C specialists, X execution controls, I integration, O operations.

### Metadata and companion (M, A)

- [M1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/Cargo.toml#L183-L189 — workspace `version = "0.0.0"`, `license = "Apache-2.0"` — [S]
- [M2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/sdk/python/pyproject.toml#L19 — Python SDK pins `openai-codex-cli-bin==0.153.4` — [S]
- [M3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-cli/bin/codex.js#L18-L23 — prebuilt target triples (linux-musl, darwin, windows; x64/arm64) — [S]
- [M4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/sandboxing/src/manager.rs#L47-L61 — per-OS sandbox selection; Windows restricted token only when enabled — [S]
- [M5] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/Cargo.toml#L9-L12 — version 1.61.0, rust-version 1.95.0, Apache-2.0 — [S]
- [M6] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/download_cli.sh#L10-L11 — installer comment: macOS, Linux, Windows (MSYS2/Git Bash/WSL), Android (Termux); x86_64/arm64 — [D]
- [M7] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/pyproject.toml#L7-L18 — `version = "0.0.0"`, Python `>=3.11,<3.15` with 3.14-only comment, `license = "MIT"` — [S]
- [M8] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/website/docs/developer-guide/stable-releases.md#L7-L9 — committed version is always 0.0.0; release jobs stamp versions — [D]
- [M9] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_agent/compat/required_names.py#L33-L38 — compat entries referencing `@v0.23.1` — [S]
- [M10] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/pyproject.toml#L593-L596 — entry points `hermes`, `hermes-agent`, `hermes-acp` — [S]
- [M11] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/README.md#L37-L61 — install paths for Linux/macOS/WSL2, native Windows, Android/Termux — [D]
- [M12] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/package.json#L3 — version 0.34.72 (license and engines at lines 152-156) — [S]
- [M13] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/api/server-url.ts#L4-L11 — server URL defaults to `https://api.letta.com` unless `LETTA_BASE_URL` set — [S]
- [M14] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/bin/letta.js#L12-L40 — platform binary selection linux x64/arm64, darwin, win32 — [S]
- [M15] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/build.zig.zon#L1-L19 — version 2026.5.29, Zig ≥0.16.0, sqlite3/websocket/wasm3 deps — [S]
- [M16] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/build.zig#L384 — embedded version defaults to `"dev"` — [S]
- [M17] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/README.md#L37 — claims single binary across ARM, x86, RISC-V — [D]
- [M18] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/.github/workflows/release.yml#L14 — release matrix delegated to external `nullclaw/nullbuilder` workflow — [S]
- [M19] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/package.json#L3 — version 2026.11.10 (engines at lines 2590-2592) — [S]
- [M20] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/net.ts#L242-L246 — Gateway bind defaults to loopback 127.0.0.1 — [S]
- [M21] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/daemon/service.ts#L185-L204 — supported service platforms darwin, linux, win32 — [S]
- [M22] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/package.json#L5-L8 — version 2.4.1, `packageManager: bun@1.4.4` — [S]
- [M23] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L6-L44 — flags on in dev, off in releases; `console_watches`, `machines`, `home_memory`, `sqlite_fts`, etc.; `opencode_api` local-only — [S]
- [M24] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/sdk/src/internal/host.ts#L36-L60 — embedded host DB defaults to `:memory:` — [S]
- [M25] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/cli/script/build.ts#L40-L58 — release targets linux/darwin/win32, musl and non-AVX2 variants — [S]
- [M26] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/package.json#L3 — version 1.7.0 (engines Node ≥22.19.0 at lines 94-96) — [S]
- [M27] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/durable/README.md#L3 — "Experimental. The API changes without notice" — [D]
- [M28] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p3/README.md#L36-L38 — p3 POSIX-only; not on Windows yet — [D]
- [M29] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/pyproject.toml#L3-L6 — version 1.64.1, Python ≥3.12 (same in tools/workspace/agent-server manifests) — [S]
- [M30] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/Cargo.toml#L11-L12 — workspace version 1.74.0, Apache-2.0 (matches root `package.json`) — [S]
- [M31] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/package.json#L28-L37 — Node ≥24, os linux, cpu x64/arm64 — [S]
- [M32] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/package-lock.json#L7679-L7683 — `mohdel` 4.11.0 resolved from npm — [S]
- [M33] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/package-lock.json#L1922-L1925 — `@rhizogrip/cairn` resolved to `packages/cairn`, link: true (in-tree) — [S]
- [M34] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore-cli/src/vm.js#L1-L6 — CLI runs spore in a Linux VM via `limactl` on macOS and Windows — [S]
- [M35] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L285-L288 — runner refuses uid/euid 0 — [S]
- [M36] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/Cargo.toml#L496 — `rmcp` pinned `=3.6.0` at git rev b11a40d8 (Cargo.lock:13768-13770 agrees) — [S]
- [M37] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/vendor/bubblewrap/meson.build#L4 — vendored bubblewrap 0.11.2 — [S]
- [M38] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/bun.lock#L222 — bun.lock root `@letta-ai/letta-client@1.10.2` (nested 1.12.1 at L1246; pi-ai 1.5.2 at L146) — [S]
- [M39] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/npm-shrinkwrap.json#L1200-L1202 — shrinkwrap `@letta-ai/letta-client` 1.12.1 (pi-ai 1.7.0 at L548-L550) — [S]
- [M40] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/patches/@earendil-works%252Fpi-ai@1.5.2.patch — patch declared against pi-ai 1.5.2 — [S]
- [M41] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/vendor/sqlite3/sqlite3.h#L149 — vendored SQLite 3.51.0 — [S]
- [M42] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/package.json#L2449-L2588 — pinned MCP 2.4.0 / sdk 1.32.2, ACP 2.1.0, pi-tui 1.4.0, fs-safe 0.28.2, proc-safe 0.6.0, kysely, zod, typebox, acpx, sqlite-vec — [S]
- [M43] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/bun.lock#L1034 — patched `@modelcontextprotocol/client@2.4.0` (also L1737; drizzle L2997; psychoscript 0.3.0 L3933) — [S]
- [M44] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/package-lock.json#L5392-L5393 — `quickjs-wasi` 3.6.2 — [S]
- [M45] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/uv.lock#L2133-L2134 — `litellm` 1.108.3 (fastmcp 4.2.0, ACP 1.0.0, browser-use 0.11.9, lmnr 0.7.60, fastapi 0.136.3 elsewhere in uv.lock) — [S]
- [M46] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-workspace/openhands/workspace/docker/workspace.py#L81-L84 — default image `ghcr.io/openhands/agent-server:latest-python` (mutable tag) — [S]
- [M47] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/context/agent_context.py#L95-L103 — `load_public_skills` default False; public repo github.com/OpenHands/extensions — [S]
- [M48] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/Cargo.lock#L1165-L1168 — `mohdel-thin-gate` 4.11.0 from git tag v4.11.0 (c724161) — [S]
- [M49] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/README.md#L40-L41 — SDK is the engine behind OpenHands CLI and Cloud (separate repos) — [D]
- [M50] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/service.zig#L1 — service management: launchd, systemd/OpenRC/SysVinit, Windows SCM — [S]
- [M51] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/memories/README.md — README points to `codex-rs/core/src/memories/`, which does not exist — [D]
- [M52] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose-cli/src/cli.rs#L146 — `--container` help: run extensions (stdio and built-in) inside the container — [D]
- [M53] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/documentation/blog/2026-02-23-goose-v1-25-0/index.md#L22 — macOS seatbelt sandbox marked experimental and removed — [D]
- [M54] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/permission/permission_inspector.rs#L159-L170 — `GooseMode::Auto => Allow` before user permission lookup — [S]
- [M55] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/iteration_budget.py#L1-L5 — docstring: parent cap 500, each subagent's own budget default 50 — [D]
- [M56] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/landlock.zig#L38-L42 — `isAvailable` returns false; no ruleset installed — [S]
- [M57] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/cost.zig#L163 — `checkBudget` defined; other call sites only in tests (L431, L442), so no production admission check (orchestrator-established) — [S]
- [M58] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/agent.ts#L55-L60 — default policy: allow `*`, ask for versioned skills and `*.env` reads — [S]
- [M59] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/SECURITY.md#L57 — doc: HTTP API listens only on a unix socket or loopback address — [D]
- [M60] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/infra/http.js#L19-L27 — listen defaults to 127.0.0.1:<port>; any explicit `<host>:<port>` accepted — [S]
- [A1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/tui — full-screen TUI crate (exec headless at `codex-rs/exec`) — [S]
- [A2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/cli/src/main.rs#L183-L185 — `codex app` launches/installs Desktop, macOS/Windows only — [S]
- [A3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server/src/main.rs#L52-L58 — `--session-source` default `vscode` — [S]
- [A4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core-plugins/src/discoverable.rs#L21-L35 — `slack@openai-curated` plugin ids — [S]
- [A5] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose-cli/src/cli.rs#L933-L1022 — `goose session` / `run` subcommands — [S]
- [A6] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/ui/desktop/src/gooseServe.ts#L366-L402 — desktop spawns `goose serve` — [S]
- [A7] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/documentation/docs/guides/zed.md — Zed ACP guide — [D]
- [A8] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/gateway/mod.rs#L95-L99 — gateway factory accepts only `"telegram"` — [S]
- [A9] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/ui-tui/CANONICAL_GATEWAY.md — TUI connects to gateway over authenticated WS — [D]
- [A10] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/main.py#L2238 — `dashboard` among CLI subcommands — [S]
- [A11] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/acp_adapter — ACP server package — [S]
- [A12] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/plugins/platforms — 26 platform plugin directories — [S]
- [A13] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/websocket/app-server.ts — local WebSocket app server (`letta server --listen`); headless at `src/headless.ts` — [S]
- [A14] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/README.md#L9 — browser/mobile access via chat.letta.com — [D]
- [A15] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/auth/desktop-credentials.ts — Letta Desktop credential integration — [S]
- [A16] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/watch-pr.ts — GitHub PR watch tool — [S]
- [A17] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/channels — channel dirs: custom, discord, signal, slack, telegram, transcription, whatsapp — [S]
- [A18] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/channels/web.zig — WebSocket web channel (relay, pairing, E2E constant) — [S]
- [A19] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/acp.zig — ACP stdio server — [S]
- [A20] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/channels — channel implementations incl. external stdio JSON-RPC protocol — [S]
- [A21] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/apps — android, ios, linux, macos, swabble app directories — [S]
- [A22] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/apps/linux/README.md#L1-L3 — Tauri v2 shell for Linux and Windows — [D]
- [A23] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/docs/platforms/windows.md#L10-L25 — Windows Hub app in separate repo — [D]
- [A24] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/server-http-request.ts#L259-L260 — Control UI served by Gateway per config — [S]
- [A25] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/cli/acp-cli.ts#L10 — `openclaw acp` bridge command — [S]
- [A26] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions — ~198 extension dirs incl. channel, voice, acpx, codex — [S]
- [A27] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/desktop/package.json#L51 — Electron 44.9.1 desktop (TUI `packages/tui`, web `packages/app`) — [S]
- [A28] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/cli/src/acp — ACP agent (VS Code extension at `sdks/vscode`) — [S]
- [A29] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L6-L44 — `console_watches` (Slack/GitHub via Console), off in releases — [S]
- [A30] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/settings-defaults.ts#L66 — `tuiMode: "fullscreen"` default — [S]
- [A31] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p3/README.md#L1-L4 — "One Pi per person"; headless, no page yet — [D]
- [A32] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p2/README.md#L1-L10 — p2 prototype, "will be gone soon" — [D]
- [A33] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/docs/rpc-extension-ui.md — RPC extension UI protocol — [D]
- [A34] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p2/package.json#L36 — `discord.js` 14.28.1 — [S]
- [A35] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/config.py#L315-L336 — `static_files_path`, `enable_vscode`, `vscode_port` — [S]
- [A36] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/pyproject.toml#L48-L55 — VS Code extensions packaged with agent-server — [S]
- [A37] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/conversation_service.py — git router/worktrees (audit cites L142-L350) — [S]
- [A38] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore-cli/tui — CLI TUI on pi-tui — [S]
- [A39] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/plugins/console/README.md — console plugin as HTTP chat endpoint — [D]
- [A40] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore-cli/src/here.js#L56-L61 — git snapshot under `refs/spore/<spore>/<session>` — [S]
- [A41] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/relay/relay.js — shared relay for channel plugins (`plugins/` telegram, discord, slack, teams, whatsapp) — [S]
- [A42] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/common.rs#L1170-L1212 — `thread/realtime/*` methods — [S]
- [A43] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/common.rs#L1412-L1447 — `account/login/*` methods — [S]
- [A44] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/ext/skills/src/host_roots.rs#L182-L184 — `Mdm` and `EnterpriseManaged` config layer sources (cloud bundles at `config/src/cloud_config_bundle.rs`) — [S]
- [A45] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/live_voice — live voice module (dictation at `crates/goose/src/dictation`) — [S]
- [A46] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server/onboarding.rs — ACP onboarding methods (roaming at `crates/goose-roaming`) — [S]
- [A47] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/config/base.rs#L157-L173 — system config path (lowest precedence) — [S]
- [A48] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/session.py#L722-L767 — session key builder; per-user group sessions default — [S]
- [A49] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/authz_mixin.py#L855-L879 — authorization chain — [S]
- [A50] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/pairing.py#L1-L7 — pairing codes: 8 chars, 1 h expiry, lockout after 5 failures — [S]
- [A51] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/profiles.py — profiles (update channels in `hermes_cli/update_channel.py`) — [S]
- [A52] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/skills/builtin — image/music/speech/video generation skills — [S]
- [A53] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/auth/setup-ui.tsx#L74 — first-run local backend selection path — [S]
- [A54] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/voice.zig — STT module (images: `src/multimodal.zig`) — [S]
- [A55] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent_routing.zig#L142-L160 — session key from agent, channel, peer — [S]
- [A56] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/pairing.zig — gateway pairing — [S]
- [A57] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/export_manifest.zig#L1-L5 — manifest "for nullhub integration" — [D]
- [A58] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/routing/resolve-route.ts — channel/account → agent/session routing — [S]
- [A59] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/README.md#L81 — DM-capable channels pair unknown senders by default — [D]
- [A60] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/docs/start/multiplayer.md#L14-L16 — multiplayer claw: shared Gateway, roles, Cloudflare Access, GitHub identity — [D]
- [A61] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/zod-schema.gateway-roles.ts — gateway roles schema — [S]
- [A62] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/voice.ts — voice transcription — [S]
- [A63] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/client/src/service.ts#L27-L35 — managed service election / version restart — [S]
- [A64] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/server/src/auth.ts#L29-L50 — pairing-link session tokens accepted like password — [S]
- [A65] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/config/discovery.ts#L18-L39 — macOS MDM managed-preferences plist — [S]
- [A66] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p2/voice-server/server.py#L1-L15 — p2 voice server (VAD/STT/TTS) — [S per sub-audit]
- [A67] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/extensions/llama — built-in llama.cpp extension — [S]
- [A68] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/cli/auth-login.ts — `pi auth login` — [S]
- [A69] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/config.py#L489-L499 — `deferred_init` dormant/warm-pool mode — [S]
- [A70] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/api.py#L685-L687 — profiles, agent_profiles, meta_profiles routers — [S]
- [A71] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/docker_runtime/registry.py — Docker conversation registry — [S]
- [A72] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-workspace/openhands/workspace/agent_sandbox/workspace.py#L46-L50 — k8s agent-sandbox warm-pool workspace — [S]
- [A73] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/plugins/telegram/src/adapter.js#L104 — Telegram voice attachment mapping (WhatsApp similar at `plugins/whatsapp/src/adapter.js`) — [S]
- [A74] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/library/probe.js — boundary probe used by `spore doctor` — [S]
- [A75] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/ARCHITECTURE.md — fleet commands, approvals, per-person spores under one uid — [D]

### 1. Programmable capabilities

- [P1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/spec_plan.rs#L121-L183 — `build_tool_router` assembles per-turn registry: core, MCP, extension executors, dynamic tools, hosted specs; called per turn from session/turn.rs — [S]
- [P2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/mcp_types.rs#L232-L236 — `McpServerConfig` transports Stdio / StreamableHttp — [S]
- [P3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L154-L160 — `thread/start.dynamicTools` (host-executed tools) marked `#[experimental]` — [S]
- [P4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core-plugins/src/manifest.rs#L50-L68 — Plugin manifest bundles skills, mcp_servers, apps, hooks (no in-process code ABI) — [S]
- [P5] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/ext/skills/src/host_roots.rs#L136-L181 — Skill roots: user, system, admin, repo (`.codex/skills`, `.agents/skills` up to project root) — [S]
- [P6] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/features/src/lib.rs#L1423-L1427 — `code_mode` feature: Stage::UnderDevelopment, default_enabled false — [S]
- [P7] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/code-mode-runtime/src/runtime/callbacks.rs#L255-L270 — Code-mode `store`/`load` write in-memory `RuntimeState.stored_values` (no disk persistence found) — [S]
- [P8] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/exec_policy.rs#L764-L769 — Execpolicy `rules/*.rules` loaded per config layer (persisted command decisions) — [S]
- [P9] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/common.rs#L595 — `thread/fork` app-server method — [S]
- [P10] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/handlers/multi_agents/spawn.rs#L84-L95 — Subagent spawn passes `full_history_fork: args.fork_context` — [S]
- [P11] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/mcp_skill_dependencies.rs#L36-L40 — Skill MCP-dependency install prompt ("Install" / "Continue anyway"); feature default on at features/src/lib.rs:2235-2238 — [S]
- [P12] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/child_config.rs#L159-L193 — Child inherits parent's effective config, provider, model, developer instructions — [S]
- [P13] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/extension_config.rs#L50-L87 — Extension kinds Builtin / Platform / External(stdio, streamable_http) — [S]
- [P14] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/mod.rs#L37-L205 — Platform-extension registry with per-extension `default_enabled` (code_execution off) — [S]
- [P15] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server/custom_dispatch.rs#L33-L72 — ACP custom methods add/remove session extension, get tools, set tool permissions — [S]
- [P16] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/services.rs#L453-L481 — stdio/HTTP extensions stripped for providers that run their own tool loop — [S]
- [P17] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/recipe/mod.rs#L43-L88 — `Recipe` struct: instructions, prompt, extensions, parameters, response, sub_recipes, retry — [S]
- [P18] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L249-L320 — Recipe discovery: cwd, .goose/recipes, .agents/recipes, GOOSE_RECIPE_PATH, home/config dirs — [S]
- [P19] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/scheduler/full.rs#L102-L130 — Cron scheduler persisted to `<data_dir>/schedule.json` — [S]
- [P20] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose-cli/src/cli.rs#L919-L920 — `goose serve --enable-scheduler` flag (scheduler off unless set) — [S]
- [P21] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/code_execution.rs#L248-L250 — Code-mode JS tools (execute_javascript etc.); extension default off — [S]
- [P22] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/skills/mod.rs#L310-L375 — Skill discovery dirs incl. `.agents`, `.goose`, `.claude` (project and global) plus plugin dirs — [S]
- [P23] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/session/session_manager.rs#L601-L626 — Session export/import/copy — [S]
- [P24] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L531-L546 — `delegate` tool description: delegates know only instructions + source content; resume of failed/cancelled delegates — [S]
- [P25] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/plugins/mod.rs#L153-L260 — Plugins (git-cloned) bundle skills, hooks, MCP servers — [S]
- [P26] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server/fork_session.rs#L4-L40 — ACP fork-session handler (dispatched from acp/server/dispatch.rs) — [S]
- [P27] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/registry.py#L121-L176 — `discover_builtin_tools` imports self-registering tool modules — [S]
- [P28] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/registry.py#L840-L911 — `register()` validates schema dict; plugin needs `override=True` to shadow — [S]
- [P29] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/mcp_tool_transport.py#L141-L153 — MCP connection: stdio when no `url`, else HTTP — [S]
- [P30] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/skill_manager_tool.py#L791-L956 — `skill_manage` (create/edit/patch/delete/write_file) defined and registered in toolset `skills` — [S]
- [P31] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/code_execution_tool.py#L889-L899 — `execute_code` persistent per-session Python kernel; state lost on timeout/interrupt — [S]
- [P32] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/cron/scheduler.py#L2-L4 — Cron jobs are scheduled agent prompts — [S]
- [P33] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/skills_hub_install.py#L63-L181 — Skills-hub quarantine-then-install flow — [S]
- [P34] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool.py#L319-L335 — Child `AIAgent` built with `skip_context_files=True`, fresh iteration budget — [S]
- [P35] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/env_passthrough.py#L1-L5 — Skill-declared env vars opt names through the env blocklist — [S]
- [P36] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/prompt_builder.py#L1242-L1346 — `<available_skills>` index in system prompt (full content via skill_view) — [S]
- [P37] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/tool-definitions.ts#L160-L336 — Static client tool table (~30 tools incl. Skill, Workflow, CodeMode, Task) — [S]
- [P38] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/message.ts#L301-L316 — Request carries `client_tools` / `client_skills`; server calls back to client for execution — [S]
- [P39] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/cli/subcommands/mcp.ts#L976-L999 — `letta mcp` CLI merging Cloud-managed and local MCP servers — [S]
- [P40] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/mods/mod-engine.ts#L1428-L1480 — Mods loaded via dynamic `import()` in-process — [S]
- [P41] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/mods/README.md#L5-L9 — Mods documented as trusted local code, no sandbox — [D]
- [P42] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/script-tool-scope.ts#L209-L251 — Script scope (CodeMode/Monitor/Workflow) can call builtins (permission-checked) and MCP tools — [S]
- [P43] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/skills.ts#L139-L240 — Skill sources bundled / global / agent (MemFS) / project, later overriding by id — [S]
- [P44] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/workflow/journal.ts#L35-L82 — Workflow executions dir `~/.letta/workflows/executions/wf-<id>/` with script, args, journal — [S]
- [P45] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/workflow.ts#L324-L333 — Workflow re-run via `scriptPath` — [S]
- [P46] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/cron/cron-file.ts#L101-L120 — Cron store `~/.letta/crons.json` with lock dir — [S]
- [P47] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/memory-git.ts#L189-L193 — MemFS git remote `<base>/v1/git/<agent>/state.git` (API mode) — [S]
- [P48] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/mcp-scope.ts#L26-L44 — Subagent MCP scope resolved from top-level parent — [S]
- [P49] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/manager.ts#L165-L203 — Subagent CLI args: inherited allow/deny lists, `--tools` from definition, `--permission-mode unrestricted` — [S]
- [P50] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/README.md#L106-L108 — AgentFile (.af) export/import removed — [D]
- [P51] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/root.zig#L180-L230 — `Tool` vtable interface (compiled-in tools) — [S]
- [P52] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/root.zig#L357-L627 — `allTools()` fixed list, config-gated tools, MCP tools appended (611-622; init failure logged and skipped) — [S]
- [P53] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/mcp.zig#L152-L170 — MCP client uses only `tools/list` and `tools/call` — [S]
- [P54] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L3110-L3140 — Tool args must parse as JSON object; no validation against declared schema — [S]
- [P55] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/cron.zig#L918-L1010 — Cron execution of shell jobs and agent jobs (JobType shell/agent at 24-35) — [S]
- [P56] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/skills.zig#L12-L46 — Skill layout: instructions, requires_bins, requires_env, always — [S]
- [P57] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/prompt.zig#L861-L900 — Skills injected: full text if `always`, else XML summary to be read via file_read — [S]
- [P58] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/skills.zig#L2556-L2700 — Skill install from path / git / name; called from CLI at src/main.zig:1518,1528 — [S]
- [P59] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/skills.zig#L662-L700 — `checkRequirements` for declared bins/env — [S]
- [P60] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/skillforge.zig#L7-L21 — SkillForge pipeline config `enabled=false`; `forge()` has no external caller — [S]
- [P61] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/memory/lifecycle/snapshot.zig#L1-L6 — Memory snapshot export/hydrate (`snapshot_enabled` default false, config_types.zig:1507) — [S]
- [P62] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/agent-tools.assembly.ts#L97-L146 — `assembleOpenClawCodingTools` builds core + plugin + MCP tool list — [S]
- [P63] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tool-policy-pipeline.ts#L64-L126 — Layered tool-policy steps (profile, provider, global, agent, group, sender) — [S]
- [P64] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/plugins/registry.ts#L328-L343 — Plugin `registerTool` registration — [S]
- [P65] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/embedded-agent-runner/run/attempt-bundle-tools.ts#L143-L147 — Per-session MCP runtime, tools materialized, policy re-applied — [S]
- [P66] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/mcp/channel-server.ts#L38-L258 — `openclaw mcp serve` exposes channel conversation tools, not the agent toolset — [S]
- [P67] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/skills/loading/workspace-skill-sources.ts#L136-L183 — Layered skill roots (extraDirs, plugin, bundled, workshop, ~/.openclaw, ~/.agents, workspace) — [S]
- [P68] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/skill-workshop/src/tool-schema.ts#L6-L17 — `skill_workshop` actions create/patch/write_file/archive/restore/draft; plugin enabledByDefault (openclaw.plugin.json:6) — [S]
- [P69] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/cron/script-payload.ts#L3-L6 — Cron `script` payload limits: 300 s default (900 max), tool budget 50 (200 max) — [S]
- [P70] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/code-mode-runtime.ts#L69-L77 — `tools.codeMode` defaults to "auto" — [S]
- [P71] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/schema.help.runtime.ts#L165-L166 — Default Node `vm` executor "not a security sandbox"; quickjs alternative — [D]
- [P72] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/lobster/openclaw.plugin.json#L1-L16 — Lobster workflow plugin: no enabledByDefault; tool optional — [S]
- [P73] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/cli/plugins-cli.ts#L140-L172 — `plugins install`: ClawHub default; npm/git/path need `--force`; `--accept-capabilities` — [S]
- [P74] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/skills/loading/config.ts#L144-L194 — Skill `requires` gating (missing binary disables skill; not auto-installed) — [S]
- [P75] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/skills/loading/skill-paths.ts#L21-L31 — Per-agent workshop skills root (invisible to other agents) — [S]
- [P76] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/cli/program/register.backup.ts#L22-L28 — `openclaw backup create` archives whole state (config, credentials, sessions, workspaces) — [S]
- [P77] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool.ts#L344-L367 — Tool snapshot: hidden/denied dropped; codemode-default tools routed behind Code Mode — [S]
- [P78] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool.ts#L543-L545 — `codeModeAvailable` = `execute` not denied (Code Mode on by default) — [S]
- [P79] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/internal.ts#L209-L283 — Built-in plugin list incl. AutomationTools, subagent, skill, shell — [S]
- [P80] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/hooks.ts#L13-L30 — Hook domains aisdk/session/permission/shell/tool; only tool.execute.before can reject — [S]
- [P81] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/mcp.ts#L26-L59 — MCP local (command/cwd/environment) and remote (url, OAuth) server config — [S]
- [P82] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/automation.ts — Automation triggers at/every/cron/event; actions prompt/code/shell; target session or fresh subagent — [S]
- [P83] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/automation.ts#L305-L312 — `automations` config defaults to true — [S]
- [P84] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/automation/code.ts#L18-L23 — Automation code actions: 30 s timeout, 32 KiB output — [S]
- [P85] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L1-L44 — Feature flags (mcp_skills, home_memory, full_codemode…) off in release builds unless set — [S]
- [P86] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/config/discovery.ts#L80-L93 — Config dir candidates `.claude`, `.agents`, `.opencode`, global and project — [S]
- [P87] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/subagent.ts#L147-L170 — Child session created with parentID and fresh prompt "You are a subagent spawned by another session." — [S]
- [P88] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session.ts#L325-L328 — Children inherit metadata and permissions from parent session — [S]
- [P89] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session.ts#L357-L409 — Session fork with before/through boundary — [S]
- [P90] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/protocol/src/groups/session.ts#L229-L264 — Experimental session import/export with optional redaction — [S]
- [P91] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/settings-manager.ts#L87 — Default tools read, bash, edit, write — [S]
- [P92] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/extensions/types.ts#L1646-L1727 — Extension API: registerTool / registerCommand / registerFlag / event hooks — [S]
- [P93] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/extensions/index.ts#L7-L14 — Built-in extensions llama.cpp, codemode, tool-search, mcp (last three replaceable) — [S]
- [P94] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/extensions/loader.ts#L604-L609 — Extensions loaded in-process via jiti — [S]
- [P95] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/skills.ts#L164-L195 — Skill discovery ~/.pi/agent/skills, .pi/skills, .agents/skills — [S]
- [P96] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/extensions/codemode/index.ts#L34-L46 — Codemode tool registered `defaultActive: false` — [S]
- [P97] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/extensions/codemode/tool.ts#L20-L47 — Codemode `store()` writes appended as `codemode-store` session entries — [S]
- [P98] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/docs/packages.md#L7-L33 — Pi packages (npm/git/local) to user or project scope; project packages after trust — [D]
- [P99] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/session-manager.ts#L1695-L1745 — Session fork writes a new JSONL — [S]
- [P100] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/index.ts#L389-L396 — Example (not built-in) subagent spawns `pi --mode json -p --no-session` with task text only — [S]
- [P101] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/durable/src/codemode/codemode.ts#L10-L15 — [alt: pi-durable] replay-safe code mode via journal + deterministic re-execution — [S]
- [P102] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/tool/registry.py#L130-L189 — Process-global `register_tool` / `resolve_tool` registry — [S]
- [P103] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/agent/base.py#L132-L180 — Agent fields tools, mcp_config, filter_tools_regex, include_default_tools — [S]
- [P104] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/plugin/plugin.py#L37-L72 — Plugin bundles skills, hooks, MCP config, agents, commands — [S]
- [P105] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/conversation_service.py#L1123-L1150 — Server resume re-imports tool modules by stored qualnames — [S]
- [P106] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/skills/skill.py#L117-L161 — `SkillResources` scripts / references / assets — [S]
- [P107] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/skills/execute.py#L1-L31 — Inline !`cmd` in skills executed at render: full process privileges, 10 s, 50 KB cap — [S]
- [P108] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/workflow/definition.py#L25-L133 — Workflow tool: model-written `async def main(wf)`; "MVP executes generated Python in-process" — [S]
- [P109] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/workflow/impl.py#L344-L412 — Workflow AST checks block imports/dunder access (best-effort) — [S]
- [P110] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/context/agent_context.py#L87-L103 — `load_user_skills` and `load_public_skills` default False — [S]
- [P111] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/local_conversation.py#L965-L1050 — `fork()` deep-copies events, optional from_event_id, reset_metrics — [S]
- [P112] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/state.py#L600-L621 — Without cipher, secrets redacted on save and lost on restore (warning logged) — [S]
- [P113] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/config.py#L358-L365 — Server cipher from OH_SECRET_KEY, else secrets not persisted between restarts — [S]
- [P114] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/subagent/scope.py#L76-L92 — Sub-agent gets exactly parent's resolved MCP servers; own declarations dropped — [S]
- [P115] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/preset/default.py — Default preset (Terminal, FileEditor, TaskTracker, Browser); workflow tool not included — [S]
- [P116] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/definition/src/lib.rs#L30 — `TOOL_NAMES` fixed 7: read, write, edit, exec, wsexec, ask, quiet — [S]
- [P117] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/spore-run.js#L262-L263 — Tool defs filtered to definition's `tools:` grant — [S]
- [P118] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/tools/make-tools.js#L241 — Helper programs injected as env vars (SPORE_SPAWN, SPORE_RECALL, SPORE_SQL, SPORE_JOB…) — [S]
- [P119] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/plugins.js#L36 — Plugin MANIFEST_FIELDS (programs, env, contain, modules, sources, reference, precursors, services…) — [S]
- [P120] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/plugins.js#L550 — `preparePlugins` per turn (called from send.js) — [S]
- [P121] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/plugins/mcp/bin/mcp.js#L1-L27 — Optional MCP plugin (@rhizogrip/spore-plugin-mcp 0.1.0) is a CLI run inside the sandbox; results to files — [S]
- [P122] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/lib.rs#L885-L891 — Writable dirs data/, calls/, precursors/, home/ — [S]
- [P123] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/spore-run.js#L218-L219 — `schedules/` writable only when granted — [S]
- [P124] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/job.rs#L1-L4 — Detached bounded jobs launched by runner — [S]
- [P125] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/clone.js#L1-L60 — `cloneCapability`: precursors + granted enzymes + declared deps; transcript and data/memory excluded; CLONE_INCOMPLETE refusal — [S]
- [P126] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/library/verbs.js#L379-L383 — `define --from` calls cloneCapability — [S]
- [P127] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/fork.js — Separate fork path copies a conversation — [S]
- [P128] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/tool-kernel.js#L77 — Ungranted tool call refused with list of granted tools — [S]

### 2. Evidence and memory

- [E1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rollout/src/recorder.rs#L96-L100 — `thread/revert` creates a new immutable rollout file under the same thread id — [S]
- [E2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/state/src/sqlite.rs#L49-L54 — SQLite DB filenames (logs, goals, memories, queue, state) — [S]
- [E3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/state/src/runtime/logs_maintenance.rs#L11-L79 — 10-day log retention; `DELETE FROM logs WHERE ts < ?` — [S]
- [E4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/common.rs#L614-L619 — `thread/archive` / `thread/delete` methods mutate or remove history on request — [S]
- [E5] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/turn.rs#L1917-L1985 — auto-compaction chooses remote (V2) or local summarization — [S]
- [E6] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/compact.rs#L68-L69 — `COMPACT_USER_MESSAGE_MAX_TOKENS = 20_000` retained beside the summary — [S]
- [E7] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/ext/history-notes/src/extension.rs#L47-L60 — `history`/`notes` backend installed only with flag + OpenAI provider + Codex-backend auth — [S]
- [E8] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/ext/memories/src/tools/mod.rs#L23-L26 — memory tools list/read/search/ad_hoc_note — [S]
- [E9] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/features/src/lib.rs#L1579-L1583 — feature key `memories`, Stable, `default_enabled: false` — [S]
- [E10] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/memories/write/src/start.rs#L24-L37 — memory pipeline skipped for ephemeral, flag-off or non-root sessions — [S]
- [E11] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/memories/write/src/phase1_output.rs#L49-L54 — `redact_secrets` applied to phase-1 outputs — [S]
- [E12] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/memories/README.md — phase-2 consolidation agent, leases, retry backoff, git baseline (stale code path reference) — [D]
- [E13] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/types.rs#L236-L257 — `[history] persistence = save-all|none`, `max_bytes` for `history.jsonl` — [S]
- [E14] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/session/session_manager.rs#L38-L40 — `sessions.db`, schema version 18 — [S]
- [E15] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/session/session_manager.rs#L2268-L2280 — `replace_conversation` deletes and rewrites all messages in a transaction — [S]
- [E16] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine/ops_retry.rs#L55-L61 — recipe retry resets conversation to kickoff message — [S]
- [E17] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/large_response_handler.rs#L5-L80 — >200k-char tool output written to kept temp file and referenced by path — [S]
- [E18] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-context-management/src/lib.rs#L34 — compaction threshold 0.8 (token cap 225k at crates/goose/src/context_mgmt/mod.rs:29) — [S]
- [E19] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/compaction/layout.rs#L48-L105 — prior messages marked agent-invisible, summary inserted — [S]
- [E20] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/mod.rs#L85-L100 — `chatrecall` extension `default_enabled: false` — [S]
- [E21] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/session/chat_history_search.rs#L179 — search is SQL `LIKE` over JSON message text — [S]
- [E22] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose-mcp/src/memory/mod.rs#L118-L175 — bundled memory MCP server: local/global text-file storage — [S]
- [E23] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/sources.rs#L678-L1121 — host CRUD/export/import of skills, recipes, agents — [S]
- [E24] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_state.py#L198-L214 — per-profile `state.db` path — [S]
- [E25] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/persistence/sqlite/conversation/_store/messages.py#L1842-L1850 — rewind soft-deletes (`active=0`) — [S]
- [E26] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L2218-L2240 — `auto_prune: False`, `retention_days: 90`, `auto_archive: False` (comment claims CLI/cron startup too) — [S]
- [E27] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L668-L672 — in-place compaction soft-archives rows (`active=0, compacted=1`), still searchable — [S]
- [E28] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/session_search_tool.py#L1-L11 — `session_search`: FTS5 discovery/scroll/read, lineage-aware, no LLM — [S]
- [E29] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/memory_tool_store.py#L179-L258 — memory prompt snapshot frozen at load — [S]
- [E30] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/turn_context.py#L113-L137 — external memory prefetch injected as per-turn context — [S]
- [E31] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/curator.py#L3-L46 — curator invariants (archive not delete, pinned exempt) and defaults (7d interval, LLM consolidate off) — [S]
- [E32] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/curator.py#L916-L919 — LLM pass failure logged at debug and swallowed — [S]
- [E33] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/turn_finalizer.py#L643 — production call site spawning the background memory/skill review — [S]
- [E34] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L1265-L1272 — `write_approval: False`, MEMORY/USER char limits 2200/1375, `nudge_interval: 10` — [S]
- [E35] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/local/local-store.ts#L2950-L2964 — local transcript append (`appendFileSync`) — [S]
- [E36] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/local/local-store.ts#L2808-L2887 — full transcript rewrite on fork/legacy upgrade — [S]
- [E37] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/utils/transcript-paths.ts#L6-L12 — API-mode client transcript copy path — [S]
- [E38] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/overflow.ts#L62-L98 — overflow files deleted after 24h (called only at interactive startup, src/index.ts:846-850) — [S]
- [E39] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/backend.ts#L549-L555 — API-mode compaction request forwarded to server (algorithm server-side) — [S] client / [D] server
- [E40] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/local/compaction.ts#L29-L63 — local summarizer modes (all / sliding_window) — [S]
- [E41] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/local/transcript-search.ts#L280-L319 — in-tree BM25 (k1 1.2, b 0.75) over local transcripts — [S]
- [E42] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/prompts/recall_subagent_local.md#L13-L60 — recall subagent uses `letta messages search/list` — [S]
- [E43] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/memory-git.ts#L924-L975 — post-turn memory push with rebase retry and backup ref — [S]
- [E44] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/memory-conflict-repair.ts#L15-L29 — one repair attempt per conflict signature — [S]
- [E45] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/reflection-settings.ts#L1-L17 — reflection triggers; auto-reflection off on win32 unless env opt-in — [S]
- [E46] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/settings-manager.ts#L160 — default `reflectionStepCount: 25` — [S]
- [E47] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/cli/helpers/reflection-retry.ts#L1-L50 — in-memory retry backoff 60s → 30 min — [S]
- [E48] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/memory-constraints.ts#L11-L18 — memory constraints (depth, char limits, read-only files) — [S]
- [E49] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/headless.ts#L1361-L1362 — detached headless forces reflection `off` — [S]
- [E50] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L1314-L1323 — default memory backend `hybrid`, `auto_save = true` — [S]
- [E51] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/turn_persistence.zig#L18-L53 — per turn only user + final assistant + token total persisted — [S]
- [E52] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/session.zig#L1928-L1945 — content redacted before `persistTurn` — [S]
- [E53] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L1500-L1509 — hygiene on; archive 7d, purge 30d, conversation retention 30d — [S]
- [E54] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/memory/lifecycle/hygiene.zig#L57-L95 — `runIfDue` archive/purge (invoked at src/memory/root.zig:1263) — [S]
- [E55] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/compaction.zig#L83-L173 — `autoCompactHistory` replaces compacted slice with a summary — [S]
- [E56] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/compaction.zig#L193-L222 — `forceCompressHistory` keeps last messages, no summary — [S]
- [E57] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/session.zig#L134-L158 — restart reloads persisted user/assistant pairs, not the summary — [S]
- [E58] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/memory_loader.zig#L9-L21 — automatic memory injection, 4,000-byte / 5-entry cap — [S]
- [E59] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/root.zig#L505-L522 — memory store/recall/list/forget tools — [S]
- [E60] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/memory/lifecycle/summarizer.zig#L1-L23 — summarizer "never calls an LLM itself", `enabled=false`; only accessor src/memory/root.zig:769 has no caller — [S]
- [E61] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/state/openclaw-agent-schema.sql#L456-L507 — `transcript_events` table — [S]
- [E62] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/sessions/session-accessor.sqlite-transcript-rewrite.ts#L88-L110 — in-place `UPDATE transcript_events` (caller: tool-result truncation) — [S]
- [E63] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/sessions/store-maintenance.ts#L26-L34 — prune 30d, model-run 24h, 5,000 entries, enforce mode, 10 GiB budget — [S]
- [E64] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/trajectory/runtime-retention.sqlite.ts#L27-L29 — trajectory retention 14 days / 512 MiB — [S]
- [E65] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/sessions/session-manager-entries.ts#L57-L80 — persisted compaction entry; context = summary + entries from firstKeptEntryId — [S]
- [E66] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/openclaw-tools.ts#L653-L664 — `sessions_history` / `sessions_search` added without config gate — [S]
- [E67] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/sessions/tools/private-temp-file.ts#L16-L17 — "restart or cap eviction makes old notices unreadable" — [S]
- [E68] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/packages/memory-host-sdk/src/host/config-utils.ts#L101-L123 — `rememberAcrossConversations` defaults true for dmScope main — [S]
- [E69] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/docs/concepts/memory-search.md#L320-L322 — docs call session indexing opt-in (conflicts with E68) — [D]
- [E70] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/memory-core/src/flush-plan.ts#L13-L58 — pre-compaction flush trigger; append to `memory/YYYY-MM-DD.md` — [S]
- [E71] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/memory-host-sdk/dreaming.ts#L22-L42 — dreaming cron `0 3 * * *`, promotion thresholds, 25% max loss (enabled defaults true at :281-336) — [S]
- [E72] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/memory-core/src/dreaming-consolidation.ts#L21-L30 — LLM returns add/merge/supersede operations; host writes entries — [S]
- [E73] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/skill-workshop/src/config.ts#L24-L35 — skill-workshop autonomous mode default "auto" — [S]
- [E74] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/auto-reply/reply/memory-flush-outcome.ts#L55-L90 — flush exhausted after 3 consecutive failures — [S]
- [E75] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/cli/src/database-path.ts#L4-L13 — `<XDG data>/opencode.db`, `OPENCODE_DB` override — [S]
- [E76] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/bus.ts#L203-L204 — `persist` (durable event payloads) option; unset for CLI server — [S]
- [E77] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/server/src/workerd.ts#L99 — workerd sets `events: { persist: true }` — [S]
- [E78] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool-output.ts#L13-L16 — 2,000 lines / 50 KiB inline, rest saved to `tool-output/`, 7-day retention — [S]
- [E79] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/projector.ts#L1150-L1175 — revert commit deletes messages at/after boundary — [S]
- [E80] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/sdk/src/internal/host.ts#L51 — embedded SDK database defaults to `:memory:` — [S]
- [E81] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/compaction.ts#L275 — compaction defaults `auto: true, keep: 15_000, background: true` — [S]
- [E82] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/session-search.ts#L57 — session search/read gated on `sqlite_fts` — [S]
- [E83] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L6-L9 — flags on in local/dev builds, off in releases — [S]
- [E84] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/home-memory.ts#L36-L60 — maintenance prompt; `home_memory` flag + home-dir gate — [S]
- [E85] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/home-memory.ts#L84-L101 — hourly tick, daily threshold, state written before prompting — [S]
- [E86] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/session-manager.ts#L989-L998 — sessions as append-only JSONL trees — [S]
- [E87] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/session-manager.ts#L1166-L1200 — file created on first conversation entry, then `appendFileSync` — [S]
- [E88] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/session-manager.ts#L1136-L1146 — `_rewriteFile` used only for init/migration/branch — [S]
- [E89] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/tools/output-accumulator.ts#L32-L117 — bash full output to temp file (`full_output_path`) — [S]
- [E90] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/compaction/compaction.ts#L126-L129 — compaction defaults: reserve 16384, keepRecent 20000 — [S]
- [E91] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/compaction/compaction.ts#L52-L78 — `CompactionDetails{readFiles, modifiedFiles}` accumulated across compactions — [S]
- [E92] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/resource-loader.ts#L215 — context-file candidates AGENTS.override.md / AGENTS.md / CLAUDE.md — [S]
- [E93] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/agent-session.ts#L3895-L3917 — summarization retry callbacks for compaction/branch summary — [S]
- [E94] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/docs/security.md — sessions "can contain … credentials" — [D]
- [E95] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/state.py#L682-L692 — no `persistence_dir` → `InMemoryFileStore` with warning — [S]
- [E96] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/event_store.py#L315-L380 — locked per-event append; duplicate ids rejected — [S]
- [E97] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/conversation.py#L85 — factory `delete_on_close: bool = True` (DELETE sent at impl/remote_conversation.py:2087-2097; direct constructor default False at :814) — [S]
- [E98] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-workspace/openhands/workspace/docker/workspace.py#L241-L250 — container run with `--rm` (volumes default empty at :97-100) — [S]
- [E99] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/config.py#L437-L466 — optional retention / disk budget, default unset — [S]
- [E100] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/agent/base.py#L288-L290 — `Agent.condenser` default None — [S]
- [E101] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/preset/default.py#L103-L104 — default preset wires the default condenser — [S]
- [E102] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/event/condenser.py#L11-L37 — `Condensation` event (forgotten ids + summary) — [S]
- [E103] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/context/prompts/sections/static.py#L115-L175 — prompt guidance: find prior conversations; memory upkeep rules — [D] (prompt only)
- [E104] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/experimental_features.py#L79-L87 — `conversation_mentions` experimental feature (default off) — [S]
- [E105] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/context/agent_context.py#L137-L152 — `load_memory` default False — [S]
- [E106] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/context/memory.py#L24 — `MEMORY_CHAR_BUDGET = 6000` (prompt block marked unverified at context/prompts/sections/dynamic.py:80-98) — [S]
- [E107] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/state.rs#L130-L170 — `t_transcript`, `t_events`, `t_calls` schema — [S]
- [E108] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/state.rs#L3019-L3075 — `prune_trail` drops call rows/dirs, not transcript (invoked at rust/runner/src/main.rs:289-292 when `retain` set) — [S]
- [E109] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/isolation/sandbox.js#L79-L100 — workspace read, write only beneath write dir (Landlock ruleset) — [S]
- [E110] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/state.rs#L2884-L2928 — host-side `replace_turns` / `replace_transcript` — [S]
- [E111] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/cairn/src/cairn.js#L1-L50 — optional in-tree hash-chained shared record — [S]
- [E112] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/resilience/compaction.js#L27-L86 — history bound min(256k, half window); failure returns uncompacted history + event — [S]
- [E113] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/resilience/context-guard.js#L1-L40 — mid-loop guard stubs old tool results, "re-read files if needed" — [S]
- [E114] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/spore-run.js#L376-L406 — push recall before the loop; failure non-fatal (`recall {failed}`) — [S]
- [E115] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/sporangia/default/spore.cmk#L10-L12 — default definition `memory: bm25`, `push: 5`, `pull: 20` — [S]
- [E116] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/memory/store.js#L1-L24 — store indexes `data/` markdown; "the agent writes nothing here" — [S]
- [E117] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/dream.js#L1-L50 — dream scheduling (runner `--dream` path at rust/runner/src/main.rs:406-424 under workspace lock) — [S]
- [E118] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/sporangia/perennial/spore.cmk — note-correction rule is a prompt instruction — [D]

### 3. Specialist collaboration

- [C1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/config_toml.rs#L805-L856 — `AgentsToml` (enabled, max threads, max_depth, default_subagent_model, roles) and `AgentRoleToml` schema — [S]
- [C2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/role.rs#L33-L125 — Role overrides; features can be overridden only to `false` (shell, apps, plugins, memory, request-permissions); skills only disabled — [S]
- [C3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/role.rs#L319-L360 — Built-in roles `default`, `explorer`, `worker` — [S]
- [C4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/child_config.rs#L159-L193 — Child inherits parent effective config, provider, model, developer instructions, token-budget config — [S]
- [C5] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/child_config.rs#L216-L239 — `apply_spawn_agent_runtime_overrides` copies parent turn's approval policy, reviewer, cwd, permission profile — [S]
- [C6] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/features/src/lib.rs#L1785-L1794 — `multi_agent` (v1) Deprecated stage but default_enabled true; `multi_agent_v2` Stable, default off — [S]
- [C7] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/spec_plan.rs#L35-L51 — v1 handlers (spawn/send_input/wait/close/resume) and v2 handlers (spawn/send_message/followup/wait/list/interrupt) — [S]
- [C8] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rollout/src/recorder.rs#L90-L110 — Rollout creation carries `parent_thread_id`, `forked_from_id` — [S]
- [C9] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/handlers/multi_agents/resume_agent.rs#L53 — `resume_agent` re-applies the depth limit — [S]
- [C10] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/control/mailbox.rs#L1-L2 — v2 mailbox retains queue-only mail while sessions are unloaded (module header only) — [S]
- [C11] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/config/mod.rs#L284-L294 — Defaults: v1 max threads 6, v2 4 per session, v2 wait 30 s (10 s-1 h), max depth 1 — [S]
- [C12] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/handlers/multi_agents/spawn.rs#L73-L80 — Spawn-time depth check; error "Agent depth limit reached. Solve the task yourself." — [S]
- [C13] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/spec_plan.rs#L732-L744 — Collaboration tools hidden once depth limit reached — [S]
- [C14] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/agent/control/legacy.rs#L110-L125 — `shutdown_agent_tree` closes live descendants — [S]
- [C15] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/config_toml.rs#L812-L816 — `max_depth` doc comment: "Ignored by V2" — [S]
- [C16] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/features/src/lib.rs#L1833-L1843 — `agent_message_board` features UnderDevelopment, off by default — [S]
- [C17] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L476-L547 — `delegate` schema: instructions/source/extensions/provider/model/temperature/max_turns/context/working_dir/resume — [S]
- [C18] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L411-L450 — Child session type SubAgent, linked to parent; `goose_mode` copied from parent (falls back to Auto if no parent id) — [S]
- [C19] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L1240-L1272 — Extensions: recipe set, else parent's enabled set, then optional name filter — [S]
- [C20] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L1303-L1439 — Provider/model/max_turns precedence (param, recipe, GOOSE_SUBAGENT_*, parent) — [S]
- [C21] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L88-L137 — Agent `.md` contributes name/description/model/body only; no tool or permission frontmatter — [S]
- [C22] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L1512-L1545 — `working_dir` must resolve within parent working dir (cwd choice, not an fs boundary) — [S]
- [C23] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L887-L926 — `delegate(resume=<id>)` checks type and parent ownership, appends a user message — [S]
- [C24] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/subagent.rs#L63-L76 — `pending_subagents` scans persisted parent conversation for undelivered delegations — [S]
- [C25] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/subagent_handler.rs#L120-L135 — Child ToolConfirmation/Elicitation requests forwarded to parent client (ID remap) — [S]
- [C26] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L873-L878 — "Delegated tasks cannot spawn further delegations" — [S]
- [C27] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine/ops_subagent.rs#L104-L116 — Runner ignores delegations requested from SubAgent sessions — [S]
- [C28] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine_builder.rs#L206-L212 — `GOOSE_MAX_CONCURRENT_SUBAGENTS` default 5 — [S]
- [C29] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/subagent.rs#L214-L250 — Parent cancel token passed to children; cancelled children recorded — [S]
- [C30] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/summon.rs#L541-L546 — Tool description: "Delegates cannot coordinate. Same-file work = conflicts." (prompt-level) — [S]
- [C31] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/subagent_handler.rs#L188-L223 — Child session released and SessionEnd hook fired when run ends or task dropped — [S]
- [C32] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool.py#L319-L335 — Child AIAgent built with platform="subagent", no context files, no clarify, `iteration_budget=None` (fresh) — [S]
- [C33] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_toolsets.py#L14-L23 — Blocked child tools: delegate_task, clarify, memory, send_message, cronjob_manage, desktop_project — [S]
- [C34] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_toolsets.py#L57-L75 — Delegation/kanban toolsets stripped; orchestrator role gets delegate_task back — [S]
- [C35] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_config.py#L31-L55 — Child worker approval callback: auto-deny default, auto-approve if `subagent_auto_approve`; comment says gateway sessions use per-session queue — [S]
- [C36] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L1320-L1345 — Delegation defaults: 10 concurrent, max_spawn_depth 1 (no ceiling), oneshot 2, auto_approve false, resumable 48 h/32, auto_resume false — [S]
- [C37] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_routes.py#L33-L39 — Profile routes run a child as another Hermes profile — [S]
- [C38] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_continue.py#L1-L11 — `action='continue'` rebuilds a finished child from its saved transcript — [S]
- [C39] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_resumable.py#L1-L11 — Durable resumable-subagent rows — [S]
- [C40] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/async_delegation.py#L1-L8 — Background delegation results return as a later turn via completion queue — [S]
- [C41] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_dispatch.py#L140-L144 — Background units ignore a parent turn interrupt — [S]
- [C42] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_dispatch.py#L151-L220 — Batch thread pool; on interrupt children marked interrupted, `cancel_futures` — [S]
- [C43] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_config.py#L18-L28 — `MAX_DEPTH = 1`, 10 concurrent children, no default wall-clock timeout — [S]
- [C44] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool.py#L651-L658 — Depth enforcement; message: "no hard ceiling, but each level multiplies API cost" — [S]
- [C45] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_child_run.py#L144-L161 — Parent interrupt fans out to children — [S]
- [C46] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/bot_mode_dm.py#L40-L47 — Bot-to-bot `message_agent` (separate opt-in surface, not delegation mailbox) — [S]
- [C47] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool_config.py#L162-L166 — `worktree_isolation` False by default — [S]
- [C48] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/index.ts#L66-L133 — Subagent frontmatter (name, description, tools, model, skills, fork, launchProfile) — [S]
- [C49] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/manager.ts#L165-L210 — Child CLI args: `--permission-mode unrestricted`; allow list = parent + session + definition; parent disallowed tools passed — [S]
- [C50] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/sandbox.ts#L48-L114 — Memory-subagent sandbox wrap; no backend = warn and launch unconfined (66-70) — [S]
- [C51] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/codex-app-server.ts#L715-L719 — External codex child started with `approvalPolicy: "never"`, `dangerFullAccess` — [S]
- [C52] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/manager.ts#L127-L136 — Relaunch child on an existing conversation for follow-ups — [S]
- [C53] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagent-state.ts#L24-L60 — Live subagent state in memory — [S]
- [C54] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/api/subagents.ts#L49-L51 — `/v1/subagents` records gated to Letta Cloud hostname — [S]
- [C55] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/task.ts#L958-L979 — Task runs in background, completion via queued `<task-notification>` — [S]
- [C56] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/process_manager.ts#L134-L143 — Per-process caps: 32 running tasks, 32 processes; completed entries kept 5 min — [S]
- [C57] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/subagent-depth.ts#L6-L16 — `MAX_SUBAGENT_DEPTH = 2` — [S]
- [C58] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/subagent-tool-policy.ts#L35-L43 — Task/Agent tool removed at depth limit — [S]
- [C59] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/task-stop.ts#L34-L211 — Cancellation (SIGINT then SIGKILL to process group, or server run cancel) — [S]
- [C60] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/api/conversation-enqueue.ts#L85-L130 — Agent-to-agent message via server enqueue endpoint — [S]
- [C61] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/api/agent-message.ts#L123-L131 — Only client-side check: no messaging own conversation; authorization is server-side — [S]
- [C62] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/workflow/workflow-engine.ts#L18-L22 — Workflow caps: 16 concurrent, 1000 agents/decisions/tool calls — [S]
- [C63] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/ephemeral-subagent.ts#L11-L29 — API mode: fresh child uses ephemeral server conversation by default — [S]
- [C64] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L1874-L1889 — `NamedAgentConfig`: provider, model, prompt, temperature, key, workspace, max_depth; no tools/permissions — [S]
- [C65] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/root.zig#L679-L712 — `subagentTools`: fixed reduced set; ShellTool built without `sandbox_backend` — [S]
- [C66] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/root.zig#L405-L416 — Main `allTools` sets `sandbox_backend` when sandbox enabled — [S]
- [C67] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/subagent_runner.zig#L54-L170 — Subagent policy copied from global autonomy; new Agent per task, single turn — [S]
- [C68] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/subagent.zig#L22-L41 — `TaskState` in memory only — [S]
- [C69] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/subagent.zig#L51-L54 — Defaults: 15 iterations, 4 concurrent — [S]
- [C70] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/subagent.zig#L220-L226 — Spawn over cap fails `TooManyConcurrentSubagents` (no queue) — [S]
- [C71] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/delegate.zig#L107-L140 — `delegate` = one tool-less `chatWithSystem` call — [S]
- [C72] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/delegate.zig#L83-L98 — Delegate depth check (max_depth) — [S]
- [C73] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/root.zig#L376-L377 — `delegate_depth` only defaulted to 0 — [S]
- [C74] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/commands.zig#L4352-L4373 — "running tasks cannot be interrupted in this runtime" — [S]
- [C75] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/subagent.zig#L329-L380 — `completeTask` publishes result to bus — [S]
- [C76] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tools/sessions-spawn-tool.schema.ts#L30-L175 — `sessions_spawn` params (task, agentId, model, mode, sandbox, context, outputSchema…); no tools/prompt param — [S]
- [C77] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/zod-schema.agent-entry-base.ts#L90-L145 — `agents.entries` fields: model, skills, subagents{allowAgents,model,...}, runtime, tools, sandbox — [S]
- [C78] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/spawn/subagent-target-policy.ts#L29-L72 — Without `allowAgents` a requester may spawn only its own agent id; `"*"` any — [S]
- [C79] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/agent-tools.policy.ts#L63-L92 — Subagent deny lists: always (gateway, message, sessions_send, automations…) and leaf (sessions_spawn, history…) — [S]
- [C80] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/spawn/subagent-capabilities.ts#L143-L162 — Orchestrator while depth < maxSpawnDepth, else leaf — [S]
- [C81] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tools/sessions-spawn-visible.ts#L274-L289 — Sandboxed requester cannot spawn unsandboxed child; `sandbox="require"` needs sandboxed target — [S]
- [C82] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/spawn-plan.ts#L49-L57 — Mode defaults to "run"; `thread:true` implies "session" — [S]
- [C83] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/registry/subagent-registry-restore.ts#L1-L30 — "a restarted process never reconstructs child execution" — [S]
- [C84] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/registry/subagent-registry-sweep-settle.ts#L140-L194 — Stale running rows settled with "Gateway stopped" error — [S]
- [C85] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/channels/thread-bindings-policy.ts#L127-L146 — Thread bindings default on, spawnSessions true, context "fork" — [S]
- [C86] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/agent-limits.ts#L20-L30 — Defaults: concurrent 8, children 5, max spawn depth 5 — [S]
- [C87] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/child-admission.ts#L43-L109 — Pre-launch admission plus pending-slot reservation — [S]
- [C88] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/embedded-agent-runner/lanes.ts#L22-L35 — Per-parent lane `subagent:<parent>` — [S]
- [C89] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tools/subagents-tool.ts#L61-L74 — `subagents` tool: list, wait (0-60 s), cancel within caller's tree — [S]
- [C90] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/cancel-descendants.ts#L16 — Cascade cancel of descendants (from sessions.abort) — [S]
- [C91] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tools/sessions-send-tool.delivery.ts#L95-L132 — Notify delivery reports `durability:"process"` — [S]
- [C92] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/spawn/acp-spawn.ts#L317-L334 — ACP spawn admission enabled only with subagent envelope or restricted sender — [S]
- [C93] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tools/sessions-spawn-acp-availability.ts#L8-L14 — ACP spawn unavailable from sandboxed sessions — [S]
- [C94] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/announce/subagent-announce-delivery-retry.ts#L6-L18 — Announce timeout default 120,000 ms — [S]
- [C95] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/agent.ts#L21-L63 — Agent Info fields and default permission rules — [S]
- [C96] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/agent.ts#L56-L94 — Built-ins: general denies question/subagent; explore deny-all then allow shell/grep/read… — [S]
- [C97] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session.ts#L325-L328 — Children inherit parent session `metadata` and `permissions` — [S]
- [C98] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/plan.ts#L11-L35 — `plan` denies edit (except plan dir); "do not ask a subagent" is prompt text only — [S]
- [C99] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/subagent.ts#L108-L137 — Continue existing child by sessionID; must be child of caller — [S]
- [C100] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/subagent-job.ts#L14-L38 — Job id = child session; only explicit cancel releases claim, shutdown leaves child resumable — [S]
- [C101] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/execution/restart.ts#L31-L71 — Boot-time continuation notice, max 10 attempts, at-least-once — [S]
- [C102] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/subagent-depth.ts#L1-L21 — `experimental.subagent_depth ?? 1` — [S]
- [C103] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/subagent.ts#L6-L15 — Background-only subagent semantics — [S]
- [C104] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/session-interrupt.ts#L17-L29 — Recursive cancel tool, registered only with `full_codemode` flag — [S]
- [C105] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session.ts#L420-L431 — Removing a session cancels its jobs and removes children — [S]
- [C106] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/codemode/agents.ts#L121-L126 — Code Mode agent() caps 16 concurrent / 100 total (flagged) — [S]
- [C107] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/session-inbox.ts#L11-L15 — Session inbox delivery `steer` or `queue` — [S]
- [C108] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L1-L44 — Feature flags (incl. full_codemode, codemode_agents) off in release builds — [S]
- [C109] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/agents.ts#L88-L98 — Example subagent frontmatter (tools, model) — [S]
- [C110] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/index.ts#L385-L397 — Child `pi --mode json -p --no-session` with `--model`/`--tools` — [S]
- [C111] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/index.ts#L496-L503 — `spawn` without `env` option: child inherits parent environment — [S]
- [C112] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/index.ts#L38-L39 — `MAX_PARALLEL_TASKS = 8`, `MAX_CONCURRENCY = 4` — [S]
- [C113] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/index.ts#L442-L493 — Abort: SIGTERM then SIGKILL — [S]
- [C114] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/agent-session.ts#L2242-L2250 — Core steer/follow-up queues — [S]
- [C115] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/cli/args.ts#L155-L160 — Parent `-c`/`--resume` — [S]
- [C116] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/durable/src/harness/agent.ts#L60-L66 — pi-durable default restart limit 5 — [S]
- [C117] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/durable/src/signals.ts#L1-L27 — pi-durable typed signals between tasks — [S]
- [C118] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p3/plugins/harness/subagents.ts#L6-L7 — p3 app ships a main-scoped subagent tool (outside core) — [S]
- [C119] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/subagent/README.md#L60-L66 — Project-local agents need opt-in plus confirmation — [D]
- [C120] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/subagent/schema.py#L202-L290 — `AgentDefinition`: tools, model, prompt, skills, permission_mode, caps, hooks, condenser — [S]
- [C121] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/subagent/schema.py#L126-L137 — `permission_mode` values incl. `never_confirm`; None = inherit — [S]
- [C122] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/subagent/scope.py#L33-L129 — `SubAgentScope` narrows tool visibility; MCP inherited from parent — [S]
- [C123] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L486-L500 — Parent confirmation policy applied when definition's mode is None, else definition's — [S]
- [C124] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L210-L225 — Resume looks up in-memory `_tasks`; child gets parent secret sources — [S]
- [C125] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L136-L147 — Child persistence under parent's `subagents/` or a temp dir — [S]
- [C126] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L512-L528 — Temp dir removed on close when parent does not persist — [S]
- [C127] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/preset/subagents/code_explorer.md#L1-L30 — "Never modify files" is prompt text; terminal still writable — [S]
- [C128] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/impl.py#L26-L66 — `task` tool executes synchronously (parent blocks) — [S]
- [C129] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/workflow/definition.py#L35-L43 — Workflow `max_concurrency` default 8, max 64 — [S]
- [C130] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/delegate/impl.py#L165-L170 — Legacy delegate tool `max_children` 5 (deprecated) — [S]
- [C131] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/projects_router.py#L14-L22 — Projects scoping "a guard rail…not a security boundary" — [S]
- [C132] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L412-L463 — Non-FINISHED child reported as error with partial output — [S]
- [C133] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/project_wake.py#L1-L22 — [opt] coordinator wake-up with restart reconciliation — [S]
- [C134] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/preset/default.py — `enable_sub_agents=False` default in `get_default_tools` — [S]
- [C135] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/definition/src/lib.rs#L32-L79 — Precursor fields (tools, model alias, limits, on-wrap, reads, check, enzymes) — [S]
- [C136] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/definition/src/lib.rs#L1231-L1265 — Unknown precursor fields are errors — [S]
- [C137] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/model.rs#L812-L815 — Broker refuses models not named by the definition — [S]
- [C138] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/bin/spawn-worker.js#L75-L99 — Cell runs `runSpore` with precursor tools, limits, check, `sandbox: true` — [S]
- [C139] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/source.rs#L16-L20 — "The tree is one trust unit"; a cell's view narrows, it is not a boundary — [S]
- [C140] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/spawn.rs#L38-L80 — `--keep` / `--resume` / `--detach` semantics — [S]
- [C141] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/cells.rs#L322-L330 — `CELL_CAP` refusal — [S]
- [C142] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/definition/src/lib.rs#L84 — `LIVING_CELLS = 3` — [S]
- [C143] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L682-L688 — Turn keys/sockets stopped at turn end (detached cells lose access) — [S]
- [C144] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/spawn.rs#L249-L262 — Cell cannot spawn (`SPORE_CELL`); `--standalone` refused inside a turn — [S]
- [C145] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/spawn.rs#L630-L635 — `SPORE_CELL` exported to everything the cell runs — [S]
- [C146] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/loop.js#L106-L109 — Loop cost includes `ledger.children` (tree-wide) — [S]
- [C147] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/model.rs#L222-L235 — Broker refuses calls once tree spend reaches limit (402) — [S]
- [C148] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/owners.rs#L47-L69 — Owner-token sweep; doc admits env-clearing escapee is missed without per-turn cgroup — [S]
- [C149] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/bin/fanout.js#L22-L36 — `fanout` default width 8, retry of unfinished parts — [S]

### 4. Execution controls

- [X1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/protocol/src/config_types.rs#L116-L126 — `SandboxMode` default `ReadOnly` — [S]
- [X2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/config_toml.rs#L904-L920 — trusted/untrusted project resolves to `WorkspaceWrite` when no mode set — [S]
- [X3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/protocol/src/permissions.rs#L610-L617 — read-only profile grants read on filesystem root — [S]
- [X4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/linux-sandbox/src/seccomp.rs#L238-L277 — restricted mode denies connect/bind/io_uring; only AF_UNIX sockets — [S]
- [X5] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rmcp-client/src/stdio_server_launcher.rs#L943 — MCP stdio servers launched with `sandbox: None` — [S]
- [X6] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/orchestrator.rs#L402-L435 — retry without sandbox after denial only if escalation and approval policy permit — [S]
- [X7] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/protocol/src/shell_environment.rs#L112-L153 — env inherit All/Core/None then default excludes *KEY*/*SECRET*/*TOKEN* (case-insensitive) — [S]
- [X8] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/protocol/src/config_types.rs#L219-L230 — `ShellEnvironmentPolicyInherit` default `All` — [S]
- [X9] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rmcp-client/src/utils.rs#L16-L58 — MCP stdio env allowlist `DEFAULT_ENV_VARS` — [S]
- [X10] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/types.rs#L152-L162 — auth credential store default `File` (auth.json); Keyring/Auto/Ephemeral optional — [S]
- [X11] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/secrets/src/sanitizer.rs#L4-L20 — regex redaction patterns (used for memories and command display only) — [S]
- [X12] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/state/src/runtime/goals.rs#L290-L300 — goal status set to BudgetLimited when tokens_used >= token_budget — [S]
- [X13] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/ext/goal/src/extension.rs#L539-L549 — BudgetLimited injects steering message (soft) — [S]
- [X14] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/rollout_budget.rs#L17-L40 — tree-shared work gate consulted before new work; in-flight work still billed — [S]
- [X15] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/features/src/lib.rs#L2415-L2437 — `goals` Stable default on; `rollout_budget` UnderDevelopment default off — [S]
- [X16] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/config/mod.rs#L3131-L3197 — RolloutBudgetConfig validation (missing/non-positive limit errors; weighted token units) — [S]
- [X17] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server/src/turn_cost_worker.rs#L1-L32 — turn cost polled from backend every 150 s (API-key users) — [S]
- [X18] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/config/base.rs#L1330-L1338 — GOOSE_MODE unset resolves to Auto — [S]
- [X19] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/permission/permission_inspector.rs#L155-L190 — Auto returns Allow before user permission rules; Approve/SmartApprove consult them — [S]
- [X20] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/developer/shell.rs#L575-L625 — shell spawned with inherited env, only AGENT/GOOSE_TERMINAL/AGENT_SESSION_ID added — [S]
- [X21] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/platform_extensions/developer/edit.rs#L178-L189 — file edit accepts any absolute path — [S]
- [X22] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/mcp/stdio.rs#L24-L57 — [opt --container] stdio extensions via docker exec; no env_clear — [S]
- [X23] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/services.rs#L384-L403 — platform extensions (incl. developer) excluded from container path, run in-process — [S]
- [X24] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/hooks/mod.rs#L683-L790 — PreToolUse hooks can block; fail open unless on_failure: block — [S]
- [X25] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/documentation/blog/2026-02-23-goose-v1-25-0/index.md#L22 — macOS seatbelt sandbox removed; server process not OS-sandboxed — [D]
- [X26] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/config/base.rs#L84-L93 — secret precedence env, then keyring, then secrets.yaml — [S]
- [X27] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/extension.rs#L88-L166 — DISALLOWED_KEYS filters configured extension env only — [S]
- [X28] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/providers/utils.rs#L62-L120 — request logs hold full payloads, 0600, 10 files, no redaction — [S]
- [X29] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/max_turns.rs#L16-L77 — MaxTurns: ResourceExhausted once assistant turn count >= max_turns; checked after turn — [S]
- [X30] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/config/base.rs#L1373-L1375 — GOOSE_MAX_TURNS default 1000 — [S]
- [X31] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine/usage.rs#L34-L71 — per-call usage enriched with cost and recorded (reporting) — [S]
- [X32] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/providers/canonical_cost.rs#L1-L22 — price precedence provider, user config, bundled registry — [S]
- [X33] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L284-L286 — terminal backend default `local` — [S]
- [X34] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L1611-L1640 — approvals defaults: mode smart, timeout 300, cron/single-query/unattended deny — [S]
- [X35] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/approval.py#L1310-L1334 — hardline floors and user deny list evaluated before yolo — [S]
- [X36] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/approval.py#L1428-L1438 — non-CLI/gateway/ask context with no matching unattended rule is allowed — [S]
- [X37] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/file_safety.py#L268-L296 — file-tool write deny list (~/.ssh, .aws, .gnupg, Hermes .env, /etc/shadow...) — [S]
- [X38] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/environments/docker.py#L318-L330 — [opt docker] cap-drop ALL with selective add-back — [S]
- [X39] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L355-L360 — [opt docker] docker_network True by default — [S]
- [X40] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/environments/local_env_policy.py#L28-L67 — static provider/messaging/cloud env blocklist for local subprocesses — [S]
- [X41] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/environments/local.py#L329-L357 — blocklist applied when spawning local subprocesses — [S]
- [X42] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/mcp_tool_config.py#L147-L244 — MCP stdio env allowlist — [S]
- [X43] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/redact.py#L69-L75 — redact_secrets on by default — [S]
- [X44] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L1716-L1720 — security.redact_secrets True — [S]
- [X45] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/run_agent.py#L242 — max_iterations default sys.maxsize (inline comment says shared with subagents; code below contradicts) — [S]
- [X46] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegate_tool.py#L330-L336 — child gets iteration_budget=None (fresh budget per subagent) — [S]
- [X47] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L1308-L1311 — per-subagent max_iterations 250, independent of parent — [S]
- [X48] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/usage_pricing.py#L287-L335 — bundled official-docs price snapshot (plus models.dev) for post-call estimates — [S]
- [X49] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/permissions/mode.ts#L7 — DEFAULT_PERMISSION_MODE = unrestricted — [S]
- [X50] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/permissions/mode.ts#L70-L76 — unrestricted mode returns allow — [S]
- [X51] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/permissions/checker.ts#L210-L420 — checker order: sandbox guard, cross-agent guard, deny, alwaysAsk, mode, allow — [S]
- [X52] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/sandbox/availability.ts#L42-L54 — memory-subagent sandbox on by default; main-shell cross-agent sandbox only with LETTA_FS_SANDBOX=1 — [S]
- [X53] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/sandbox/bwrap.ts#L5-L33 — bwrap args: bind/ro-bind root, tmpfs denies, no --unshare-net — [S]
- [X54] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/subagents/sandbox.ts#L64-L70 — no backend: warn and launch memory subagent unconfined — [S]
- [X55] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/shell-sandbox.ts#L24-L61 — workspace sandbox only when app-server supplies workspaceSandbox; throws without backend — [S]
- [X56] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/impl/shell-env.ts#L300-L314 — shell env copies process env and injects LETTA_API_KEY session token — [S]
- [X57] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/runtime-execution-settings.ts#L59-L86 — runtime env strips only parent/role/depth/transcript vars — [S]
- [X58] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/secret-substitution.ts#L140-L255 — exact-match redaction of Letta key and vault values (8+ chars) — [S]
- [X59] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/utils/secrets.ts#L41-L69 — keychain only via Bun.secrets — [S]
- [X60] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/workflow/workflow-engine.ts#L148-L203 — workflow maxCostUsd: charge after usage, abort at limit, stop on unknown cost — [S]
- [X61] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/usage/cost.ts#L1-L122 — client-side pi-ai catalog pricing; local providers 0, unknown null — [S]
- [X62] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/headless.ts#L810-L837 — --max-turns opt-in max_steps stop — [S]
- [X63] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/policy.zig#L90-L106 — defaults: supervised, workspace_only, allowlist, 20 actions/hour, block medium/high risk — [S]
- [X64] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/policy.zig#L202-L285 — isCommandAllowed allowlist and risk checks — [S]
- [X65] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/shell.zig#L184-L205 — policy gate in shell tool; approval-required calls fail — [S]
- [X66] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/detect.zig#L85-L114 — auto sandbox order landlock (stub), firejail, bwrap, docker, noop — [S]
- [X67] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/landlock.zig#L36-L43 — landlock isAvailable returns false (no rulesets installed) — [S]
- [X68] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/bubblewrap.zig#L29-L59 — bwrap profile: ro system dirs, rw tmp/workspace, --unshare-all — [S]
- [X69] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/mcp.zig#L115-L137 — MCP stdio spawn: env inherit list plus overrides, no sandbox wrapper — [S]
- [X70] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/tools/shell.zig#L26-L55 — shell SAFE_ENV_VARS allowlist (env cleared) — [S]
- [X71] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/secrets.zig#L1-L50 — ChaCha20-Poly1305 config secret encryption, key file — [S]
- [X72] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L3241 — scrubToolOutput before results reach LLM — [S]
- [X73] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L2176 — max_tool_iterations loop bound — [S]
- [X74] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L3089-L3108 — read_only blocks tools; max_actions_per_hour checked per call — [S]
- [X75] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/cost.zig#L163 — checkBudget defined; only callers are tests (:431,:442) — [S]
- [X76] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L1782-L1788 — CostConfig enabled=false, $10 daily/$100 monthly — [S]
- [X77] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/cost.zig#L55-L77 — hard-coded 8-model pricing table with fallback rate — [S]
- [X78] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/sandbox/config.ts#L218-L221 — sandbox mode default off, workspaceAccess none — [S]
- [X79] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/sandbox/config.ts#L96-L106 — [opt docker] readOnlyRoot true, network none, capDrop ALL, pidsLimit 1024 — [S]
- [X80] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/infra/exec-approvals-config.ts#L94-L96 — exec DEFAULT_SECURITY full, DEFAULT_ASK off, ask fallback deny — [S]
- [X81] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/core-coding-tools.ts#L278-L296 — workspace root guard only under tools.fs.workspaceOnly or session policy — [S]
- [X82] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/agent-tools.before-tool-call.policy.ts#L247-L268 — before_tool_call hooks can block or require approval (fail-closed) — [S]
- [X83] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/tools/sessions-spawn-visible.ts#L274-L289 — sandboxed parent cannot spawn unsandboxed child — [S]
- [X84] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/docs/gateway/security/trust-model.md#L78-L79 — approvals described as operator guardrails, not hostile multi-tenant isolation — [D]
- [X85] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/infra/host-env-security.ts#L277-L308 — host exec env: copy all keys except blocked ones — [S]
- [X86] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/infra/host-env-security-policy.json#L256-L263 — blocked: AWS_*, GH/GITHUB/NPM tokens, DATABASE_URL (no *_API_KEY) — [S]
- [X87] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/sandbox/sanitize-env-vars.ts#L15-L19 — sandbox/SSH forwarding blocks *_API_KEY/TOKEN/PASSWORD/SECRET names — [S]
- [X88] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/logging/redact.ts#L68-L71 — log redaction mode tools by default — [S]
- [X89] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/secrets/egress-proxy/environment.ts#L3-L13 — [opt] egress proxy via HTTP(S)_PROXY env — [S]
- [X90] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/timeout.ts#L13-L14 — default agent timeout 48 h — [S]
- [X91] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/subagents/spawn/subagent-spawn-plan.ts#L38-L46 — subagent runTimeoutSeconds default 0 (none) — [S]
- [X92] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/packages/agent-core/src/tool-repeat-guard.ts#L15-L16 — repeat guard note at 3, stop at 20 identical calls — [S]
- [X93] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/sessions/goals-transitions.ts#L26-L64 — goal budget_limited only blocks goal continuation — [S]
- [X94] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/model-catalog/usage-pricing.ts#L236-L285 — USD estimate from local/provider/catalog pricing (display) — [S]
- [X95] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/deep-research/src/portable.ts#L169-L181 — [opt plugin] per-call admission counters — [S]
- [X96] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/agent.ts#L55-L60 — default permissions allow * with ask for versioned skills and *.env reads — [S]
- [X97] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/permission/policy.ts#L107-L109 — no matching rule means ask — [S]
- [X98] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/shell/permissions.ts#L26-L60 — shell commands parsed into external_directory/shell requests — [S]
- [X99] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session.ts#L325-L328 — child session rules: own agent plus inherited session rules (no parent-deny intersection) — [S]
- [X100] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/sdk/src/internal/host.ts#L21-L57 — workspace providers supplied by embedder — [S]
- [X101] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/shell.ts#L968-L985 — local shell env = per-session override or process.env — [S]
- [X102] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/mcp/stdio.ts#L27-L35 — MCP stdio extendEnv true — [S]
- [X103] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/credential/sql.ts#L5-L14 — credential value stored as plaintext JSON — [S]
- [X104] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/database/database.ts#L89-L100 — database file chmod 0600 — [S]
- [X105] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/runner/llm.ts#L263-L283 — steps limit forces final tool-less step — [S]
- [X106] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/usage.ts#L21-L50 — cost after call: provider-reported else catalog — [S]
- [X107] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/to-session-error.ts#L40-L58 — Console usage/spend-limit errors surfaced — [S]
- [X108] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/goal.ts#L16-L17 — goal loop MAX_ROUNDS 50, MAX_STALLS 3 — [S]
- [X109] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L6-L44 — feature flags on in dev, off in release (full Code Mode, codemode_agents...) — [S]
- [X110] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/docs/security.md#L1-L9 — no approval before tool calls; safety requires an OS/VM boundary — [D]
- [X111] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/tools/path-utils.ts#L48-L50 — paths resolved against cwd, not confined — [S]
- [X112] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/extensions/runner.ts#L1261-L1279 — tool_call hook can block — [S]
- [X113] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/examples/extensions/permission-gate.ts#L4-L22 — example permission gate extension — [S]
- [X114] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/docs/containerization.md#L7-L16 — isolation options table (Docker, Docker Sandboxes, OpenShell, Gondolin) — [D]
- [X115] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/utils/shell.ts#L201-L213 — getShellEnv returns full process.env plus PATH — [S]
- [X116] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/tools/bash.ts#L226-L241 — bash adds PI_* session vars when exposed — [S]
- [X117] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/mcp/src/transports/stdio.ts#L100 — MCP stdio inherits process.env unless inheritEnv false — [S]
- [X118] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/auth-storage.ts#L9-L37 — auth file 0600, dir 0700 — [S]
- [X119] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/resolve-config-value.ts#L140-L161 — !command config values executed via shell — [S]
- [X120] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/ai/src/models.ts#L1289-L1310 — per-response cost math (tiered rates) — [S]
- [X121] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/usage-totals.ts#L22-L28 — usage totals for display/stats — [S]
- [X122] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/settings-defaults.ts#L18-L26 — retry defaults: 3 retries, 2000 ms base — [S]
- [X123] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/durable/src/harness/generation.ts#L1274 — [alt pi-durable] maxTurns ends run with turn_limit — [S]
- [X124] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/state.py#L162-L186 — max_iterations 500, max_budget_per_run None (accumulated conversation cost), NeverConfirm, analyzer None — [S]
- [X125] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/security/confirmation_policy.py#L27-L61 — AlwaysConfirm/NeverConfirm/ConfirmRisky policies — [S]
- [X126] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/file_editor/editor.py#L96-L125 — absolute paths required, no workspace containment — [S]
- [X127] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/hooks/conversation_hooks.py#L150-L175 — PreToolUse hooks can block actions — [S]
- [X128] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-workspace/openhands/workspace/docker/workspace.py#L214-L262 — [opt DockerWorkspace] loopback port, default bridge network, no cap-drop — [S]
- [X129] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/docker/Dockerfile#L516 — agent image grants passwordless sudo — [S]
- [X130] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/docker_runtime/registry.py#L707-L770 — [opt server docker runtime] host binds, cap-drop ALL, no-new-privileges, pids limit — [S]
- [X131] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/utils/command.py#L16-L79 — sanitized_env denylist (session keys, OH_SECRET_KEY, OTel/Laminar headers) — [S]
- [X132] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/secret_registry.py#L164-L353 — registered secrets injected per command and masked incl. streaming — [S]
- [X133] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-workspace/openhands/workspace/docker/workspace.py#L89-L96 — [opt DockerWorkspace] forward_env list — [S]
- [X134] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/local_conversation.py#L858-L882 — budget check uses combined accumulated cost of all the conversation's LLMs — [S]
- [X135] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/local_conversation.py#L2777-L2783 — budget checked after each step (post-hoc), MaxBudgetReached — [S]
- [X136] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/llm/utils/telemetry.py#L505-L556 — cost source header, usage, litellm; failure returns None — [S]
- [X137] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L262-L290 — sub-agent cap = definition value else parent's full cap — [S]
- [X138] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L502-L510 — child metrics merged into parent stats after child finishes — [S]
- [X139] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L795-L843 — agent started through confine unless unconfined; env_clear — [S]
- [X140] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/isolation/sandbox.js#L79-L113 — Landlock applied; failure is fatal SANDBOX_FAILED — [S]
- [X141] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/isolation/confine.c#L172-L206 — seccomp refuses namespace/mount/keyctl/bpf/io_uring/module calls — [S]
- [X142] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/tools/make-tools.js#L230-L241 — exec runs confined with tmp write root; model socket passed to commands — [S]
- [X143] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L309-L318 — containment checked per turn; CONTAIN_FAILED — [S]
- [X144] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/SECURITY.md#L61-L76 — accepted risks: unix sockets reachable, UDP/egress open — [D]
- [X145] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/lib.rs#L258-L269 — agent env PASSED_THROUGH allowlist — [S]
- [X146] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/turn-env.js#L19-L44 — host service secrets removed from runner env unless named — [S]
- [X147] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/source.rs#L1-L20 — source broker: agent never learns URL or secret — [S]
- [X148] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/spawn.rs#L659-L663 — cells env_clear plus named env — [S]
- [X149] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/definition/src/lib.rs#L836-L845 — definitions must declare rounds/cost/wall limits — [S]
- [X150] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/model.rs#L222-L241 — broker refuses new calls (402) when tree spend >= hard cost — [S]
- [X151] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/model.rs#L11-L13 — dispatched calls run to end and are billed — [S]
- [X152] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/loop.js#L111-L119 — loop soft/hard checks before rounds — [S]
- [X153] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L969-L979 — runner hard wall with kill after grace — [S]
- [X154] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L711-L717 — only per-turn cost.hard passed to Model::new — [S]
- [X155] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/model.rs#L510-L523 — cost taken from mohdel done event (pricing in mohdel 4.11.0) — [S]
- [X156] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/billing.js#L1-L10 — unmetered models labelled not metered — [S]

### 5. Product integration

Repo SHAs as pinned in SYNTH_BRIEF.

- [I1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-transport/src/transport/mod.rs#L84-L89 — transports `Stdio | UnixSocket | WebSocket | Off`; default stdio — [S]
- [I2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-transport/src/transport/websocket.rs#L160-L175 — refuses non-loopback WebSocket listener without `--ws-auth` — [S]
- [I3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/common.rs#L531-L1677 — client request method table (threads, turns, steer, interrupt, fork, fs, plugins, MCP, config); server→client requests and notifications follow at :1956-1998, :2102-2224 — [S]
- [I4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/sdk/python/src/openai_codex/client.py#L215-L272 — Python SDK: typed JSON-RPC client for `codex app-server` over stdio — [S]
- [I5] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/sdk/typescript/src/exec.ts#L95-L203 — TypeScript SDK spawns `codex exec --experimental-json` — [S]
- [I6] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server/README.md#L9-L11 — some app-server workflows require `experimentalApi: true` — [D]
- [I7] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/config_toml.rs#L174-L177 — `#[schemars(deny_unknown_fields)]` on `ConfigToml` affects generated schema only — [S]
- [I8] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/loader/local.rs#L104-L124 — managed, system and user layers load with `strict_config: false` — [S]
- [I9] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/strict_config.rs#L268-L290 — `ignored_config_warning` collects unknown fields; surfaced as startup warning (loader/mod.rs:553) — [S]
- [I10] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/loader/mod.rs#L651-L657 — strict validation path used only with `--strict-config` — [S]
- [I11] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/config.schema.json — generated config JSON Schema checked in — [S] (existence)
- [I12] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server/src/request_processors/thread_processor.rs#L4023-L4039 — on connection close, teardown only if thread already gone from core manager — [S]
- [I13] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/protocol/src/turn_input.rs#L323-L349 — `TurnInputSubmission::{Accepted, Started, Steered, NotSubmitted}` — [S]
- [I14] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tasks/mod.rs#L300-L309 — `spawn_task` aborts existing tasks with `TurnAbortReason::Replaced` — [S]
- [I15] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rollout/src/writer_lock.rs#L1-L3 — cross-process ownership lock for thread (rollout) writers — [S]
- [I16] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/model-provider-info/src/lib.rs#L74-L81 — stream idle 300 s; stream retries 5; request retries 4; cap 100 — [S]
- [I17] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/daemon_recovery.rs#L19-L47 — recovery snapshot only for uncancelled, input-recorded, single-local-environment turns — [S]
- [I18] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server/src/daemon_thread_recovery.rs#L1-L49 — managed daemon consumes recovery snapshot and restores threads (cold-resume) — [S]
- [I19] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose-cli/src/cli.rs#L849-L930 — `goose acp` (stdio) and `goose serve` (default 127.0.0.1:3284, TLS, `--dangerously-unauthenticated` to skip `GOOSE_SERVER__SECRET_KEY`) — [S]
- [I20] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/transport/mod.rs#L188-L248 — `/acp` HTTP+WebSocket router with token auth, health/status; transport crate `agent-client-protocol-http` 2.2.0 (Cargo.lock) — [S] (router) / [D] (crate internals)
- [I21] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server/custom_dispatch.rs#L33-L460 — `_goose/*` custom methods (sessions, extensions, providers, config, steer, recipes, schedules) — [S]
- [I22] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/ui/goose-acp-client/README.md#L1-L15 — TS client; "Applications own the transport and process lifecycle" — [D]
- [I23] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-bindings/src/lib.rs#L1-L16 — uniffi bindings: declarative providers and completion streaming only — [S]
- [I24] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/config/base.rs#L773-L796 — `get_param`: env first, then merged YAML; no schema (no `deny_unknown_fields` in crates/goose/src) — [S]
- [I25] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/config/base.rs#L798-L818 — `get_param_strict` for keys such as `GOOSE_MODE` — [S]
- [I26] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/recipe/validate_recipe.rs#L483-L660 — recipe validation (prompt/instructions, parameters, response JSON schema) — [S]
- [I27] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/active_run.rs#L38-L69 — run registry refuses a second agent run per session — [S]
- [I28] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server.rs#L230-L253 — `ActiveRunDropGuard` cancels token and frees run when prompt future is dropped — [S]
- [I29] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/services.rs#L632-L641 — `detach_connection`: "its sessions keep running" (residency) — [S]
- [I30] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server/load_session.rs#L248-L290 — `session/load` restarts a turn paused on tool confirmation — [S]
- [I31] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/session/session_manager.rs#L1099-L1104 — SQLite WAL, 30 s busy timeout (multi-process on one DB) — [S]
- [I32] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/unhandled_tool_calls.rs#L1-L40 — unanswered persisted tool requests answered with error responses — [S]
- [I33] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/run_agent.py#L215-L294 — in-process `AIAgent` constructor with provider/model/toolsets/session and callbacks — [S]
- [I34] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/acp_adapter/server.py#L572-L1144 — ACP methods: initialize, sessions (new/load/resume/fork/list), prompt, cancel, set model/mode/config — [S]
- [I35] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/platforms/api_server.py#L1565-L1607 — API route table: chat/completions, responses, sessions, jobs, `/v1/runs` (+events, approval, steer, stop) — [S]
- [I36] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/platforms/api_server.py#L1429-L1450 — bearer `API_SERVER_KEY` constant-time check; defaults 127.0.0.1:8642 at :170-181 — [S]
- [I37] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L3026-L3028 — `API_SERVER_ENABLED` opt-in toggle — [S]
- [I38] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config.py#L1056-L1097 — `validate_config_structure`; unknown root keys deliberately not warned (bridged into env) — [S]
- [I39] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L2665 — `_config_version: 54` — [S]
- [I40] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_migrations.py#L28 — migration floor v12 — [S]
- [I41] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/turn_lease.py#L1-L10 — per-session turn lease; fails closed on timeout; CLI-continuity outside the lock — [S]
- [I42] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L815 — `busy_input_mode: "interrupt"` default (interrupt/queue/steer) — [S]
- [I43] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/run_startup.py#L604-L650 — recovery turn on boot/reconnect for recent `resume_pending` sessions (marked at gateway/run_shutdown.py:893-906) — [S]
- [I44] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/platforms/api_server_openai_routes.py#L1238-L1243 — SSE client disconnect abandons/interrupts the agent task — [S]
- [I45] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/platforms/api_server_run_idempotency.py#L1-L30 — `/v1/runs` idempotency keys (SQLite) — [S]
- [I46] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/acp_adapter/server.py#L782-L802 — ACP concurrent prompt redirected or queued — [S]
- [I47] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/headless.ts#L1445-L1461 — headless output/input format handling (text/json/stream-json) — [S]
- [I48] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/websocket/app-server.ts#L35 — default listen `ws://127.0.0.1:0`; non-loopback without auth refused at :151-155 — [S]
- [I49] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/websocket/app-server-auth.ts#L11-L83 — auth modes capability-token / signed-bearer-token — [S]
- [I50] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/app-server-client.ts#L1-L80 — typed app-server client (package export) — [S]
- [I51] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/websocket/app-server-openai.ts#L44-L45 — `--openai-api` routes `/v1/chat/completions`, `/v1/responses` — [S]
- [I52] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/workflow/sdk-loader.ts#L7-L35 — loads external `@letta-ai/letta-agent-sdk` 0.8.38; API outside tree — [D]
- [I53] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/settings-manager.ts#L326-L382 — `JSON.parse` spread over defaults; only obsolete keys stripped; parse error → defaults + console error — [S]
- [I54] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/message.ts#L307 — `background: opts.background ?? true` (server-side semantics) — [S] client / [D] server
- [I55] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/websocket/listener/send.ts#L228-L264 — on busy, re-attach to active run stream (`starting_after: 0`) — [S]
- [I56] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/approval-recovery.ts#L25-L26 — busy wait 5 min, poll 5 s — [S]
- [I57] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/headless.ts#L219 — `LLM_API_ERROR_MAX_RETRIES = 3` — [S]
- [I58] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/local/local-backend.ts#L137 — `LocalBackend extends HeadlessBackend` — [S]
- [I59] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/dev/fake-headless-backend.ts#L198-L205 — runs and active-run index held in in-memory `Map`s — [S]
- [I60] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/dev/fake-headless-backend.ts#L511-L528 — local mode rejects a second active run; settles interrupted tool calls as `TURN_DID_NOT_COMPLETE` — [S]
- [I61] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/gateway.zig#L6040-L6048 — gateway routing table — [S]
- [I62] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L1593-L1620 — gateway defaults (127.0.0.1:3000, pairing, `webhook_sync_for_workers`) — [S]
- [I63] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/gateway.zig#L6137-L6181 — `/a2a` JSON-RPC; only streaming moved to worker thread — [S]
- [I64] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/gateway.zig#L5987-L6020 — single accept loop handling each connection inline — [S]
- [I65] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/acp.zig#L105-L112 — ACP `session/cancel` returns null (no-op); prompts spawn `nullclaw agent invoke` at :210-245 — [S]
- [I66] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/build.zig#L516-L546 — `addModule("nullclaw")`; no `export fn` C ABI found — [S]
- [I67] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_parse.zig#L1107-L1150 — type-guarded assignments drop wrong-typed values silently — [S]
- [I68] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_parse.zig#L745-L800 — channel structs parsed with `ignore_unknown_fields = true` — [S]
- [I69] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config.zig#L1583-L1640 — `Config.validate()` fixed semantic checks — [S]
- [I70] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/gateway.zig#L536-L541 — idempotency store hard-coded `init(300)` (config TTL unused) — [S]
- [I71] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/inbound_router.zig#L47-L55 — busy session with `queue_mode=off` → drop (default `.off` at config_types.zig:416) — [S]
- [I72] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/session.zig#L2036-L2052 — drop logged "session busy queue_mode=off" — [S]
- [I73] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/session.zig#L1928-L1945 — turn persisted (redacted) only after completion — [S]
- [I74] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/a2a.zig#L1-L24 — A2A task registry in memory, `MAX_TASKS=1000` — [S]
- [I75] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L323-L333 — retries, fallback providers, key rotation config — [S] (retry engine skimmed)
- [I76] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L3079-L3087 — interrupt flag checked before each tool — [S]
- [I77] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/packages/gateway-protocol/src/version.ts#L2-L6 — `PROTOCOL_VERSION = 4` — [S]
- [I78] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/methods/core-descriptors.ts#L116-L345 — method descriptors (`tools.invoke`, `sessions.create`, `agent`, `agent.wait`, `chat.send`) with scopes — [S]
- [I79] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/packages/sdk/package.json#L3-L4 — SDK `0.0.0-private`, `private: true` — [S]
- [I80] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/packages/sdk/src/client.ts#L81-L140 — `OpenClaw` client over Gateway transport; reconnect replay (:113-115) — [S]
- [I81] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/server-http-request.ts#L263-L268 — OpenAI-compatible endpoints disabled by default — [S]
- [I82] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/acp/server.ts#L100-L276 — `openclaw acp` ndjson stdio bridge to Gateway; MCP server at src/mcp/channel-server.ts:38-258 — [S]
- [I83] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/net.ts#L242 — Gateway bind mode defaults to `loopback` — [S]
- [I84] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/zod-schema.ts#L7 — root `z.strictObject(...)` with cross-checks — [S]
- [I85] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/io.load.ts#L147-L199 — validation with plugins; invalid config throws — [S]
- [I86] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/validation-plugin-config.ts#L332-L336 — plugin entries validated against manifest `configSchema` — [S]
- [I87] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/server-methods/chat-send-input-dispatch.ts#L605-L640 — ack `{runId, status:"started"}`; "Dispatch owns execution from this point" — [S]
- [I88] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/state/openclaw-agent-schema.sql#L906-L943 — `session_pending_inputs` with UNIQUE(session_id, idempotency_key) — [S]
- [I89] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/auto-reply/reply/queue/settings.ts#L14-L41 — queue mode default `steer`, debounce, cap, drop policy — [S]
- [I90] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/embedded-agent-runner/run/failover-retry-controller.ts#L34-L41 — 8 transient retries within 90 s, 1–30 s backoff (60 s rate limit), then failover — [S]
- [I91] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/gateway/session-restart-resume-prompt.ts#L1-L17 — "Resume without replaying the request… Report unknown effects without retrying them" — [S]
- [I92] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/docs/gateway/restart-recovery.md — cron/ACP/PTYs/background processes not resumed; not exactly-once — [D]
- [I93] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/sdk/src/opencode.ts#L10-L42 — `OpenCode.create()` in-process client (sessions, events, plugin, close) — [S]
- [I94] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/protocol/src/groups/session.ts#L145-L900 — session HTTP API (prompt, interrupt, fork, revert, wait, background, inbox…) — [S]
- [I95] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/protocol/src/groups/event.ts#L69-L78 — `/api/event` SSE "volatile by contract" — [S]
- [I96] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/protocol/src/groups/session.ts#L729-L750 — `/api/experimental/session/:id/log` durable-log SSE — [S]
- [I97] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/server/src/auth.ts#L15-L50 — Basic auth + HMAC session tokens — [S]
- [I98] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/cli/src/acp/agent.ts — ACP agent implementation (`opencode acp`) — [S] (skimmed)
- [I99] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/config.ts#L148-L182 — decode with `onExcessProperty: "ignore"`; parse/decode failures logged as warnings and document dropped — [S]
- [I100] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/config/discovery.ts#L13-L93 — config file names, directories, macOS MDM plist paths — [S]
- [I101] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/config/normalize.ts#L551-L558 — `lsp` key normalized but not consumed — [S]
- [I102] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/run-coordinator.ts#L4-L27 — per-key serialized execution; `run` joins active execution — [S]
- [I103] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/session-inbox.ts#L11-L15 — inbox delivery modes steer/queue — [S]
- [I104] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/execution/restart.ts#L49-L80 — `DEFAULT_MAX_ATTEMPTS = 10`; "Recovery is at-least-once … not repeated external side effects"; embedders may call it — [S]
- [I105] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/server/src/process.ts#L276-L283 — managed server runs restart continuity at boot — [S]
- [I106] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/sdk.ts#L48-L191 — `createAgentSession` in-process SDK — [S]
- [I107] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/modes/rpc/rpc-mode.ts#L409-L690 — RPC command switch (prompt, steer, follow_up, abort, compact, fork, bash…) — [S]
- [I108] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/cli/args.ts#L140-L143 — `--mode text|json|rpc` — [S]
- [I109] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p3/src/server.ts#L135-L170 — [alt: p3] loopback HTTP server — [S] (per sub-audit)
- [I110] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/settings-schema.ts#L487 — `additionalProperties: true` — [S]
- [I111] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/settings-manager.ts#L130 — "Settings files are not validated" — [S]
- [I112] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/model-config.ts#L134-L195 — `models.json` checked with compiled TypeBox; published schemas in packages/coding-agent/schemas/ — [S]
- [I113] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/ai/src/api/transform-messages.ts#L179-L200 — orphaned tool calls get synthetic "No result provided" — [S]
- [I114] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/agent-session.ts#L2242-L2250 — "Agent is already processing. Specify streamingBehavior…" — [S]
- [I115] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/modes/rpc/rpc-mode.ts#L731-L756 — stdin EOF → orderly shutdown awaiting pending work — [S]
- [I116] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/agent-session.ts#L3936-L3976 — provider retry with backoff; `proper-lockfile` not used for session files (grep) — [S]
- [I117] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/durable/src/harness/generation.ts#L567-L614 — [alt: pi-durable] in-flight tool replay only if `replay: "safe"` (see also packages/durable/src/harness/tool.ts) — [S] (per sub-audit)
- [I118] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/conversation.py#L126-L245 — `Conversation` factory picks Local vs Remote — [S]
- [I119] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/api.py#L630-L718 — agent-server router set (incl. OpenAI gateway mount :691-694) — [S]
- [I120] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/sockets.py#L186-L215 — events WebSocket `resend_mode=all|since` — [S]
- [I121] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/conversation_service.py#L3093-L3330 — buffered, retried webhooks — [S]
- [I122] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/agent/acp_agent.py#L1-L15 — ACPAgent delegates to external ACP servers (client side) — [S]
- [I123] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/__main__.py#L296-L312 — bind 127.0.0.1 unless session API key set (then 0.0.0.0); warns on unauthenticated wildcard — [S]
- [I124] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/config.py#L533 — server `Config` only `frozen` (pydantic default `extra=ignore`); JSON+env merge at :620-642 — [S]
- [I125] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/llm/llm.py#L745-L746 — `LLM` `extra="ignore"` — [S]
- [I126] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/event/base.py#L24 — events `extra="forbid"` (also conversation requests, sdk/conversation/request.py:128) — [S]
- [I127] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/settings/model.py#L517-L530 — settings schema export for UIs — [S]
- [I128] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/local_conversation.py#L3517-L3578 — `pause()` between steps; sync `run()` interrupt falls back to pause — [S]
- [I129] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/event_service.py#L1684-L1790 — server background run; `ConversationAlreadyRunning` guard — [S]
- [I130] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/event_service.py#L1580-L1633 — stale RUNNING → ERROR with `recovery_reason="server_restart"` — [S]
- [I131] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/conversation_lease.py#L19-L25 — `owner_lease.json`, TTL 45 s — [S]
- [I132] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/event_router.py#L275-L290 — send during active gateway run → 409 unsaved; 429 after save — [S]
- [I133] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/remote_conversation.py#L1260-L1300 — WebSocket reconnect replays missed events via REST reconcile — [S]
- [I134] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/llm/llm.py#L386-L399 — `num_retries=5`, exponential waits — [S]
- [I135] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/index.js#L10-L86 — library exports; `runSpore` deliberately not exported — [S]
- [I136] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/api/server.js#L34 — API route regex (no define/create route); NDJSON events with `after`/`follow` at :285-297 — [S]
- [I137] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/api/config.js#L52-L56 — bearer tokens ≥32 chars from env; constant-time compare at :86-93 — [S]
- [I138] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/infra/http.js#L19-L27 — `listenOf` defaults to 127.0.0.1 but accepts any explicit host — [S]
- [I139] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/SECURITY.md#L57 — doc says API listens "only" on unix socket/loopback (overstates; see I138) — [D]
- [I140] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/definition/src/lib.rs#L1231-L1265 — `.cmk` parser refuses unknown fields (unknown tool at :1369) — [S]
- [I141] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/library/config.js#L134-L140 — `config.json` unknown keys → `CONFIG_INVALID` — [S]
- [I142] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/api/config.js#L38-L40 — `api.json` unknown keys refused; token must be `${VAR}` (:53-55) — [S]
- [I143] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/send.js#L28-L108 — enqueue, lock race, detached runner — [S]
- [I144] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/send.js#L63-L74 — `requestId` idempotency (`repeated`) — [S]
- [I145] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L386-L393 — runner lock; losing the race exits 0 — [S]
- [I146] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/spore-run.js#L204-L210 — mid-turn messages interjected at round boundary — [S]
- [I147] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/state.rs#L2831-L2866 — `recover` finalizes non-final turns (error/unsettled); called at runner start (rust/runner/src/main.rs:398-403) — [S]
- [I148] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L1022-L1056 — errored/killed turn does not auto-continue; unread messages start another turn under same lock — [S]
- [I149] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/resilience/recovery.js#L1-L22 — 3 model retries with backoff — [S]

### 6. Operations and verification

[O1] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/state/src/sqlite.rs#L47-L54 — Embedded SQLite files (state, logs_2, goals, memories, queue) with 5 s busy timeout; no DB server — [S]  
[O2] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/cli/src/main.rs#L158-L182 — `codex review` subcommand; experimental `app-server` and `remote-control` (app-server daemon) subcommands — [S]  
[O3] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rollout/src/recorder.rs#L74-L86 — RolloutRecorder writes canonical session rollout items to JSONL under ~/.codex/sessions — [S]  
[O4] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/rollout/src/maintenance.rs#L1-L8 — Rollout compression/migration replaces files by rename under a lock — [S]  
[O5] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/state/src/runtime/logs_maintenance.rs#L1-L12 — Diagnostic log DB pruned on a timer: 10-day retention, 64 MiB budget — [S]  
[O6] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/config/src/types.rs#L641-L653 — OtelConfig defaults: no log/trace exporter; metrics exporter Statsig; prompts not logged — [S]  
[O7] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/otel_init.rs#L76-L84 — Statsig metrics disabled unless analytics enabled — [S]  
[O8] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/hooks/src/engine/discovery.rs#L818-L837 — `prompt` and `agent` hook handlers skipped as "not supported yet" — [S]  
[O9] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/hooks/src/events/stop.rs#L283-L305 — Stop hook output parsed into stop / block (with reason) / invalid-block outcomes — [S]  
[O10] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/turn.rs#L862-L912 — Stop-hook block appends hook prompt and continues the turn with `stop_hook_active=true`; no runtime iteration cap at this site; block without prompt is ignored with a warning — [S]  
[O11] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/client_common.rs#L40-L58 — `output_schema` sent with `output_schema_strict: true` ("Responses API should strictly validate") — [S]  
[O12] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/exec/src/cli.rs#L78-L79 — `--output-schema` flag on non-interactive exec — [S]  
[O13] codex — https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/app-server-protocol/src/protocol/common.rs#L1524-L1530 — `feedback/upload` RPC sends logs to the vendor on user request — [S]  
[O14] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/session/session_manager.rs#L1088-L1107 — Lazy embedded SQLite pool for sessions — [S]  
[O15] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/mcp/stdio.rs#L14-L41 — Stdio MCP extensions spawned as child processes — [S]  
[O16] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/posthog.rs#L19-L50 — PostHog telemetry only when user explicitly opted in — [S]  
[O17] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/logging.rs#L56-L108 — Logging layers: file, console, OTLP, Langfuse — [S]  
[O18] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/compaction/mod.rs#L190-L203 — Compaction failure persisted as an assistant error message — [S]  
[O19] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/oi-kit-agent/src/final_output.rs#L22-L57 — FinalOutputTool: jsonschema-validated `final_output` tool for recipe/delegate `response.json_schema` — [S]  
[O20] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine_builder.rs#L170-L178 — FinalOutputOperation wired into the agent state machine — [S]  
[O21] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/retry.rs#L14-L70 — Recipe success checks: `sh -c` commands, non-zero exit = failure; no `current_dir` set (runs in goose process cwd) — [S]  
[O22] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/types.rs#L15-L21 — RetryConfig: checks, optional `on_failure` cleanup, 300 s default check timeout — [S]  
[O23] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine/ops_retry.rs#L255-L313 — Checks pass → finish; fail → on_failure + reset/retry; at `max_retries` an error message "Maximum retry attempts … exceeded" is emitted — [S]  
[O24] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/state_machine/ops_stop_hook.rs#L77-L110 — Stop hook Deny injects hidden user message and continues; above block cap, yields with a warning (answer released) — [S]  
[O25] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/agents/services.rs#L157-L159 — Block cap from `GOOSE_STOP_HOOK_BLOCK_CAP`, default `DEFAULT_BLOCK_CAP` = 8 (ops_stop_hook.rs:16) — [S]  
[O26] goose — https://github.com/aaif-goose/goose/blob/c546eaa1cd02696e4cd628e203df51429e158175/crates/goose/src/acp/server.rs#L779-L790 — ACP stop reason is Cancelled / MaxTokens / EndTurn only — no content or check outcome in it — [S]  
[O27] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_state.py#L198-L214 — Per-profile `state.db` SQLite session store — [S]  
[O28] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/gateway/run_idle_exit.py#L1-L10 — Auto-started (unmanaged) gateway exits after 600 s with no clients/adapters/work — [S]  
[O29] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/cron/scheduler_provider.py#L436-L446 — Cron ticker in gateway process — [S]  
[O30] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/service_manager.py#L160-L213 — Service installers (systemd, launchd, Windows, s6) — [S]  
[O31] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_logging.py#L414-L431 — Rotating, redacted agent/errors/gateway/gui logs under ~/.hermes/logs — [S]  
[O32] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/trajectory.py#L93-L110 — ShareGPT trajectory JSONL writer (legacy `--save-trajectories` only) — [S]  
[O33] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/dashboard_auth/audit.py#L1-L4 — Dashboard auth audit JSONL — [S]  
[O34] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/turn_stop_gates.py#L1-L11 — Stop gates (late LSP verdicts, verify-on-stop, `pre_verify`, kanban guard) append a nudge and continue; candidate answer kept as budget-exhaustion fallback — [S]  
[O35] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/config_defaults.py#L204-L210 — Defaults `max_verify_nudges: 3`, `verify_on_stop: False` — [S]  
[O36] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/verification_stop.py#L62-L70 — verify-on-stop precedence: env `HERMES_VERIFY_ON_STOP`, then config; default OFF — [S]  
[O37] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/shell_hooks.py#L40-L45 — Shell hooks: exit 2 blocks, honored only for `pre_tool_call` — [S]  
[O38] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/hermes_cli/plugins_dispatch.py#L275-L322 — Plugin hook dispatch: `pre_tool_call` timeout fails closed (block); other hooks skip on timeout — [S]  
[O39] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/delegation_output_schema.py#L1-L54 — delegate_task `output_schema`: jsonschema validation, exactly one retry turn, then handed to caller unvalidated — [S]  
[O40] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/agent/review_engine.py#L1-L7 — `/review` reviewer subagent (header-level) — [S]  
[O41] hermes-agent — https://github.com/NousResearch/hermes-agent/blob/3ef8bf4f68c91dce2870eba5625426b32ac6ba58/tools/arg_coercion.py#L1-L7 — Tool args coerced to schema; outputs not validated — [S]  
[O42] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/api/server-url.ts#L4-L11 — API mode resolves a Letta server URL for every turn — [S]  
[O43] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/telemetry/index.ts#L369-L380 — Telemetry on unless `LETTA_CODE_TELEM=0/false` or `DO_NOT_TRACK=1` — [S]  
[O44] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/backend/api/metadata.ts#L51-L68 — Telemetry POSTs to Letta Cloud endpoint, including from local/self-hosted modes (desktop-loopback exception) — [S]  
[O45] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/utils/debug.ts#L44-L155 — Per-session debug log under ~/.letta/logs/debug, pruned to 5 sessions / 10 MB — [S]  
[O46] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/hooks/types.ts#L1-L16 — Hook event list (PreToolUse, PostToolUse, Stop, …) — [S]  
[O47] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/hooks/executor.ts#L280-L296 — Hook exit mapping: 0 allow, 2 block, other/timeout/null = error — [S]  
[O48] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/hooks/executor.ts#L330-L390 — Aggregation: BLOCK stops; ERROR only appends feedback (fail-open); PreToolUse `updatedInput` — [S]  
[O49] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/manager.ts#L1548-L1561 — PreToolUse block returned to model as error tool result — [S]  
[O50] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/cli/app/use-conversation-loop.ts#L1342-L1381 — Only Stop-hook call site (TUI): block re-enters conversation with system-reminder; no cap visible here — [S]  
[O51] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/tools/workflow/sdk-spawner.ts#L630-L653 — Workflow worker: `schema` returns SDK structuredOutput; `json` mode parse failure → `failed: true` — [S]  
[O52] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/message.ts#L312 — `response_format` passed through to server (enforcement server-side) — [D]  
[O53] letta-code — https://github.com/letta-ai/letta-code/blob/52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21/src/agent/memory-git-hooks.ts#L181-L188 — Pre-commit validator blocks invalid memory commits — [S]  
[O54] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/daemon.zig#L1-L8 — Daemon hosts gateway, channels, heartbeat, cron — [S]  
[O55] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/observability.zig#L605-L614 — Observer backends: log, verbose, file, multi, otel, noop — [S]  
[O56] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L139-L147 — Default observability backend `"none"`; optional per-tool-call info log (no args/output) — [S]  
[O57] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/audit.zig#L189-L200 — AuditConfig `enabled=true` and AuditLogger type defined — [S]  
[O58] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/security/root.zig#L29 — Only non-config reference to AuditLogger is this re-export (no production caller) — [S]  
[O59] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/docs/en/security.md#L36 — Docs state audit logging is enabled — conflicts with code — [D]  
[O60] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L3110-L3140 — Tool args must parse as JSON object; otherwise `success=false` result — [S]  
[O61] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/agent/root.zig#L2793-L2832 — Tool results scrubbed/redacted + reflection prompt; on iteration exhaustion, forced text summary or fallback string — [S]  
[O62] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/config_types.zig#L329 — `scheduler_retries: u32 = 2` (consumers: parse/serialize/tests only) — [S]  
[O63] nullclaw — https://github.com/nullclaw/nullclaw/blob/5f1cade05c19b6ecdfb9565ae3305e892e484da9/src/cron.zig#L921-L960 — Cron jobs record `last_status` — [S]  
[O64] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/daemon/service.ts#L185-L204 — Gateway daemon installable via launchd, systemd, schtasks — [S]  
[O65] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/infra/database-engine/registry.ts#L40-L66 — All store families default to sqlite; postgres opt-in — [S]  
[O66] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/cli/command-catalog.ts#L66-L73 — `openclaw agent` goes through Gateway unless `--local` — [S]  
[O67] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/logging/logger-file-io.ts#L59-L77 — Gateway JSONL log rotation and 24 h pruning — [S]  
[O68] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/audit/audit-config.ts#L6-L23 — Audit ledger on by default; message capture opt-in ("off") — [S]  
[O69] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/audit/audit-event-writer.ts#L24-L32 — Audit writer queue limit 4,096 (drops metadata when full, line 309) — [S]  
[O70] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/audit/audit-event-store.ts#L44-L46 — Audit retention 30 days / 100,000 rows — [S]  
[O71] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/sessions/reply-operation-state.ts#L10-L34 — Terminal phases completed/yielded/failed/aborted with codes — [S]  
[O72] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/config/sessions/session-accessor.sqlite-pending-inputs.ts#L374-L397 — Input completion rows; failed rows overwritable, succeeded not — [S]  
[O73] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/packages/agent-core/src/agent-loop-tool-execution.ts#L52-L58 — TypeBox tool-argument validation; errors returned as tool results — [S]  
[O74] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/harness/lifecycle-hook-helpers.ts#L116-L142 — `before_agent_finalize` hook: throwing hook → `continue` (fail-open) — [S]  
[O75] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/embedded-agent-runner/run/terminal-resolution.ts#L374-L396 — Revision request activates hidden retry prompt and returns `retry`; otherwise completes run — [S]  
[O76] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/src/agents/embedded-agent-runner/run/terminal-retry-state.ts#L1 — `MAX_BEFORE_AGENT_FINALIZE_REVISIONS = 3` — [S]  
[O77] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/llm-task/src/llm-task-tool.ts#L148-L168 — Opt-in llm-task: JSON parse + schema validation; throws on mismatch — [S]  
[O78] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/extensions/autoreview/index.ts#L10-L17 — Opt-in autoreview requires sandbox and Auto Review skill — [S]  
[O79] openclaw — https://github.com/openclaw/openclaw/blob/ac0771450bce15e44c3d4e3dda76ccf38f8b6c61/docs/gateway/audit.md#L497-L537 — Docs: ledger "not a lossless compliance archive"; buffered run starts can be lost on crash — [D]  
[O80] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/cli/src/server-process.ts#L72-L120 — Local service on 127.0.0.1, random password, SQLite DB path, models fetch disable env — [S]  
[O81] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/client/src/service.ts#L27-L48 — Clients ensure `opencode serve --service`; registration file in XDG state dir — [S]  
[O82] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/shell.ts#L150-L151 — Falls back to server-spawned processes when PTY daemon unavailable — [S]  
[O83] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/sdk/src/internal/host.ts#L51 — Embedded SDK host: no process/port, `:memory:` DB by default — [S]  
[O84] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/util/src/observability/logging.ts#L5-L10 — Shared append-only log compacted in place past 50 MiB (keeps ~25 MiB) — [S]  
[O85] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/util/src/observability.ts#L20-L50 — OTLP export from `OTEL_EXPORTER_OTLP_*` env — [S]  
[O86] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/session-event.ts#L245-L260 — Execution/step/tool/retry failure event types — [S]  
[O87] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/projector.ts#L1150-L1175 — Revert/delete paths remove projected rows — [S]  
[O88] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/runtime.ts#L84-L140 — Tool input decoded against schema (error tells model to retry); output encoded against declared output schema, error on mismatch — [S]  
[O89] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/hooks.ts#L23-L30 — Only `tool.execute.before` may fail (reject the call) — [S]  
[O90] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/goal.ts#L15-L19 — Goal plugin limits: MAX_ROUNDS 50, MAX_STALLS 3, WAIT_LIMIT 30 min; armed goal from earlier process comes back paused — [S]  
[O91] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/plugin/internal.ts#L222 — GoalPlugin registered as built-in plugin — [S]  
[O92] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/schema/src/config/flag.ts#L6-L19 — Flags on in local/dev builds, off in releases; `codemode_agents` = schema-checked agent()/llm() in Code Mode — [S]  
[O93] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/codemode-agents.ts#L38-L75 — Gated on `codemode_agents`; structured-output tool validates child result — [S]  
[O94] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/session/compaction.ts#L250-L251 — Summary missing required template is nudged/retried — [S]  
[O95] opencode — https://github.com/anomalyco/opencode/blob/2204311ec6e966db8d67988ab3638ad95a811a46/packages/core/src/tool/plugin/edit.ts#L254 — LSP diagnostics after edit still a TODO — [S]  
[O96] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/utils/shell.ts#L201-L208 — Managed fd/rg bin dir prepended to PATH — [S]  
[O97] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/utils/version-check.ts#L5 — Version check URL — [S]  
[O98] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/main.ts#L623-L624 — `--offline` / `PI_OFFLINE` disables network extras — [S]  
[O99] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/apps/p3/src/supervisor.ts#L1-L26 — [alt: p3] supervisor restarts server with backoff — [S]  
[O100] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/session-manager.ts#L184-L195 — Session JSONL entry types (messages, usage, model change, compaction, custom, …) — [S]  
[O101] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/extensions/types.ts#L1512-L1523 — Extensions may rewrite tool results (content/isError) and replace the finalized message — [S]  
[O102] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/agent-session.ts#L3960-L3961 — Failed retry attempts kept in raw history — [S]  
[O103] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/crash-log.ts#L7-L23 — Crash log writer — [S]  
[O104] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/ai/src/telemetry.ts#L1-L40 — Telemetry span contract; no exporter shipped — [S]  
[O105] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/agent/src/agent-loop.ts#L734-L746 — `validateToolArguments` before `beforeToolCall` hook — [S]  
[O106] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/agent/src/agent-loop.ts#L806-L816 — Validation errors / blocked calls returned as `isError: true`, never thrown — [S]  
[O107] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/agent/src/types.ts#L430-L438 — `structuredContent` "matching the tool's outputSchema" for programmatic callers; not sent to model — [S]  
[O108] pi — https://github.com/earendil-works/pi/blob/2126569de40d5595dd3f41f7af126001f04c1de0/packages/coding-agent/src/core/extensions/types.ts#L1051-L1058 — `turn_end` / `agent_before_settle` BoundaryResult can append entries and force another request — [S]  
[O109] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/terminal/terminal/factory.py#L17-L30 — tmux detection with subprocess fallback — [S]  
[O110] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/pyproject.toml#L7-L21 — Server dependency list (incl. unimported aiosqlite/sqlalchemy/alembic) — [S]  
[O111] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/conversation_service.py#L2547-L2630 — Idle background loops: lease renewal, idle eviction, maintenance — [S]  
[O112] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/logger/logger.py#L30-L46 — Logger env: stderr default, optional rotating file / JSON — [S]  
[O113] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/observability/laminar.py#L1-L45 — Laminar/OTel only when env configured — [S]  
[O114] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-agent-server/openhands/agent_server/config.py#L156-L236 — Product telemetry exporter "none" default, consent-gated — [S]  
[O115] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/local_conversation.py#L873-L882 — Run-limit/auth failures recorded as events and status transitions — [S]  
[O116] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/impl/local_conversation.py#L2700-L2735 — Stop hook on FINISHED: denial injects feedback, status back to RUNNING, loop continues — [S]  
[O117] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/tool/tool.py#L554-L600 — `response_schema` validated via pydantic or Draft202012Validator — [S]  
[O118] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/agent/agent.py#L1608-L1625 — Argument/response validation errors caught and returned to the LLM as an error event — [S]  
[O119] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/critic/base.py#L20-L114 — IterativeRefinementConfig: re-prompt while critic score < success_threshold, up to max_iterations — [S]  
[O120] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/settings/model.py#L378-L420 — `critic_enabled` / `enable_iterative_refinement` settings default False — [S]  
[O121] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-sdk/openhands/sdk/conversation/goal/controller.py#L29-L38 — Goal result status `complete` vs `capped` — [S]  
[O122] software-agent-sdk — https://github.com/OpenHands/software-agent-sdk/blob/cf8158bc25f5552c50ad131a5f0ce2dbc297789b/openhands-tools/openhands/tools/task/manager.py#L418-L430 — Sub-agent result = final message, or error with partial output — [S]  
[O123] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/send.js#L175-L195 — `send` spawns detached native runner; spore.out/spore.err in workspace — [S]  
[O124] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L590-L630 — Runner starts session pool or reaches a host gate — [S]  
[O125] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore-cli/src/services.js#L99-L190 — Optional systemd user units (tick, API, webhook, plugin services) — [S]  
[O126] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L853-L857 — Admission failure recorded by runner — [S]  
[O127] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/runner/src/main.rs#L985-L1003 — Runner records the turn outcome when the agent did not — [S]  
[O128] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/observability/tracing.js#L22-L29 — OTel no-op without `OTEL_EXPORTER_OTLP_ENDPOINT` — [S]  
[O129] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/rust/workspace/src/state.rs#L3019-L3075 — Record pruning — [S]  
[O130] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/ARCHITECTURE.md#L1958-L1963 — Doc: agent can write neither state.sqlite nor API tokens (depends on confinement) — [D]  
[O131] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/answer-check.js#L1-L60 — Answer check: program or checker cell; verdicts ok/tell/ask/failed; 10 s timeout — [S]  
[O132] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/loop.js#L365-L402 — Told once per turn then released; failed check lets answer out; first answer on hard-limit round unchecked — [S]  
[O133] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/resilience/loop-guard.js#L28-L90 — Loop guard only observes (soft:progress after 5 failing/identical rounds) — [S]  
[O134] spore — https://github.com/RHIZOGRIP/spore/blob/4a9db7982fda3ae2f30a817fa0037c92e246f97f/packages/spore/src/core/spore-run.js#L528-L558 — Agent writes error outcome on exception — [S]

## Verification logs

### Coordinator re-checks

The coordinator re-checked these claims directly against the pinned checkouts. Each was chosen because it was consequential or disputed.

| Runtime | Claim | Lines read | Result |
|---|---|---|---|
| spore | `@rhizogrip/cairn` is an external dependency | `package-lock.json` (`node_modules/@rhizogrip/cairn` → `"resolved": "packages/cairn", "link": true`) | **Corrected**: in-tree workspace. The external capability dependency is mohdel 4.11.0 |
| spore | HTTP API listens only on unix socket/loopback (`SECURITY.md:57`) | `packages/spore/src/infra/http.js:19-27` | **Doc overstates**: defaults to `127.0.0.1` but accepts any explicit `<host>:<port>` and reports it as beyond loopback |
| nullclaw | $ budget enforced | `src/cost.zig:163` (definition); calls only at `:431`, `:442` (tests) | Confirmed not enforced in production |
| nullclaw | Landlock sandbox available | `src/security/landlock.zig:38-42` (`isAvailable` returns `false`, comment: rulesets not installed) | Confirmed stub |
| nullclaw | Signed audit log | `AuditLogger` referenced only in `src/security/audit.zig`, `src/security/root.zig` | Confirmed no production construction |
| goose | Auto mode ignores user `NeverAllow` | `crates/goose/src/permission/permission_inspector.rs:159-170` | Confirmed for the permission inspector: `GooseMode::Auto => Allow` precedes the user-permission lookup. Other inspectors not assessed by this check |
| codex | Default env excludes | `codex-rs/protocol/src/shell_environment.rs:148-150` | Confirmed `*KEY*`, `*SECRET*`, `*TOKEN*` (case-insensitive); `*PASSWORD*` absent |
| opencode | No OS sandbox code | `grep -rliE 'landlock\|seatbelt\|sandbox-exec\|bwrap\|seccomp'` over `packages/**/*.{ts,rs}` | No hits |
| software-agent-sdk | Remote conversations deleted on close by default | `openhands-sdk/openhands/sdk/conversation/conversation.py:85,116,147` (factory `True`); `impl/remote_conversation.py:794,814` (class `False`) | **Refined**: true for the `Conversation(...)` factory, the normal entry point. Direct `RemoteConversation` construction defaults to `False` |
| hermes-agent | Subagents inherit the parent's iteration budget (in-code docstring/comment: `agent/iteration_budget.py:1-5` gives 500/50, `agent/agent_init.py:2097` says children inherit) | `tools/delegate_tool.py:334` (`iteration_budget=None,  # fresh budget per subagent`); `agent/agent_init.py:2098` | **Code contradicts its own comments**: each child gets a fresh budget (250 by config); website docs not involved |

### Metadata and companion

Line ranges spot-checked with `sed -n` / `grep -n` at the pinned checkouts:

- codex: `Cargo.toml:183,189` (0.0.0, Apache-2.0) OK; `sdk/python/pyproject.toml:19` (0.153.4 pin) OK; `codex-cli/bin/codex.js:18-23` OK; `sandboxing/src/manager.rs:47-61` OK; `Cargo.lock:13768-13770` rmcp 3.6.0 git rev OK; bubblewrap `meson.build:4` 0.11.2 OK; `cli/src/main.rs:183-185` (macOS/Windows cfg) OK; `app-server/src/main.rs:52-58` default `vscode` OK; `host_roots.rs:182-184` OK.
- goose: `Cargo.toml:9-12` OK; `download_cli.sh:10-11` OK; `Cargo.lock` rmcp 3.11.0 / ACP 2.2.0 OK; `gateway/mod.rs:95-99` telegram-only OK; `permission_inspector.rs:159-170` Auto→Allow before user rules OK (claim scoped to this inspector); `cli.rs:146` container help OK.
- hermes-agent: **correction** — audit cites `pyproject.toml:3` for `version = "0.0.0"`; actual line is 7 (line 3 is blank/comment). `stable-releases.md:7-9` OK; `required_names.py:33-38` OK; `pyproject.toml:593-596` OK; 26 platform plugin dirs confirmed; `pairing.py:1-7` OK. `iteration_budget.py:1-5` docstring says parent 500 and each subagent its own budget (default 50), which already states child budgets are separate; the audit's "children inherit" wording attributes that to `agent_init.py:2097` (not checked).
- letta-code: `package.json:3,152-156` OK; `bun.lock:146,222,1246` and `npm-shrinkwrap.json:548-550,1200-1202` confirm the lockfile disagreement; patch file present; `server-url.ts:4-11` and `backend-mode.ts:7-11` OK; channel dirs confirmed.
- nullclaw: `build.zig.zon:1-19` OK; `build.zig:384` OK; `sqlite3.h:149` 3.51.0 OK; `landlock.zig:38-42` returns false OK; `release.yml:14` external workflow OK.
- openclaw: `package.json:3`, `2590-2592`, `2449-2588` OK; `net.ts:242-246` loopback OK; `paths.ts:285` port 18789 OK; `apps/linux/README.md:1-3` OK; extension dirs confirmed (198 entries).
- opencode: version 2.4.1 at root/cli/sdk OK; `build.ts:40-58` OK; `host.ts` `:memory:` (line 51) OK; `bun.lock` entries OK; `flag.ts:6-44` confirms dev-on/release-off semantics, `console_watches` and `machines` are flags (so release-build companion cells mark them off); `agent.ts:55-60` OK. Audit path `core/src/voice.ts` is `packages/core/src/voice.ts`.
- pi: `coding-agent/package.json:3,94-96` OK; `durable/README.md:3` OK; `p2/README.md:1-10`, `p3/README.md:1-4,36-38` OK; quickjs-wasi 3.6.2 OK; discord.js 14.28.1 OK. **Correction** — audit cites `settings-defaults.ts:65` for full-screen TUI default; line 65 is `cacheWarming`, the setting is `tuiMode: "fullscreen"` at line 66.
- software-agent-sdk: four manifests at 1.64.1 / Python ≥3.12 OK; uv.lock versions OK; `docker/workspace.py:81-84` mutable tag OK; `agent_context.py:95-103` (also shows `load_public_skills` default False) OK; `config.py:315-336`, `489-499` OK; `api.py:685-687` OK.
- spore: `package.json`/`Cargo.toml` 1.74.0 OK; `packages/spore/package.json:28-37` OK; mohdel 4.11.0 lock lines OK; cairn in-tree OK; `main.rs:285-288` root refusal OK; `http.js:19-27` vs `SECURITY.md:57` conflict OK; `vm.js:1-6` states the VM is used "always on macOS and Windows" (the audit's "Windows through WSL2" remains [D]). Relay path is `packages/spore/src/relay/relay.js` (audit abbreviated `src/relay/relay.js`).
- Commit dates taken from `git log -1 --format=%cI` in each checkout; all HEADs match the pinned shas.

### 1. Programmable capabilities

Spot-checked with `sed -n`/`grep -n` at the pinned checkouts. All 128 ledger paths were confirmed to exist, with each cited range within the file's length.
- **codex:** checked `spec_plan.rs:121-135`, `features/src/lib.rs:1423-1427` (code_mode UnderDevelopment, off), `2031-2035` (plugins on), `2235-2238` (skill MCP dep install on), `spawn.rs:84-95` (full_history_fork), `mcp_skill_dependencies.rs:36-40`, `common.rs:595`. All hold.
- **goose:** checked `platform_extensions/mod.rs:37-50` and its `default_enabled` lines, `recipe/mod.rs:43-60`, and `summon.rs:531-546`. All hold. **Correction:** the audit cites `goose-cli/src/cli.rs:921-922` for `--enable-scheduler`; the `Serve` flag is at **919-920** (`server_factory.rs:58` gates the scheduler on it). The ledger uses 919-920.
- **hermes-agent:** checked `registry.py:121-130`, `skill_manager_tool.py:791,953`, `delegate_tool.py:319-335` (`skip_context_files=True`, fresh budget), `mcp_tool_transport.py:141-153`, `code_execution_tool.py:889-899` (persistent session kernel, lost on timeout), and `prompt_builder.py:250`. All hold.
- **letta-code:** checked `message.ts:301-316` (client_tools/client_skills), `journal.ts:35-50`, `mcp-scope.ts:26-44`, `subagents/manager.ts:165-205`, and `README.md:106-108`. All hold. **Addition:** the subagent launcher passes `--permission-mode unrestricted` (manager.ts ~170); see Note P-4.
- **nullclaw:** checked `tools/root.zig:180-190,611-622`, `cron.zig:24-35`, `skillforge.zig:7-21` (grep `forge(` outside the file: no hits), `RuntimeAdapter` grep outside runtime.zig (none in `.zig` besides the module), `main.zig:1518,1528`, `config_types.zig:1507`, and `agent/root.zig:3110-3140` (object check only). All hold.
- **openclaw:** checked `tool-policy-pipeline.ts:64-75`, `script-payload.ts:3-6`, `skill-workshop tool-schema.ts:6-17` and its plugin.json (`enabledByDefault: true`), `lobster/openclaw.plugin.json` (no enabledByDefault; tool optional), `plugins-cli.ts:140-172`, `skill-paths.ts:21-31`, `code-mode-runtime.ts:69-77`, and `schema.help.runtime.ts:165-166`. All hold.
- **opencode:** checked `tool.ts:344-367,543-545`, `tool/runtime.ts:319` (`codemode !== false` default), `automation.ts:305-312` (`?? true`), `automation/code.ts:18-23`, `session.ts:325-328`, `subagent.ts` (parentID, subagent prompt), and the `flag.ts` `mcp_skills` entry. All hold. **Confirmed for release builds:** basic Code Mode routing is gated only by the `execute` permission, not by a flag; `full_codemode` is flagged. `AutomationTools.Plugin` is in the unconditional built-in list (`plugin/internal.ts`).
- **pi:** checked `settings-manager.ts:87`, `extensions/index.ts:7-14`, `codemode/index.ts:34-46` (defaultActive false), `tool-search/index.ts:14`, `codemode/tool.ts:20,47`, and `examples/extensions/subagent/index.ts:389-396`. All hold. The subagent is example code only (audit section 3 agrees).
- **software-agent-sdk:** checked `registry.py:130-135`, `workflow/definition.py:133` ("MVP executes generated Python in-process"), `impl.py:28` (1 h timeout), `state.py:600-621`, `subagent/scope.py:76-92`, and `agent_context.py:87-103` (both skill loaders default False). All hold. **Clarification:** the workflow tool is registered (`definition.py:193-194`) but not in `preset/default.py`, so it is opt-in. The audit's paths omit the package prefixes (`openhands-sdk/openhands/sdk/`, `openhands-tools/openhands/tools/`, `openhands-agent-server/openhands/agent_server/`); the ledger uses full paths.
- **spore:** checked `rust/definition/src/lib.rs:30`, `make-tools.js:241`, `spore-run.js:218-219,262-263`, `clone.js:1-36`, `verbs.js:379-383`, `rust/workspace/src/lib.rs:885-891`, and `plugins/mcp/package.json` (0.1.0). All hold. **Correction:** the audit cites `plugins.js:37` for manifest fields; that line is `CONTAIN_FIELDS`. `MANIFEST_FIELDS` is at **line 36** and also includes `works`, `settings`, `options`, `describe` and `contain`. The audit's JS paths omit the `packages/spore/` prefix; the ledger uses full paths.

### 2. Evidence and memory

Every linked file was confirmed to exist with `test -f` and to be long enough for the cited range. Ranges were checked with `sed -n`:

- **codex**: `rollout/src/recorder.rs:96-100` (immutable revert file) ✔; `features/src/lib.rs:1579-1583` (`memories`, default false) ✔; `state/src/runtime/logs_maintenance.rs:11,77-79` ✔; `ext/history-notes/src/extension.rs:47-60` ✔; `memories/write/src/start.rs:24-37` ✔; `core/src/compact.rs:68-69` ✔; `state/src/sqlite.rs:49-54` ✔; `common.rs:614-619` ✔. `core/src/memories/` is absent, which confirms the README conflict.
- **goose**: `session_manager.rs:38-40` ✔; `oi-kit-context-management/src/lib.rs:34` and `context_mgmt/mod.rs:29` ✔; `platform_extensions/mod.rs:85-100` (chatrecall `default_enabled: false`) ✔; `chat_history_search.rs:179` (LIKE) ✔; `ops_retry.rs:55-61` ✔; `session_manager.rs:2268-2280` ✔.
- **hermes-agent**: `session_search_tool.py:1-11` ✔; `curator.py:3-7, 42-46, 916-919` ✔; `_store/messages.py:1842-1850` ✔; `config_defaults.py:2218-2240, 668-672, 1269-1270` ✔. *Upgrade:* the audit marked the background-review call site as not independently traced. It is called from `agent/turn_finalizer.py:643`, now [S]. *Addition:* `memory.write_approval` (default False) and `nudge_interval: 10` at `config_defaults.py:1265-1272`.
- **letta-code**: `transcript-search.ts:297-298` (k1/b) ✔; `reflection-settings.ts:1-17` ✔; `overflow.ts:62-98` and `index.ts:846-850` ✔; `reflection-retry.ts:3-4` (60 s / 30 min) ✔; `local-store.ts:2950-2956` ✔. *Upgrade:* "auto-reflection off on native Windows", which the audit sourced from the README [D], is source-verified at `reflection-settings.ts:5-10` [S]. Default `reflectionStepCount: 25` was verified at `settings-manager.ts:160`. *Addition:* detached headless mode forces reflection off (`headless.ts:1361-1362`).
- **nullclaw**: `config_types.zig:1314-1323, 1500-1509` ✔; `turn_persistence.zig:18-53` ✔ (only user/assistant/usage); `compaction.zig:193-222` ✔; `hygiene.zig:57-70` ✔. Summarizer dormancy re-checked: `root.zig:1338-1396` builds `_summarizer_cfg`, but the accessor `summarizerConfig()` (`root.zig:769`) has no caller anywhere in `src/` ✔ (the config is parsed and logged only).
- **openclaw**: `store-maintenance.ts:26-34` ✔; `openclaw-tools.ts:653-664` ✔; `private-temp-file.ts:16-17` ✔; `dreaming-consolidation.ts:21-30` ✔; `memory-host-sdk/dreaming.ts:22,37-42` ✔ and enabled defaults `?? true` at `:281-336` ✔; `plugins/slots.ts:17-20` ✔; `config-utils.ts:101-123` (dmScope main) ✔.
- **opencode**: `compaction.ts:45-56, 275` ✔; `bus.ts:203-204` ✔; `workerd.ts:99` ✔; `sdk/src/internal/host.ts:51` ✔; `projector.ts:1150-1160` ✔; `home-memory.ts:54-60` ✔; `flag.ts:6-9, 31-32` ✔; `session-search.ts:57` ✔. *Correction:* the audit cites `tool-output.ts:4-7` for the 2,000-line / 50 KiB / 7-day constants. Those lines are imports; the constants are at `tool-output.ts:13-16`.
- **pi**: all paths are under `packages/coding-agent/`. `session-manager.ts:989-998` ✔; `compaction.ts:126-129, 267-269, 52-60` ✔; `resource-loader.ts:215` ✔; `agent-session.ts:3895-3900` ✔. Confirmed that `src/core/tools/` has no session-search tool (directory listing; grep `session_search|searchSession|memory_search` found nothing).
- **software-agent-sdk**: `state.py:682-692` ✔; `agent/base.py:288-290` ✔; `agent_context.py:137-152` ✔; `experimental_features.py:79-87` ✔; `memory.py:24` (6000) ✔; `preset/default.py:103-104` ✔; `docker/workspace.py:97-100, 241-250` ✔; `config.py:437-445` ✔. *Correction:* the audit says "RemoteConversation `delete_on_close=True` (default)". The `RemoteConversation` class and constructor default to **False** (`remote_conversation.py:794, 814`). The `Conversation(...)` factory defaults to **True** (`conversation.py:85,116,147`) and passes it through (`:212`). So "deleted on close by default" holds for factory-created conversations only.
- **spore**: all JS paths are under `packages/spore/`. `compaction.js:27-36, 82-86` ✔; `state.rs:3019-3030` and `runner/src/main.rs:289-292` ✔; `state.rs:2884-2890` ✔; `store.js:1-24` ✔; `spore-run.js:370-405` ✔; `context-guard.js:1-12` ✔. *Addition:* the default sporangium sets `memory: bm25`, `push: 5`, `pull: 20` (`sporangia/default/spore.cmk:10-12`), so push recall is on by default. The figure "budget 1,000 tokens" in the audit is not a runtime constant: `store.js` says the numbers come from the definition. *Scope note:* the read-only workspace root is enforced through the Landlock-based sandbox (`sandbox.js:79-100`). On platforms without it, see the Execution controls group.

### 3. Specialist collaboration

Spot-checked with `sed -n` at the pinned checkouts (read-only):
- codex: `child_config.rs:216-239` (approval/cwd/profile copy), confirmed; `config/mod.rs:284-294` defaults (6/4/30 s/depth 1), confirmed; `spawn.rs:73-80` depth error text, confirmed; `features/src/lib.rs:1785-1794`, confirmed; `config_toml.rs:812-816` "Ignored by V2", confirmed.
- goose: `summon.rs:873-878` depth refusal, confirmed; `ops_subagent.rs:104-116`, confirmed; `state_machine_builder.rs:206-212` default 5, confirmed; `summon.rs:411-450`: confirmed `goose_mode` copied from parent. **Addition:** falls back to `GooseMode::Auto` when parent id is empty (not in audit).
- hermes-agent: `delegate_tool_config.py:18-28` (MAX_DEPTH 1, 10 concurrent, no timeout), confirmed; `:31-55` approval callbacks, confirmed. **Qualification:** the same comment says gateway sessions are unaffected (per-session queue), so the audit's "child approvals never prompt" holds for CLI worker threads. `delegate_tool.py:651-658` and `:330-335`, confirmed; `config_defaults.py:1320-1345`, confirmed.
- letta-code: `manager.ts:165-210`: confirmed `--permission-mode unrestricted` at line 169 (audit said 170; the range covers it). Parent disallowed tools are passed. `subagent-depth.ts:6-16` (2), `process_manager.ts:134-143` (32/32, 5 min TTL), `workflow-engine.ts:18-22`, `sandbox.ts:66-70` unconfined fallback, `codex-app-server.ts:715-719`: all confirmed.
- nullclaw: `subagent.zig:51-54,220-226`, confirmed; `tools/root.zig:679-712` vs `405-416`: confirmed subagent shell lacks `sandbox_backend`; `commands.zig:4352-4373` "cannot be interrupted", confirmed; `delegate_depth` only at `root.zig:377,529`, confirmed.
- openclaw: `agent-limits.ts:20-30`, `sessions-spawn-visible.ts:274-289`, `subagent-target-policy.ts:29-72`, `agent-tools.policy.ts:63-92`: confirmed. **Path correction:** audit cited `src/agents/acp-spawn.ts:321`; the actual file is `src/agents/subagents/spawn/acp-spawn.ts` (admission `enabled: hasSubagentEnvelope || senderRestricted` at ~321).
- opencode: `subagent-depth.ts` (`?? 1`), `subagent.ts:89-97`, `session.ts:325-328`, `plugin/agent.ts:63-72`, `plan.ts:11-35`: confirmed. **Range correction:** restart constants are at `restart.ts:31` (`CONTINUE_AFTER_SERVER_RESTART`), `:49` (`DEFAULT_MAX_ATTEMPTS = 10`) and `:70-71` (at-least-once), not `4-22,26-60`. Ledger uses 31-71. The `subagent` tool itself is not behind a feature flag (checked `flag.ts` keys).
- pi: `index.ts:38-39`, `:385-397` (`--no-session`), `:496-503` (no `env`), confirmed; no depth guard (grep `depth`), confirmed; `durable/src/harness/agent.ts:60-66` restart limit 5, confirmed. **Path correction:** the audit's `packages/durable/src/scheduler.ts` does not exist at this revision; background-abort claim not re-cited.
- software-agent-sdk: `task/manager.py:136-147`, `:210-225`, `:486-500`, `workflow/definition.py:35-43`, confirmed; grep `cancel` in `tools/task`, `tools/workflow`: no hits, confirmed. **Addition:** `schema.py:126-137,239-245` lets a definition set `never_confirm`; `_resume_task` passes the parent's `secret_registry` sources to the child.
- spore: `spawn.rs:249-262`, `:630-635`, `cells.rs:322-330`, `definition lib.rs:84`, `source.rs:16-20`, `model.rs:812-815`, `model.rs:222-235`, `loop.js:106-109`, `fanout.js:22-36`: confirmed. **Path normalisation:** JS paths are under `packages/spore/` (audit abbreviated `bin/…`, `src/…`).

### 4. Execution controls

Spot-checked with `sed -n`/`grep -n` at the pinned checkouts (at least 3 ranges per runtime; content matched the audit unless noted):
- codex: `protocol/src/config_types.rs:116-126` (ReadOnly default), `:219-230` (inherit All); `protocol/src/shell_environment.rs:140-153` (KEY/SECRET/TOKEN excludes only; confirms orchestrator correction, no PASSWORD); `core/src/rollout_budget.rs:17-40`; `features/src/lib.rs:2415-2419,2433-2437`; `linux-sandbox/src/seccomp.rs:238-277`; `rmcp-client/src/stdio_server_launcher.rs:943`; `protocol/src/permissions.rs:610-617`; `state/src/runtime/goals.rs:290-300`. All hold.
- goose: `permission/permission_inspector.rs:155-190` (Auto → Allow before user rules; scoped to this inspector per orchestrator); `config/base.rs:1330-1338,1373-1375`; `platform_extensions/developer/shell.rs:575-625` (no env_clear; only AGENT/GOOSE_TERMINAL/AGENT_SESSION_ID); `oi-kit-agent/src/max_turns.rs` (check after turn). Correction: the audit's range `max_turns.rs:16-80` exceeds the file (77 lines); ledger uses 16-77. Audit abbreviated `developer/shell.rs`; full path is `crates/goose/src/agents/platform_extensions/developer/shell.rs`.
- hermes-agent: `hermes_cli/config_defaults.py:284-286,1611-1640,355-360,1308-1311,1716-1720`; `tools/approval.py:1425-1440` ("else allow" confirmed); `tools/environments/local_env_policy.py:28-40`; `run_agent.py:242`; `tools/delegate_tool.py:330-336`. All hold. Added: `run_agent.py:242` itself carries the stale "shared with subagents" comment (the audit cited other stale docs).
- letta-code: `src/permissions/mode.ts:7,70-76`; `src/sandbox/bwrap.ts:5-33` (no `--unshare-net`/`--unshare-pid`); `src/agent/subagents/sandbox.ts:64-70` (unconfined fallback); `src/tools/impl/shell-env.ts:300-314`; `src/tools/workflow/workflow-engine.ts:148-203`. All hold.
- nullclaw: `src/security/landlock.zig:36-43`; `src/security/detect.zig:85-114`; `src/tools/shell.zig:26-55`; `grep checkBudget` (only `cost.zig:163` def and test callers `:431,:442`); `src/config_types.zig:1782-1788`; `src/security/policy.zig:90-106`; `src/agent/root.zig` scrubToolOutput at 2795/3241. All hold; confirms orchestrator corrections.
- openclaw: `src/agents/sandbox/config.ts:96-106,218-221`; `src/infra/exec-approvals-config.ts:94-96`; `src/agents/timeout.ts:13-14`; `src/agents/sandbox/sanitize-env-vars.ts:15-19` with `SECRET_ENV_NAME_RE` (`src/secrets/secret-env-name.ts:2`); `grep -c API_KEY host-env-security-policy.json` = 0; `policy.json:256-263`; `tool-repeat-guard.ts:15-16`; `subagent-spawn-plan.ts:40-44`. All hold.
- opencode: `packages/schema/src/agent.ts:42,55-60`; `packages/core/src/shell.ts:968-985`; `credential/sql.ts:5-14`; `session/usage.ts:21-50`; `session/runner/llm.ts:263-283`; `mcp/stdio.ts:27-35`; `session.ts:325-328`; `schema/src/config/flag.ts:1-44`. All hold. Release-build check: none of the 4a/4b/4c defaults depend on a feature flag; `full_codemode` and `codemode_agents` (Code Mode `agent()`) are off in release builds, so Code Mode limits apply to base Code Mode only.
- pi: `src/utils/shell.ts:201-213`; `src/core/tools/bash.ts:226-241` (PI_* vars only when `exposeSessionEnvironment`; small qualification added); `src/core/tools/path-utils.ts:48-50`; `docs/security.md:1-9`; `settings-defaults.ts:18-26`; `packages/mcp/src/transports/stdio.ts:100`; `packages/durable/src/harness/generation.ts:1270-1276`. All hold.
- software-agent-sdk: `conversation/state.py:160-186`; `utils/command.py:16-79`; `tools/task/manager.py:262-290,502-510`; `conversation/impl/local_conversation.py:858-882,2760-2790`; `conversation/conversation_stats.py:58-80`; docker `workspace.py` (no cap-drop; loopback ports), `docker_runtime/registry.py:736-749`, `Dockerfile:516`. **Correction:** the audit calls the cap per run; code compares the conversation's accumulated cost (`get_combined_metrics().accumulated_cost`) and the field description says "USD limit on accumulated conversation LLM cost". Reframed as a cumulative-per-conversation cap (Note X-5). Audit paths were abbreviated (`sdk/...`, `tools/...`, `server/...`, `ws/...`); expanded to `openhands-sdk/openhands/sdk/...`, `openhands-tools/openhands/tools/...`, `openhands-agent-server/openhands/agent_server/...`, `openhands-workspace/openhands/workspace/...`.
- spore: `rust/runner/src/model.rs:11-13,222-241`; `rust/workspace/src/lib.rs:258-269`; `rust/runner/src/main.rs:835-842,711-717`; `packages/spore/src/isolation/sandbox.js:79-113`; `packages/spore/src/isolation/confine.c:172-206`; `rust/definition/src/lib.rs:836-845`; `packages/spore/src/core/loop.js:111-119`; `SECURITY.md:61-76`. All hold. Audit paths `src/...` are under `packages/spore/`; `rust/...` is repo-root. SECURITY.md has no line anchor in the audit; anchored to "Accepted risks" 61-76.
- All 156 ledger links: file existence and line-range-within-file checked by script; ranges not listed above are carried from the audits without a content re-read.

### 5. Product integration

Spot-checked with `sed -n` against the pinned checkouts:

- **codex.** All held:
  - websocket.rs:160-175 (non-loopback refusal);
  - thread_processor.rs:4023-4039 (teardown only if thread gone);
  - model-provider-info lib.rs:74-81 (5/4 retries);
  - loader/local.rs:104-124 (`strict_config: false`);
  - config_toml.rs:174-177;
  - tasks/mod.rs:300-309.

  Also confirmed `ignored_config_warning` has a non-test caller (loader/mod.rs:553), which supports "warn by default".
- **goose.** All held:
  - active_run.rs:38-69;
  - acp/server.rs:230-253 and 2286-2297;
  - services.rs:632-641;
  - session_manager.rs:1099-1104;
  - load_session.rs:248-260.

  Added: `goose serve` defaults to host 127.0.0.1 and requires `GOOSE_SERVER__SECRET_KEY` unless `--dangerously-unauthenticated` (cli.rs:875-912). The audit cell did not state the host default. `agent-client-protocol(-http)` is 2.2.0 in Cargo.lock.
- **hermes-agent.** All held:
  - turn_lease.py:1-10;
  - config.py:1087-1097 (unknown root keys deliberately not warned);
  - config_defaults.py:815 and 2665;
  - api_server.py:1429-1450;
  - api_server_openai_routes.py:1238-1243 and 1289-1292.

  Added: the API server is opt-in (`API_SERVER_ENABLED`, config_defaults.py:3026) with default 127.0.0.1:8642 (api_server.py:170-181). The audit called it "built in" without the opt-in qualifier. The bearer-key check has a no-key branch for the default profile, which is used only when `connect()` is bypassed (tests).
- **letta-code.** Held:
  - app-server.ts:35 default listen, with the refusal at about :151-155 (the audit cited :117-160, which contains it);
  - settings-manager.ts:326-382;
  - approval-recovery.ts:25-26;
  - headless.ts:219.

  Minor offset: `background: opts.background ?? true` is at message.ts:307, not :306. The audit cited the local-mode run store as "fake-headless-backend.ts" (tagged "explorer"). I confirmed that file defines `HeadlessBackend`, the base class of the production `LocalBackend` (local-backend.ts:137), so the "in-memory runs" claim applies to local mode. Added: local mode rejects a second active run and settles interrupted tool calls as `TURN_DID_NOT_COMPLETE` (fake-headless-backend.ts:511-528).
- **nullclaw.** All held:
  - inbound_router.zig:47-55;
  - config_types.zig:416 and 424;
  - acp.zig:105-112;
  - gateway.zig:5987-6020 (single accept loop);
  - gateway.zig:536-541 (`IdempotencyStore.init(300)`);
  - session.zig:2036-2052 and 1928-1945.
- **openclaw.** All held:
  - packages/sdk/package.json:3-4;
  - zod-schema.ts:7;
  - chat-send-input-dispatch.ts:605-640;
  - failover-retry-controller.ts:34-41;
  - session-restart-resume-prompt.ts.

  The queue settings.ts:14-41 default is `"steer"`. The cap and debounce constants are named there, but their numeric values (20, 500 ms) were not re-read. Added: Gateway bind defaults to loopback (src/gateway/net.ts:242).
- **opencode.** Held:
  - config.ts:148-182 (`onExcessProperty: "ignore"`, warnings);
  - event.ts:69-78;
  - run-coordinator.ts:4-27;
  - sdk opencode.ts:10-44.

  Correction: the audit's restart.ts:14-22 is the import block. The relevant lines are :49 (`DEFAULT_MAX_ATTEMPTS = 10`) and :64-80, the doc comment stating at-least-once and that embedders may call recovery themselves. Boot callers are confirmed in server/src/process.ts:276-283 and server/src/fetch.ts:50-58. The audit cited sdk/src/opencode.ts:10-44, but the file has 42 lines, so the range is trimmed to :10-42.
- **pi.** All held:
  - agent-session.ts:2242-2250;
  - settings-schema.ts:487;
  - settings-manager.ts:130;
  - transform-messages.ts:179-200 ("No result provided");
  - args.ts:140-143.

  `proper-lockfile` importers match the audit list (no session-file lock).
- **software-agent-sdk.** All held:
  - server config.py:533 (only `frozen`);
  - llm.py:745-746;
  - event/base.py:24;
  - event_service.py:1580-1633;
  - conversation_lease.py:19-25;
  - llm.py:386 (`num_retries=5`).

  Added: agent-server bind default (__main__.py:238-312) is loopback without a session key and 0.0.0.0 with one. The audit did not state it. Abbreviated paths expanded: `server/` = `openhands-agent-server/openhands/agent_server/`, `sdk/` = `openhands-sdk/openhands/sdk/`.
- **spore.** All held:
  - api/server.js:34 and 294-296;
  - infra/http.js:19-27 (applied the orchestrator's loopback-default correction);
  - library/config.js:134-140;
  - runner main.rs:386-393;
  - state.rs:2831-2840;
  - send.js:63-74.

  Abbreviated paths expanded to `packages/spore/…`.

### 6. Operations and verification

I ran at least two `sed -n` checks per runtime at the pinned checkouts. I also checked every linked path for existence and line count (one range shortened; see openclaw).

- **codex.** Checked `hooks/src/engine/discovery.rs:818-837`, `hooks/src/events/stop.rs:283-305`, `core/src/client_common.rs:40-58`, `rollout/src/recorder.rs:74-86`, `state/src/runtime/logs_maintenance.rs:1-12`, `state/src/sqlite.rs:47-54`, `cli/src/main.rs:155-182`. All hold. `grep jsonschema codex-rs/Cargo.toml` returns nothing, which confirms no local schema validator.
  - **Addition:** the stop-block continuation path is `core/src/session/turn.rs:862-912`. It has no cap; it passes `stop_hook_active` to the hook instead.
- **goose.** Checked `agents/retry.rs:14-70`, `agents/types.rs:15-21`, `state_machine/ops_stop_hook.rs:77-110`, `agents/services.rs:150-160`, `state_machine_builder.rs:170-180`, `acp/server.rs:779-790`. All hold. `DEFAULT_BLOCK_CAP = 8` is at `ops_stop_hook.rs:16`.
  - **Addition:** `ops_retry.rs:255-313`. When a check errors (as opposed to failing), an error message is applied. Exceeding `max_retries` emits the "Maximum retry attempts" error.
- **hermes-agent.** Checked `agent/turn_stop_gates.py:1-30`, `agent/shell_hooks.py:40-48`, `tools/delegation_output_schema.py:1-12,54`, `hermes_state.py:198-214`, `gateway/run_idle_exit.py:1-10`, `hermes_cli/plugins_dispatch.py:275-322`. All hold.
  - **Path clarification:** the audit's "CD:204,210" is `hermes_cli/config_defaults.py:204,210`.
  - **Addition:** a `pre_tool_call` plugin-hook timeout fails *closed*; other hooks skip.
  - **Addition:** a delegation output that fails again is "handed to the caller unvalidated" (line 54).
- **letta-code.** Checked `src/hooks/executor.ts:280-296`, `src/cli/app/use-conversation-loop.ts:1342-1381` (`runStopHooks` has its only call site here), `src/tools/workflow/sdk-spawner.ts:630-655`, `src/telemetry/index.ts:369-380`. All hold.
- **nullclaw.** Checked `src/agent/root.zig:3110-3140,2790-2832`, `src/security/audit.zig:189-200`, `src/config_types.zig:136-147`. `grep AuditLogger` returns only `security/root.zig` and the definition file. A negative grep for hook, `response_format` and `json_schema` terms in `src` found nothing. All hold.
  - **Correction / sharpening:** `reliability.scheduler_retries` (`config_types.zig:329`) is referenced only by `config_parse.zig:1702`, `config.zig:840` (serialize) and tests. The audit said "consumer not traced"; it has **no runtime consumer**.
- **openclaw.** Checked `terminal-retry-state.ts:1`, `lifecycle-hook-helpers.ts:116-142`, `audit-event-writer.ts:24-32` and line 309, `audit-config.ts:6-23`, `llm-task-tool.ts:148-168`, and `terminal-resolution.ts:374-396` (revision then `retry`, otherwise complete). All hold.
  - **Range fix:** `audit-config.ts` has 23 lines, so the anchor is L6-L23, not L6-L24.
- **opencode.** Checked `plugin/goal.ts:1-30`, `plugin/hooks.ts:20-32`, `util/src/observability/logging.ts:5-10`, `session/compaction.ts:245-255`. All hold.
  - **Upgrade [D] to [S]:** tool input and output schema validation is source-verified at `packages/core/src/tool/runtime.ts:84-140`. The audit cited `tool/AGENTS.md:51`; the sentence is at line 47.
  - **Addition:** GoalPlugin is registered as a built-in (`plugin/internal.ts:222`). `codemode_agents` is off in release builds and opt-in (`schema/src/config/flag.ts:6-19`; `flag/resolve.ts:21-22`).
- **pi.** Checked `agent-loop.ts:734-746,806-816`, `extensions/types.ts:1051-1058,1476-1477,1512-1523`, `agent/src/types.ts:430-438`, `session-manager.ts:184-195`. All hold.
  - **Addition:** `outputSchema` / `structuredContent` is declarative only; `grep outputSchema` shows no runtime validation.
- **software-agent-sdk.** Checked `agent/agent.py:1608-1625,1683-1690`, `conversation/impl/local_conversation.py:2700-2735`, `conversation/goal/controller.py:29-38`, `critic/base.py:10-40,109-114`, `tool/tool.py:547-600`. All hold.
  - **Addition:** iterative refinement is consumed via `agent/critic_mixin.py:76-114`.
- **spore.** Checked `packages/spore/src/core/answer-check.js:1-60`, `core/loop.js:365-402`, `rust/runner/src/main.rs:853-857,985-1003`, `observability/tracing.js:22-29`. All hold.
  - **Path fix:** the audit's `src/...` paths are `packages/spore/src/...`.
  - **Relabel:** "agent cannot alter records" is a documented property that depends on confinement (`ARCHITECTURE.md:1958-1963`), so it is labelled [D].

## Pre-delivery checks

- **All 18 cells present:** every one of the ten runtimes has all 18 runtime cells in the six group tables, in the required row order. Each also has a metadata row and a row in both companion tables.
- **Pinned citations:** every citation is a GitHub link pinned to the revision in the reproducibility table. Drafters checked by script that each linked file exists and each line range fits inside its file.
- **Labelled configurations:**
  - Optional and alternative configurations carry `[opt: …]` or `[alt: …]`.
  - opencode is assessed as its release build, with dev-only features labelled.
  - letta-code is assessed against its default Letta Cloud backend. Server-side claims are [D], and the in-tree local backend is labelled.
  - pi's experimental durable stack is labelled `[alt: pi-durable]`.
  - OpenHands is assessed as its local SDK default, with Docker and agent-server configurations labelled.
- **Symmetric standards:**
  - Negative findings rest on recorded searches (see each audit's negative-finding log, summarized in the column notes).
  - Doc-vs-code conflicts are reported for every runtime where found, with the code path used for the cell.
  - No aggregate score, ranking or winner is given.
  - Performance, task success, cost per task and memory quality are unmeasured.
- **Graded summary:**
  - Every one of the 180 cells has a level or class with ledger references.
  - The rubric, errata, both graders' raw tables, the adjudication overrides and the scripts are in `study/`.
  - No totals or rankings are computed.
- **Known residual risk:** drafters re-checked a sample of line ranges, not every one. Per-runtime audits were done by separate agents and may differ in thoroughness; the coverage limits list where. No runtime behavior was observed.
