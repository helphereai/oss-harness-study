# Synthesis brief (shared by the table drafters)

Ten per-runtime audit files exist in
$WORK/findings/<repo>.md
(codex, goose, hermes-agent, letta-code, nullclaw, openclaw, opencode, pi, software-agent-sdk, spore).
They were produced under AUDIT_BRIEF.md (in study/) — read it for the evidence labels and vocabulary.
Checkouts are at $STUDY_ROOT/<repo> (READ-ONLY: never modify, build or run anything there).

You draft ONE part of a neutral comparison report. Primary use case: an application embedding
persistent, programmable assistants behind its own interface. No winner, no scores, no checkmarks.
Apply identical standards to favorable and unfavorable findings; give limitations comparable space.

## Pinned revisions and link format
Cite with commit-pinned GitHub links: https://github.com/<org>/<repo>/blob/<sha>/<path>#L<a>-L<b>
| repo | org/repo | sha |
|---|---|---|
| codex | openai/codex | 065e18b04021008e2e7d504db8dc50275f589f73 |
| goose | aaif-goose/goose | c546eaa1cd02696e4cd628e203df51429e158175 |
| hermes-agent | NousResearch/hermes-agent | 3ef8bf4f68c91dce2870eba5625426b32ac6ba58 |
| letta-code | letta-ai/letta-code | 52a3bb3bc1999a2fd0f06b1dc2e4b0d94a925c21 |
| nullclaw | nullclaw/nullclaw | 5f1cade05c19b6ecdfb9565ae3305e892e484da9 |
| openclaw | openclaw/openclaw | ac0771450bce15e44c3d4e3dda76ccf38f8b6c61 |
| opencode | anomalyco/opencode | 2204311ec6e966db8d67988ab3638ad95a811a46 |
| pi | earendil-works/pi | 2126569de40d5595dd3f41f7af126001f04c1de0 |
| software-agent-sdk | OpenHands/software-agent-sdk | cf8158bc25f5552c50ad131a5f0ce2dbc297789b |
| spore | RHIZOGRIP/spore | 4a9db7982fda3ae2f30a817fa0037c92e246f97f |

Paths in links must be repo-root-relative. Audit files sometimes abbreviate (e.g. codex `core/src/..`
means `codex-rs/core/src/..`). Before emitting a link, confirm the file exists with `ls`/`test -f`
in the checkout; fix the path if needed; drop the line anchor if you cannot confirm the range.

## Corrections already established by the orchestrator (apply them)
- spore: `@rhizogrip/cairn` 0.2.0 is an IN-TREE workspace (packages/cairn), not external. The
  external capability dependency is mohdel 4.11.0 (provider calls, pricing) → pricing claims [D].
- spore SECURITY.md:57 says the HTTP API listens "only" on unix socket/loopback; code
  packages/spore/src/infra/http.js:19-27 defaults to 127.0.0.1 but accepts any explicit address.
  Phrase as "loopback by default; non-loopback accepted when configured; doc overstates".
- goose: GooseMode::Auto returns Allow before user permission rules are consulted
  (crates/goose/src/permission/permission_inspector.rs:159-170); scope the claim to this inspector.
- nullclaw: CostTracker.checkBudget only called from tests (src/cost.zig:163,431,442);
  landlock isAvailable returns false (src/security/landlock.zig:38-42).
- codex: default env excludes are *KEY*/*SECRET*/*TOKEN* case-insensitive
  (codex-rs/protocol/src/shell_environment.rs:148-150); *PASSWORD* not excluded. No release
  version in tree; identify by commit; Python SDK pins openai-codex-cli-bin==0.153.4 (nearest anchor).
- opencode: no landlock/seatbelt/sandbox-exec/bwrap/seccomp hits in packages/**/*.ts,*.rs.
  Several features are dev-build-only; treat the RELEASE build as default and label dev-only items.

## Cell rules
- Each cell ~20–40 words: availability/default · mechanism · material condition/limitation ·
  evidence refs like [P3][P4]. Use the availability vocabulary from BRIEF.md (built in, optional
  <flag>, integrated dependency <pkg@ver>, supplied by host, not found in reviewed paths, unknown,
  not applicable <reason>). Default deployment first; label alternatives "[opt: …]" / "[alt: …]".
- Put evidence label in the ledger entry: [S] source-verified, [D] documented only, [T] test only.
- Longer qualifications → numbered notes below the table (e.g. "Note P-7").
- Recognize equivalent mechanisms under different names (skills/recipes/prompts; cells/subagents/
  delegates; rollout/transcript/session log; etc.) and say so when helpful.
- Do NOT promote a prerequisite to a major defect. Distinguish reporting vs admission enforcement,
  dollars vs tokens, per-run vs cumulative; finished process vs delivered answer vs structural
  validity vs task correctness; tool visibility vs prompt instruction vs approval vs OS boundary.
- Spot-check at least 2 cited line ranges per runtime in your group with sed -n; if an audit claim
  does not hold, correct it and record the correction in your "Verification log".
- If an audit file is thin or silent on a cell, do targeted read-only searches yourself; if still
  unresolved write "unknown" / "not found in reviewed paths (…)" — never fill from reputation.

## Output file format (write to $WORK/draft/<your-part>.md)
1. The Markdown table(s): rows in this exact order: codex, goose, hermes-agent, letta-code,
   nullclaw, openclaw, opencode, pi, software-agent-sdk, spore. First column "Runtime".
2. "Notes" list (numbered with your prefix).
3. "Evidence ledger" — entries `[<PREFIX><n>] <repo> — <link> — <one-line what it shows> — [S|D|T]`.
   Use ONLY your assigned prefix so ledgers can be concatenated without collisions.
4. "Verification log" — which lines you spot-checked and any corrections to audit claims.
5. "Unresolved / conflicts" — items specific to your columns.
Final reply to orchestrator: "done" + ≤5 lines on corrections or cross-runtime observations.
