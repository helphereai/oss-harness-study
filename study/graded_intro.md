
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
