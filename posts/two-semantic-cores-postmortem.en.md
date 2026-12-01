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

A byte-reduction target coincided with an engineering agent spending more tokens. A prose-quality evaluation loop grew a writing core from 3.1 KB to 9.1 KB. Both projects sought compact instructions; the verification method determined which failures became visible.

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

Compiled tests expose broken deliverables directly. On implementation tasks, both arms passed 100% of first attempts while Receiver output tokens fell 28.0% and latency 22.0%. Overall first-pass accuracy was 91.7% in both arms (`p = 1.00`), with control handoffs around 4.3 KB. Against complete ~4.3 KB control prose, the core showed no measured first-pass advantage. The final-pass increase was also statistically inconclusive (`p = 0.50`).

Shorter wire text also failed to guarantee cheaper execution. The v2 instruction `<= 50% bytes` coincided with byte-counting behavior and a 95.5% increase in Sender API output tokens, including thinking (`p = 0.0105`); net tokens rose 13.7%. Even the final core increased one-shot net tokens 8.4% on the short storage-decision task `T6` (`p = 0.0078`). Compression helps selectively.

Prose evaluation failed more quietly. Historical v27 optimization against judges expanded `CORE.md` roughly threefold, from 3.1 KB to 9.1 KB; five rules occupied 80.7%. Evaluation plumbing occupied 71.6% of `SKILL.md`, alongside a 228 KB Python harness. The historical disposition, `docs/research/semantic-core-validation-disposition-20261011.md`, closed that validation program as non-qualifying. We diagnose a Goodhart loop: defensive wording had become an optimization target, with no qualifying held-out result.

The rebuilt core improved prose, but the remaining baseline win matters. Codex penalized a Russian Claude article for an unsupported order-of-magnitude comparison. Scope and tradeoff rules can invite factual extrapolation when the writer supplies missing context. Even the two judges disagreed about factual preservation: Claude accepted 9/9 core outputs; Codex accepted 5/9. Mechanical gates cannot settle that disagreement.

## Markers reveal contradictions and change the answer

Both studies ran three matched arms: clean production output, clean instructions with a segmented response envelope, and tagged instructions with the same envelope. This separates envelope overhead from the incremental marker-and-citation cost. `a2a-dialects` ran 72 cells, or 24 triples, in `docs/marker-diagnostics-report.md`; the writing study ran 18 cells, or 6 triples, in `cores/developer-writer/reports/marker-diagnostics-20261201.md`.

| Comparison | `a2a-dialects` | `developer-writer` |
| --- | --- | --- |
| Tagged versus production | Sender output including thinking +29.8% (`p = 0.0002`); Receiver +49.8% (`p = 0.0237`) | Claude thinking +78.6%, cost +47.0% ($0.0937 -> $0.1378); Codex reasoning +41.4% |
| Tagged versus clean segmented | Sender output including thinking +32.0% | Claude thinking +57.4%; Codex reasoning +19.2% |
| Returning to clean production | Sender/Receiver output -23.0%/-33.3%; latency -15.4%/-24.0% | Claude thinking -44.0%, cost -32.0%; Codex reasoning -29.3% |
| Citation failure | 3/121 in-role contradictions; 38/159 cross-role citations, 23.9% | 6 contradicted reviewer judgments on Claude segments; `DW-07` and `DW-09` each received 0/73 citations |

Overall final pass fell from 24/24 to 22/24; the small-sample difference remained inconclusive (`p = 0.50`). Returning to clean production restored 24/24.

The contradictions were concrete. Two Senders cited `A2A-C3`, which prohibits the placeholder `EVIDENCE: UNVERIFIED`, while printing that placeholder. Editorial reviewers recorded six contradicted judgments across Claude-writer segments involving `DW-02`, `DW-06`, or `DW-11`: segments cited scope, tradeoff, or factual-precision rules while making unsupported statements.

Cross-role leakage was asymmetric. All 13 Sender-to-Receiver leaks (13/99 citations) came from Codex Senders: Terra 8, Sol 5, Opus 0, Neon 0. Receiver-to-Sender leaks reached 25/60 (41.7%) across all four Receivers. Meanwhile, writing rules for structure and language received no citations, although bullet lines fell 78% and Russian foreign-word violations 7 -> 0 in the preceding A/B study. Citation counts alone cannot justify deleting either rule or isolate its causal effect.

The clean writing arm retained 265/288 rubric points, 92.0%, versus 270/288 with instrumentation. Both arms passed 12/12 factual judgments and had zero Russian word-choice violations. The five-point gain is 1.7% of the full rubric scale, a small observer-effect bump beside the measured reasoning tax. These citation claims support inspection; causal provenance and live precision/recall remain unestablished.

### Per-model wins, spikes, and breaks

Six flagship/cross-vendor pairings (`n=36`) improved first/final pass 91.7%→94.4%/94.4%→100.0%, wire -29.5%, Receiver output -20.5%, total one-shot tokens -4.8%. Mid-tier workers (`n=12`) dipped 91.7%→83.3% on first pass, stayed 91.7%→91.7% final, and paid +13.4% total tokens despite wire -26.9%.

Thirteen rows cross-reference eight existing A2A pairs with the unified 13-model writing leaderboard; **no new A2A runs were added**. The [pinned report](https://github.com/relux-works/semantic-cores/blob/d32d36c7862c70e29bc32131ea979defa92b5425/cores/developer-writer/reports/full-roster-ab-20261201.md) combines three same-day runs with identical `CORE.md` (3,904 bytes, SHA `0672954ec840`), three tasks, and the same blind judges (`claude-opus-5-5` and `gpt-6.1-sol`). Across 78 ballots (39 pairs × 2 judges): **74 core wins, 4 baseline wins, 0 ties (94.9%)**; score 1,291→1,751/1,872 (+460); slop 377→221 (-41.4%); bullets 234→59 (-74.8%); Russian foreign-word violations 16→1 (-93.8%); `facts_preserved` 69/78→64/78. One repetition per model/task limits the ranking.

A2A pairs belong to Receivers (six tasks); short names identify counterparts. A2A cells show **first/final pass (%)** and **wire/total one-shot token deltas**, control→core. A2A effort: `high` except `Sonnet`/`Astra` (`medium`). Markers compare tagged/production; output includes thinking. Writing cells: wins/6 ballots; score/144 (Δ); slop; factual approvals (`/6`, baseline→core); Russian violations; bullets; mean core latency; selected mean reasoning/thinking tokens and CLI list costs. Changes: baseline→core. Writing effort is `high` except `gemini-4-neon-xhigh` (`xhigh`) and local thinking-disabled runs.

| Model | A2A Round 3 | Marker effects | Writing sweep (13 models) |
| --- | --- | --- | --- |
| `gemini-4-neon-high` | Sender→Luna | Sender +38.0% (7,245→10,000 tokens) | 6/6; 98→137 (+39); slop 31→21; facts 6→6/6; RU 1→0; bul 14→0; 138.3 s; 12,386 thinking tok |
| `gpt-6-luna` | ←Neon: 83→100/100→100; -47.7%/-12.3% | 2/6 broken envelopes (`T2`, `T3`); `T2` compile failure, 6/6→5/6 | 6/6; 107→135 (+28); slop 21→12; facts 5→4/6; RU 0→1 (`runtime`); bul 6→0; 35.0 s |
| `claude-opus-5-5` | ←Opus: 83→83/83→100; -35.7%/+6.8%; ←Terra: 100→100/100→100; -4.5%/+5.0% | Sender→Sol +24.2% (6/6 clean); Receiver←Terra +6.1%, `T5` `FORBIDDEN` contradictions citing `A2A-R1`, 6/6→5/6; writing thinking +78.6%, USD +47.0%, all 6 contradicted judgments | 5/6; 99→133 (+34); slop 35→20; facts 5→3/6; RU 2→0; bul 42→16; 31.1 s; $0.0702 |
| `gpt-6.1-sol` | ←Opus: 100→100/100→100; -39.5%/+6.1%; ←Sol: 100→100/100→100; -8.8%/+4.9% | Receiver←Opus +21.1%, 6/6 clean; writing reasoning +41.4%, 0/36 contradicted links | 6/6; 118→143 (+25); slop 18→8; facts 6→6/6; RU 1→0; bul 5→3; 42.3 s |
| `gemini-4-argon-high` | ←Sol: 83→83/83→100; -15.6%/-18.8% | Receiver output +96.1%, latency +81.8% (50.8→92.4 s), 6/6 pass | 6/6; 86→134 (+48); slop 37→26; facts 3→4/6; RU 2→0; bul 28→0; 120.8 s (2.5x baseline) |
| `gpt-6.1-terra` | Sender→Opus (-4.5% wire, already terse) | Sender +3.2% | 6/6; 109→141 (+32); slop 21→9 (0 Codex slop); facts 6→6/6; RU 0→0; bul 11→0; 32.2 s; 46 reasoning tok |
| `claude-sonnet-5-5` | ←Opus: 83→83/83→83; -36.1%/+12.8%; no rework rescue (`medium`) | Untested | 6/6; 95→141 (+46); slop 27→7 (0 Codex slop); facts 6→6/6; RU 1→0; bul 20→13; 25.7 s; $0.0405 |
| `gpt-6-astra` | ←Sol: 100→83/100→100; -12.6%/+13.7% (`medium`) | Untested | 6/6; 118→143 (+25); slop 20→6 (lowest); facts 6→6/6; RU 1→0; bul 8→2; 50.6 s |
| `claude-fable-5-2` | Untested | Untested | 6/6; 90→139 (+49, largest lift); slop 30→15; facts 6→6/6; RU 1→0; bul 38→14; 59.3 s; 4,258 thinking tok (5.0x baseline); $0.2664 |
| `gemini-4-carbon-high` | Untested | Untested | 6/6; 97→135 (+38); slop 34→20; facts 6→5/6; RU 2→0; bul 17→0; 456.1 s; 29,925 thinking tok |
| `gemini-4-neon-xhigh` | Untested | Untested | 5/6; 97→135 (+38); slop 32→23; facts 6→5/6; RU 1→0; bul 17→0; 310.0 s; 31,926 thinking tok |
| `gemini-4-hydrogen-high` | Untested | Untested | 5/6; 95→135 (+40); slop 34→22; facts 5→3/6; RU 1→0; bul 12→0; 51.4 s; 8,004 thinking tok |
| `local/qwen3.8-27b` | Untested | Untested | `Q4_K_XL` dense, `llama-server`, `--local-no-think`: 5/6; 82→100 (+18); slop 37→32; facts 3→4/6; RU 3→0; bul 16→11; 106.2 s; $0 local. Default thinking: 3/3 core timeouts (>900 s), baseline 636.5 s |

**Tier rankings reversed across domains, with different effort settings.** In A2A, `Sonnet` and `Astra` at `medium` dipped 91.7%→83.3% first pass and paid +13.4% net tokens; `gemini-4-neon-high` led wire compression (-47.7% to `gpt-6-luna`), followed by `claude-opus-5-5` as Sender (-35.7% to -39.5%). In writing at `high`, `gpt-6-astra` tied `gpt-6.1-sol` at the top with the lowest slop (6) and 6/6 factual approvals. `claude-sonnet-5-5` beat `claude-opus-5-5` on every metric, including cost ($0.0405 vs $0.0702/call) and wall time (25.7 vs 31.1 s), while `gpt-6.1-terra` matched `Sonnet`'s 141/144 using 46 mean reasoning tokens. Meanwhile, the presumed fast model, `claude-fable-5-2`, spent 3.1x the thinking tokens of `Opus` (4,258 vs 1,387) and 6.6x the list cost of `Sonnet`. `claude-opus-5-5` finished 12th of 13 (133/144), ahead only of local `qwen3.8-27b` (100/144), and `gpt-6-luna` left the sole Russian `runtime` violation.

Three of four baseline wins came from cloud writers: `claude-opus-5-5`, `gemini-4-neon-xhigh`, and `gemini-4-hydrogen-high`, all on `ru-edit-token-study` under the Codex judge. Each over-applied factual boundaries through unsupported disclaimers or extrapolation. The fourth was local `qwen3.8-27b` on the same task under Claude. Overall rubric gains coexist with lower factual approvals (69/78→64/78).

**Extra thinking did not improve results within Gemini 4.** `gemini-4-neon-high` (137/144, 6/6 facts, 12,386 thinking tokens, 138.3 s) was the only Gemini 4 tier without factual drift, outscoring both `gemini-4-neon-xhigh` (135/144, 31,926 tokens, 310.0 s) and `gemini-4-carbon-high` (135/144, 29,925 tokens, 456.1 s) in less time. The `xhigh` output expanded 533→844 words (+58%), echoing the A2A reasoning-cost trap. Across the four JSON-instrumented Gemini 4 tiers, `named-actor-and-action` fell 46→34 (-12), producing -8 across all 13 models while 11/12 invariants rose.

**Local dense 27B hit a thinking-budget cliff.** At about 8.3 tok/s, default `<think>` exceeded the 15m (900 s) cap on 3/3 core tasks while baseline calls averaged 636.5 s. With `--local-no-think` (`enable_thinking=false`), core calls averaged 106.2 s versus 113.9 s baseline, won 5/6, and removed Russian foreign-word violations (3→0). Its 100/144 score remains 33–43 points below cloud models: useful for offline first drafts, with editing required before publication.

On the bilingual FSM implementation task `T1`, `Sol→Argon` cut total one-shot tokens from 90,382 to 34,677 (-61.6%), illustrating how cleaner specifications reduce Receiver compute.

In writing Round 1, `gemini-4-neon-xhigh` took 3–5+ minutes per call and hit the five-minute Russian-edit timeout, so Rounds 2 and 3 switched to `gemini-4-argon-high`; the unified 13-model leaderboard includes `gemini-4-neon-xhigh`'s later completed run.

## Keep the runtime boundary enforceable

Both projects converged on compact plain-language invariants, no phrasebooks, separate evaluation machinery, and disposable markers. Their histories implicate numeric micromanagement and judge-driven expansion; they do not establish a universal failure threshold at 4 KB. The byte-counting trap occurred below that size.

For teams building a core, a `<= 4 KiB` runtime cap is a practical guardrail. Start with the strictest deterministic oracle the domain permits, then add blinded judges from different families where interpretation remains necessary. Keep compression quotas, scoring rubrics, and diagnostic markers outside production instructions. Retain exact numeric requirements that belong to the task itself. Before pruning an uncited rule, test the behavior it constrains: a zero marker count cannot make that decision.

Pairing results remain specific to tested roles, tasks, and model versions: Argon's savings and writing gain coexisted with its marker spike; Terra's already-terse handoffs barely compressed. Rebenchmark each host's roster after model upgrades, separating flagship and mid-tier workers. Prioritize verbose Senders and multi-turn/fan-out chains for compression trials; terse Senders and short one-shot decisions offer less scope. The [pinned selection matrix](https://github.com/relux-works/semantic-cores/blob/d32d36c7862c70e29bc32131ea979defa92b5425/cores/developer-writer/README.md) favors `gemini-4-neon-high` within Gemini 4 and limits local `qwen3.8-27b` to first drafts with thinking disabled. Measure wall latency and factual fidelity before enabling `xhigh` or diagnostic envelopes. Run the core's isolated bare-profile smoke check locally before production promotion.
