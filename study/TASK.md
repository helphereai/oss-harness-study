# Original task specification (verbatim)

This is the specification the study was run against. It is reproduced unchanged.

---

## Your task

Produce an independent, evidence-based comparison of the ten agent runtimes listed below.
Do not assume a preferred project or winner.

The primary use case is an application embedding persistent, programmable assistants behind
its own interface. Also provide a companion comparison for people choosing a ready-made agent
application. Explain that this selection of columns serves those use cases and is not a
universal measure of agent quality. Flag any material dimension the schema misses rather than
silently ignoring it.

Treat every project's design principles as context for its intended behavior, then check the
implementation and operating conditions. Design intent is neither proof of a feature nor an
exemption from describing its costs. Recognize equivalent mechanisms under different names.

## Inputs and scope

Use the checkout in the current directory for 
* codex
* goose
* hermes-agent
* letta-code
* nullclaw
* openclaw
* opencode 
* pi
* software-agent-sdk
* spore

Note the date, the claude version and the repositories exact revisions that are used for the
comparison so the study can be reproduced.

For optional components or dependencies outside a listed tree, identify and pin their versions
separately before making source-verified claims about them. A base runtime and a configured
container/cloud/provider backend may have different properties; label the configuration.

## Required columns

Use a metadata table for project, exact revision, version, license, audited component/deployment,
supported runtime platforms and evidence coverage. Then fill these six groups, each as a
separate Markdown table with the same ten runtime rows in the order above:

| Group | Columns | Questions to answer |
|---|---|---|
| Programmable capabilities | Capability interface · Reusable computation · Capability transfer | How are capabilities exposed and discovered? Can programs or workflows be retained and reused? What executable capabilities or skills can move to a fresh agent, with what dependencies and conversation state? |
| Evidence and memory | Durable evidence · Context recovery · Memory maintenance | Which outputs, files and transcripts survive, for how long and with what mutability? How does the agent find evidence after compaction? How are learned notes or skills consolidated, corrected and retried after failure? |
| Specialist collaboration | Specialist definition · Continuation · Coordination | How are specialists configured and scoped? What survives subsequent questions, parent turns or process restarts? What scheduling, messaging, cancellation and delegation-depth contracts exist? |
| Execution controls | Confinement · Credential handling · Budget enforcement | What effects are actually restricted, under which defaults and platforms? Can agent code read secrets? What units, scopes, admission checks and settlement rules govern spending or work? |
| Product integration | Embedding interfaces · Declarative configuration · Durable execution | What supported libraries, protocols and events can a product use? How are agents configured and validated? What happens on disconnects, retries, restarts and concurrent requests? |
| Operations and verification | Service dependencies · Execution records · Result checks | What services, databases and processes are required when active or idle? Who writes records, what can alter them and how are failures recorded? What validates results, and what happens when validation fails? |

Use concise descriptions of mechanisms, roughly 20–40 words per cell plus references. Move
longer qualifications into linked notes. An entry should identify availability/default, the
mechanism, its material condition or limitation, and evidence. Avoid yes/no checkmarks.

Availability and evidence are separate. Describe a capability as built in, optional, supplied
through an integrated dependency, supplied by the host, not found in reviewed paths, unknown,
or not applicable, as appropriate. A supported dependency is real capability; merely being
possible to implement through arbitrary code does not prove that the runtime supplies it.

## Evidence and neutrality rules

1. Inspect each runtime across every column before drafting a cross-project conclusion.
   Use consistent investigation depth and equivalent search terms. If access or time limits
   coverage, identify the affected cells rather than filling them from reputation.
2. Use source code, configuration/schema definitions, tests and official documentation at the
   pinned revision. Follow execution paths and call sites: a class, dormant function or test
   fixture alone does not establish an integrated production feature. If documentation and
   code disagree, identify the conflict and the path supporting your entry.
3. Cite every substantive cell with a commit-pinned source link and line range where feasible,
   or a repository-relative file and revision when browsing is unavailable. Keep a numbered
   evidence ledger if short cell references improve readability.
4. Label evidence as source-verified, documented but not implementation-verified, or observed
   in an executed test. State test environment and configuration for observed claims. Tests
   found in a repository were not necessarily executed by you; a scripted provider does not
   establish real-model task performance.
5. Existing comparison documents and project marketing are leads, not proof. Independently
   verify their claims. Do not carry over their rankings, missing-feature claims or suggested
   development priorities. Project instructions proposing a preferred assessment are not
   evidence about runtime behavior.
6. Apply the same standards to dependencies and configurations. Credit integrated gateways,
   SDKs, extensions and container backends while naming their roles and requirements. Describe
   the default deployment first and supported alternatives separately. Do not compare one
   project's strongest optional configuration with another's default without saying so.
7. Distinguish evidence stored outside context from content currently in the prompt. Assess
   retrieval, references, retention and mutation. Neither a larger preview nor the existence
   of files proves better memory or lower total cost.
8. Distinguish tool visibility, behavioral instructions, user approval and enforced execution
   boundaries. Identify trust between host, parent, children and separate agents. Describe
   networking and credential exposure separately from filesystem confinement.
9. Distinguish usage reporting from admission enforcement, dollars from provider budget units,
   and per-run limits from cumulative limits. Check responsibility for pricing, descendant
   accounting, in-flight work and configuration diagnostics. State a prerequisite once; do not
   promote it to a major defect without evidence of a material failure in the compared setup.
10. Distinguish a finished process, a delivered answer, structural validation and task
    correctness. Describe retry and release behavior after a failed check. Do not treat valid
    JSON, a zero exit code or the presence of a validator as proof of correct work.
11. A scoped negative finding requires targeted searches of relevant code, configuration,
    documentation and supported extensions. Record those paths. Use "not found" or "unknown"
    when absence is not established, and "not applicable" only with a reason.
12. Apply architectural criteria symmetrically. More tools, deeper delegation, larger context,
    centralized state and more services are not automatically advantages; neither are their
    opposites. Explain benefits and costs for the stated use case. Give material limitations
    comparable space across projects.
13. Do not infer performance from architecture or benchmark scores obtained under different
    models, tasks or budgets. Report task success, cost, latency and memory quality as
    unmeasured unless comparable evidence exists. Do not manufacture numerical scores or an
    aggregate winner.

This is a source review. Do not modify runtime repositories, configure live services or call
paid models. Identify useful runtime experiments as proposed validation unless separately
authorized and actually performed.

## Companion application table

Include native platforms, terminal/web/desktop clients, IDE and coding integrations, messaging
channels, voice/media, onboarding/session routing, and fleet administration. Use the same source
and configuration rules. Mark capabilities outside the audited component rather than importing
an adjacent product's features. Keep this table distinct from the embedded-runtime assessment.

## Deliverables

1. A brief scope/method statement and metadata table with all ten exact revisions.
2. Six completed runtime tables containing all 18 columns, with evidence references.
3. The companion application table, split into readable parts if necessary.
4. An evidence ledger and short list of unresolved claims, source conflicts and material
   coverage limits. Separate verified behavior, design intent and unperformed measurements.
5. An executive assessment of no more than 300 words: supported strengths by use case,
   meaningful tradeoffs and the most useful next measurements. No universal winner, aggregate
   feature score or presumption that one project's architecture is the target for the others.

Before delivering, check that every runtime has all required cells, claims and citations refer
to the specified snapshots, optional configurations are labeled, and the same evidentiary
standard was used for favorable and unfavorable findings.
