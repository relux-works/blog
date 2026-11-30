---
title: "Two Semantic Cores and Two Failure Modes"
description: "Two compact instruction sets improved code handoffs and technical prose while exposing different failures in compiler checks and model judging."
slug: "two-semantic-cores-postmortem"
lang: "en"
authors:
  - name: "Alexis Grigoryev"
    title: "CTO / Founding Engineer, Relux Works"
    links:
      - "https://www.linkedin.com/in/alexis-grigoryev-22bab159/"
  - name: "Ivan Oparin"
    title: "CEO / Founding Engineer, Relux Works"
    links:
      - "https://github.com/ivanopcode"
      - "https://www.linkedin.com/in/ivanoparin/"
aiSystems:
  - "OpenAI Codex"
  - "Claude Opus 5.5"
  - "Gemini 4 Argon"
  - "Gemini 4 Neon"
---

A byte-reduction target made an engineering agent spend more tokens. A prose-quality evaluation loop grew a writing core from 3.1 KB to 9.1 KB. Both projects sought compact instructions; their failures followed different verification methods.

What survives when the same bare-profile discipline tests two different domains? We compared `a2a-dialects`, which structures agent handoffs, with `developer-writer`, which guides technical prose. These studies cover bounded engineering and editorial tasks. Their percentages describe separate experiments with different baselines, not a ranking between cores.

The [first article](https://relux.works/en/blog/semantic-core-instead-of-phrasebooks/) separated runtime rules from evaluation metadata. The [second](https://relux.works/en/blog/instruction-markers-as-diagnostics/) established disposable instruction markers as inspectable claims. Testing both cores made the cost of crossing that boundary measurable.

## The oracle changes the failure

`a2a-dialects` began with structural mining of 11,081 sessions containing 9,825 agent handoffs, recorded in `docs/corpus-findings.md`. Its 10 rules span five composable dialects: `arch`, `spec`, `cmd`, `review`, and `debate`. Across three refinement rounds, `docs/benchmark-report.md` records 184 bare-profile cells, including 48 final-round pairs. A Sender prepares a handoff; a Receiver implements it. Hidden compiled `go test` suites provide 39 tests for implementation tasks `T1` through `T4`; 22 deterministic invariant checks cover threat-model and architecture-decision tasks `T5` and `T6`.

`developer-writer` used three iterative rounds on three English/Russian drafting and editing tasks. Final-round writers were `claude-opus-5-5`, `gpt-6.1-sol`, and `gemini-4-argon-high`, all at high effort. Each round scheduled 18 ballots from blinded `claude-opus-5-5` and `gpt-6.1-sol` judges, both at high effort, against a separate 12-key taxonomy. Word-choice scanning, heading/bullet counts, and runtime-size gates supplied mechanical checks. The record is `cores/developer-writer/reports/bare-profile-ab-20261130.md`.

| Dimension | `a2a-dialects` | `developer-writer` |
| --- | --- | --- |
| Final runtime core | 2,355 UTF-8 bytes; 10 rules | 3,904 UTF-8 bytes; 12 rules; separate `SKILL.md` 1,280 bytes |
| Verification | Compiler, 39 tests, 22 invariant checks | Two blinded model judges plus mechanical gates |
| Main gain | Handoff bytes -29.8%, estimated BPE tokens -28.9%; both `p < 0.0001` | 17 core wins, 1 baseline win, 0 ties; 94.4% of ballots |
| Other outcomes | Scannability 80.0 -> 90.5 (`p < 0.0001`); final pass 47/48, 97.9% | Score 307/432 -> 407/432; judged slop defects -48.9%; all 12/12 invariant totals improved |

Compiled tests expose broken deliverables directly. On implementation tasks, both arms passed 100% of first attempts while Receiver output tokens fell 28.0% and latency 22.0%. Overall first-pass accuracy was 91.7% in both arms (`p = 1.00`), with control handoffs around 4.3 KB. Complete prose left no measured first-pass advantage. The final-pass increase was also statistically inconclusive (`p = 0.50`).

Shorter wire text also failed to guarantee cheaper execution. The v2 instruction `<= 50% bytes` coincided with byte-counting behavior and a 95.5% increase in Sender API output tokens, including thinking (`p = 0.0105`); net tokens rose 13.7%. Even the final core increased one-shot net tokens 8.4% on the short storage-decision task `T6` (`p = 0.0078`). Compression helps selectively.

Prose evaluation failed more quietly. Historical v27 optimization against judges expanded `CORE.md` roughly threefold, from 3.1 KB to 9.1 KB; five rules occupied 80.7%. Evaluation plumbing occupied 71.6% of `SKILL.md`, alongside a 228 KB Python harness. The historical disposition, `docs/research/semantic-core-validation-disposition-20261011.md`, closed that validation program as non-qualifying. This was a Goodhart loop: defensive wording had become an optimization target, with no qualifying held-out result.

The rebuilt core improved prose, but the remaining baseline win matters. Codex penalized a Russian Claude article for an unsupported order-of-magnitude comparison. Scope and tradeoff rules can invite factual extrapolation when the writer supplies missing context. Even the two judges disagreed about factual preservation: Claude accepted 9/9 core outputs; Codex accepted 5/9. Mechanical gates cannot settle that disagreement.

## Markers reveal contradictions and change the answer

Both studies ran three matched arms: clean production output, clean instructions with a segmented response envelope, and tagged instructions with the same envelope. This separates envelope overhead from the incremental marker-and-citation cost. `a2a-dialects` ran 72 cells, or 24 triples, in `docs/marker-diagnostics-report.md`; the writing study ran 18 cells, or 6 triples, in `cores/developer-writer/reports/marker-diagnostics-20261201.md`.

| Comparison | `a2a-dialects` | `developer-writer` |
| --- | --- | --- |
| Tagged versus production | Sender output including thinking +29.8% (`p = 0.0002`); Receiver +49.8% (`p = 0.0237`) | Claude thinking +78.6%, cost +47.0% ($0.0937 -> $0.1378); Codex reasoning +41.4% |
| Tagged versus clean segmented | Sender output including thinking +32.0% | Claude thinking +57.4%; Codex reasoning +19.2% |
| Returning to clean production | Sender/Receiver output -23.0%/-33.3%; latency -15.4%/-24.0% | Claude thinking -44.0%, cost -32.0%; Codex reasoning -29.3% |
| Citation failure | 3/121 in-role contradictions; 38/159 cross-role citations, 23.9% | 6 contradicted reviewer judgments on Claude segments; `DW-07` and `DW-09` each received 0/73 citations |

Those costs varied sharply by model and role. The `gemini-4-argon-high` Receiver's output including thinking rose 96.1% against production, while some other pairs barely changed. Tagged `gpt-6-luna` Receivers broke 2/6 envelopes. Overall final pass fell from 24/24 to 22/24; the small-sample difference remained inconclusive (`p = 0.50`). Returning to clean production restored 24/24.

The contradictions were concrete. Two Senders cited `A2A-C3`, which prohibits the placeholder `EVIDENCE: UNVERIFIED`, while printing that placeholder. Editorial reviewers found six contradicted links across Claude-writer segments involving `DW-02`, `DW-06`, or `DW-11`: segments cited scope, tradeoff, or factual-precision rules while making unsupported statements.

Citation counts failed in opposite directions. Agent roles cited each other's rules in 23.9% of emitted citations. Meanwhile, the writing rules for document structure and language choice received no citations. Under the complete writing core, bullet lines had fallen 78% and Russian foreign-word violations 7 -> 0 in the preceding A/B study. That contrast defeats deletion by citation count; it does not isolate either rule's causal effect.

The clean writing arm retained 265/288 rubric points, 92.0%, versus 270/288 with instrumentation. Both arms passed 12/12 factual judgments and had zero Russian word-choice violations. The five-point gain is 1.7% of the full rubric scale, a small observer-effect bump beside the measured reasoning tax. These citation claims support inspection; causal provenance and live precision/recall remain unestablished.

## Keep the runtime boundary enforceable

Both projects converged on compact plain-language invariants, no phrasebooks, separate evaluation machinery, and disposable markers. Their histories implicate numeric micromanagement and judge-driven expansion; they do not establish a universal failure threshold at 4 KB. The byte-counting trap occurred below that size.

For teams building a core, a `<= 4 KiB` runtime cap is a practical guardrail. Start with the strictest deterministic oracle the domain permits, then add blinded judges from different families where interpretation remains necessary. Keep compression quotas, scoring rubrics, and diagnostic markers outside production instructions. Retain exact numeric requirements that belong to the task itself. Before pruning an uncited rule, test the behavior it constrains: a zero marker count cannot make that decision.
