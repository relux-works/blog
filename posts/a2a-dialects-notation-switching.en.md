---
title: "Smaller Agent Handoffs, More Thinking Tokens"
description: "An empirical A2A dialects study: 11081 sessions, three benchmark rounds, a byte-counting regression, and the limits of notation switching."
slug: "a2a-dialects-notation-switching"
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
  - "Gemini 4 Neon"
---

In the second `a2a-dialects` benchmark round, transmitted handoffs shrank 41.5%,
while Sender API output, including reasoning, rose 95.5%. A rule asking the agent
to halve its handoff size had accompanied the rewrite. The Sender was spending
more tokens preparing the shorter message. Removing the numeric byte target became part of the next revision. The
three-round benchmark report (`docs/benchmark-report.md`) records the regression
alongside the eventual gains.

The engineering question is specific: can agents exchange contracts through
familiar notation with less communication and receiver work, while preserving
the constraints needed to complete a task? The evidence combines an anonymized
production corpus with 184 bare-profile benchmark cells. The benchmark measures
paired two-agent tasks; it does not establish production rework reductions or a
general accuracy advantage.

## Large briefs still left contracts ambiguous

The corpus analysis (`docs/corpus-findings.md`) counted 11,081 sessions,
325,344 substantive messages, 9,825 agent-to-agent handoffs, 1,030,600 tool calls,
and 484.56 million API output tokens. Median handoff size was 29,695 bytes,
compared with 383 bytes for an operator message. These medians describe separate
message populations; no intervention separates the two measurements.

Among 11,040 sessions with briefs, prose-only briefs had a median size of
399 bytes and a 21.60% supervisor-correction rework rate. Briefs with one or two
structural primitives had a 4,095-byte median and 3.60% rework; briefs with at
least three primitives had a 34,815-byte median and 5.07% rework. In the Codex
cohort, prose-only versus lightly structured briefs corresponded to 29.73%
versus 2.18% rework and 143 versus 57 median turns. These observational
associations mix task, author, and brief completeness; they cannot establish
that formatting caused the differences.

Structure was mostly bullets, snippets, and directives. Typed signatures appeared
in only 546 of 325,344 messages (0.17%); diagrams appeared in 40 (0.01%). Across
all sessions, structural detectors found multi-retry repair loops in 36.78%,
pushback on unverified claims in 19.00%, and clarification or scope drift in
14.63%. These signals identify targets for clearer contracts. Their coexistence
with rare formal notation does not prove that missing notation caused the loops.
The same corpus classified 63.0% of messages as mixed English/Russian and 8.5%
as Cyrillic, 71.5% combined. The analysis estimates roughly 1.8 times as many
tokens per concept for Cyrillic as for ASCII technical text. The 71.5% is a
traffic share, not an inflation percentage, and the token estimate depends on
the tokenizer and content. Compact ASCII contracts were therefore a design
candidate; switching notation has to preserve every constraint to be useful.

## Five dialects give each fact a place

A lease contract buried in paragraphs can leave the expiry boundary or error
identity implicit. The v3 core (`cores/a2a-dialects/CORE.md`) asks the
Sender to put those facts into target-language signatures and a transition table.
The design selects familiar programming and documentation conventions and forbids
synthetic pidgins. Familiarity is the rationale for the choice;
the experiment did not compare dialects against a synthetic language.

The five contexts have different information to preserve:

| Tag | Native notation | Prose it replaces |
| --- | --- | --- |
| `arch` | Mermaid or PlantUML, component/port/trust-boundary table, `FORBIDDEN` | Narrative topology and implicit security boundaries |
| `spec` | Typed signatures, transition table, `INVARIANTS`, `NEG` | API descriptions and scattered edge cases |
| `cmd` | `SCOPE`, `OUT`, `MUST`, `MUST_NOT`, `VERIFY`, `STOP`, `DELTA` | Delegation, scope, and status paragraphs |
| `review` | `FILE:LINE`, severity, broken invariant, reproduction, fix, verdict | Findings without precise locations or evidence |
| `debate` | Constraints, option/gain/risk/cost matrix, recommendation, reversal trigger | Unstructured architectural trade-offs |

For an illustrative lease API, the following forward handoff makes the exact
expiry boundary and sentinel error visible. The example was written for this
explanation and has no measured benchmark result:

~~~~text
[dialect:spec]
```go
package lease
import "errors"
var ErrExpired = errors.New("expired")
func Renew(now, expiresAt int64) error
```
| State | Guard | Result |
| --- | --- | --- |
| active | now < expiresAt | nil |
| expired | now >= expiresAt | ErrExpired |
INVARIANTS: timestamps use the same unit.
NEG: no grace period; no external clock reads.
~~~~

The signature fixes the exported names; the rows define equality at expiry;
the negative cases rule out two plausible additions. A topology change could
justify an additional `arch` block. V3 defaults to one block and one slot per
fact, because composition becomes wasteful when each block repeats the contract.

Verification stays attached to the work. In the corpus context taxonomy,
`ops_verify` was primary in only 1.6% of handoffs but co-occurred in 68.0%.
The design folds planned checks into `VERIFY` in delegations and observed results
into `EVIDENCE` on completion claims or reviews. A sixth dialect would repeat
that attachment. Forward handoffs carry no claim of completion, so the core
omits `EVIDENCE` there. Receivers must preserve identifiers, bounds, negative
cases, and caller output requirements, including code-only responses.

## The first compression rules made messages larger

V1 expanded handoffs by 22% to 75% over prose in the 16-cell diagnostic round.
On the lease state-machine task, the handoff grew from 4,847 to 7,314 bytes.
The 3,799-byte core forced a `cmd` wrapper plus a `spec` block and added
`EVIDENCE: UNVERIFIED` to forward handoffs. Repeated facts and empty evidence
ceremony consumed the intended savings. The refinement report records this as a
regression.

The comparison used paired bare profiles (`SPEC-002`).
Control agents received a neutral instruction to communicate in natural technical
prose; treatment agents received exactly the core, without task-specific coaching.
Each Receiver saw the Sender handoff and its task prompt, never the original
ground-truth brief. Control and treatment ran adjacently for the same task,
Sender, Receiver, and repetition. Both agents received their arm's instructions,
so the design evaluates the combined protocol. Sender formatting has no isolated estimate.

Four implementation tasks cover a lease state machine, an SSRF/HMAC gateway,
repair of five seeded concurrency bugs, and a migrator. Compiled hidden Go suites
contain 39 tests. A threat-boundary design and a storage architecture decision
use 22 deterministic invariant/contradiction checks. A failed Receiver gets at
most one repair turn with verifier feedback, without ground truth. Those checks
test bounded contracts and cannot evaluate unrestricted architectural merit.

V1 also exposed a measurement defect. `ExtractGoSources` discarded valid Go
implementations when a model appended `func Test...` inside the same fence.
The corrected extraction strips model-supplied tests while preserving the
implementation for the hidden suite. A parser failure could otherwise masquerade
as a model failure. Diagnostic v1 counts cannot be pooled with the final accuracy
results as if the core and instrument had stayed unchanged.

## A byte budget became a reasoning task

V2 stopped repeating facts and made one block the default. Across 36 pairs
(72 cells, zero errors), wire bytes fell 41.5% against control (`p < 0.0001`),
Receiver output fell 21.2%, and all 24 compiled-Go pairs passed. Yet the
3,809-byte core also asked for `target <= 50% of source-brief bytes`.
Round 2 recorded Sender API output,
including thinking, rising from 1,950 to 3,812 tokens: +95.5% (`p = 0.0105`).
The reported one-shot total-token metric rose 13.7% (`p = 0.0304`).

The report attributes the spike to high-effort Senders counting bytes and
rewriting drafts during reasoning. A compactness hint had become an optimization
problem of its own: the model could spend thousands of thinking tokens producing
a shorter visible answer. The aggregate API counter includes reasoning; visible
handoff length alone cannot account for generation work. The round comparison
supports deleting the target, but several rules changed together, so it does
not isolate a causal effect for that single line.

The prose verifiers also needed repair. Bold Markdown, `0 external daemons`,
`REC: A`, and table columns containing `FAIL (FORBIDDEN)` exposed brittle regex
assumptions. These were failures of the measuring instrument. A checker that
misreads a prohibited option as an allowed one cannot support a quality claim.

## V3 kept the smaller contract and reduced Sender overhead

V3 removed the numeric target and trimmed the core from 3,809 to 2,355 UTF-8
bytes, about 38%; the final core is estimated at 720 tokens. Its 48 complete
pairs produced 96 cells, zero cell errors, and zero unpaired cells. Together,
the three rounds comprise 184 cells, with the final round providing the v3
estimates:

| Metric, 48 paired tasks | Prose control | V3 | Change and uncertainty |
| --- | ---: | ---: | --- |
| Mean handoff bytes | 4,345 | 3,051 | -29.8%; difference -1,294, bootstrap 95% CI [-1,653, -963]; p < 0.0001 |
| Estimated handoff BPE tokens | 1,232 | 877 | -28.9%; p < 0.0001 |
| Scannability score, 0 to 100 | 80.0 | 90.5 | +10.5 points; 95% CI [+9.0, +12.0]; p < 0.0001 |
| Sender API output, including thinking | 1,887 | 2,516 | +33.3%, +629 tokens; p < 0.0001 |
| Reported one-shot total tokens | 27,533 | 27,219 | -1.1%; difference -314, 95% CI [-3,320, +1,877]; p = 0.9021 |
| First-pass success | 44/48, 91.7% | 44/48, 91.7% | McNemar p = 1.00 |
| Final success, at most one repair | 45/48, 93.8% | 47/48, 97.9% | McNemar p = 0.50 |

The report uses paired sign-flip tests for continuous metrics and 10,000
bootstrap resamples, with seed 42. The statistically supported compression and
scannability gains coexist with an inconclusive overall total-token difference.
The scannability rubric is an evaluation score; the supplied report does not
establish a blinded human reading-time improvement. BPE counts are estimates,
and API output counters include thinking. The report's total-token column is a
separate metric; summing the two output columns does not reproduce it, and the
supplied report does not itemize that total sufficiently to infer billing savings.

Sender output overhead fell from +95.5% in v2 to +33.3% in v3, roughly two-thirds
of the relative overhead. This compares each round against its own control;
the model matrix also expanded. It is not a fixed-model ablation. In the 32
compiled-Go pairs, both arms passed 32/32, while treatment used 28.0% fewer
Receiver output tokens, 22.0% less Receiver latency, and 6.4% fewer reported
total tokens relative to control. Across all tasks, mean Receiver output was
2,951 versus 2,357 tokens (-20.1%), and latency was 41.7 versus 35.5 seconds
(-14.9%). The Go subset and the overall figures have different denominators.

Eight Sender/Receiver combinations contributed six tasks each:

| Sender -> Receiver | Estimated wire-token change | Reported total-token change |
| --- | ---: | ---: |
| Gemini 4 Neon (`gemini-4-neon-high`) -> Codex `gpt-6-luna` | -47.7% | -12.3% |
| Claude Opus 5.5 -> Codex `gpt-6.1-sol` | -39.5% | +6.1% |
| Claude Opus 5.5 -> Claude Sonnet 5.5 | -36.1% | +12.8% |
| Claude Opus 5.5 -> Claude Opus 5.5 | -35.7% | +6.8% |
| Codex `gpt-6.1-sol` -> Gemini 4 Argon (`gemini-4-argon-high`) | -15.6% | -18.8% |
| Codex `gpt-6.1-sol` -> Codex `gpt-6-astra` | -12.6% | +13.7% |
| Codex `gpt-6.1-sol` -> Codex `gpt-6.1-sol` | -8.8% | +4.9% |
| Codex `gpt-6.1-terra` -> Claude Opus 5.5 | -4.5% | +5.0% |

The pair breakdown reports high reasoning
effort except for the Sonnet and Astra Receivers, which used medium. Wire-token
savings did not predict the direction of total-token changes for every pair.
For the Terra row, the report's -4.5% measures estimated wire tokens; it gives
no separate per-pair byte delta. Treating that number as byte savings would
silently change the metric.

## Complete prose and short decisions set the boundary

First-pass accuracy stayed at 91.7% in both arms, and the final 93.8% versus
97.9% comparison was not significant (`p = 0.50`). Control Senders already wrote
complete briefs averaging 4,345 bytes, and both arms passed every compiled Go
task. The corpus prose-only tier instead
had a 399-byte median brief and 21.60% rework. That difference in completeness
limits transfer from benchmark to production. The corpus does not isolate
underspecification as the cause, and the benchmark does not demonstrate that
notation repairs the production failure rates.

Short prose decisions could become more expensive. The storage decision task,
`T6-debate-storage`, passed in both arms across eight pairs but used 8.4% more
reported total tokens under treatment (`p = 0.0078`). The combined threat-model
and decision subset used 12.2% more total tokens, 45.1% more Receiver output,
and 20.8% more Receiver latency. Even the compiled-Go migrator used 3.3% more
total tokens. The two medium-effort Receiver combinations together had 91.7%
versus 83.3% first-pass success, equal 91.7% final success, and +13.4% total
tokens across 12 pairs. Compression alone is an insufficient deployment gate.

The benchmark's isolation also has a disclosed hole. Claude used disabled
settings sources and tools; Codex used an isolated home and ignored user rules.
Antigravity ran in an empty working directory with disabled slash commands and
`--settings '{}'`. However, `agy --print` ignored `ANTIGRAVITY_APP_DATA_DIR` for
conversation persistence. The benchmark report states that workspace rules were
isolated identically in both arms. That does
not establish fully isolated conversation storage.

Longer contexts and fan-out make reuse worth measuring. The corpus report cites
a production median of 71 turns. V3 added a mean 629 Sender output tokens and
removed a reported mean 356 estimated handoff tokens per copy. The report rounds
the control and treatment BPE means separately, so 1,232 minus 877 gives 355.
Two copies would remove about 712 input tokens while incurring the structuring
output cost once. Those token categories have different prices, caching behavior,
and runtime costs; 712 input tokens do not prove repayment of 629 output tokens.
The two-agent benchmark did not test that reuse scenario. Complex contracts and
verbose Senders are promising candidates given the Go subset and Neon results;
the task and pair regressions prevent a blanket savings claim.

For deployment, keep one contract block, state every constraint once, and reserve
completion evidence for work actually claimed complete. Measure Sender output
including reasoning alongside Receiver work on the intended task and reuse
pattern. If an already-terse Sender or a one-shot architecture decision shows a
total-token regression, retain prose for that route. Remove numeric compression
targets from the model's instructions and count bytes in the harness, where
counting cannot consume the model's reasoning budget.
