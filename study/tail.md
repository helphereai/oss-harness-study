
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
