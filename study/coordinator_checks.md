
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
