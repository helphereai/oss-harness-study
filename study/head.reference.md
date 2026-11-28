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
