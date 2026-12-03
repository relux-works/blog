---
title: "Smaller Agent Handoffs, More Thinking Tokens"
description: "A2A dialects: 11,081 sessions, five benchmark rounds and a three-way v4 ablation; 768 bare-profile cells, exact Round 5 pass parity, and workload-dependent token costs."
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
while Sender API output, including vendor-reported thinking tokens, rose 95.5%.
The revised core required handoffs to use at most half the source-brief bytes.
The Sender generated more tokens while preparing the shorter message. Removing
the numeric byte target became part of the next revision.

The engineering question is specific: can agents exchange contracts through
familiar notation with less communication and receiver work, while preserving
the constraints needed to complete a task? The evidence combines an anonymized
production corpus of 11,081 sessions with five rounds and a three-way v4
micro-ablation: 768 bare-profile cells in total, comprising 184 in Rounds 1–3,
72 in Round 4, 384 in Round 5, and 128 in the ablation. Rounds 1–3 measure
paired two-agent tasks; Round 4 measures diagnostic observability and overhead;
Round 5 tests hard multi-document coding contracts, including two independent
Receivers sharing one handoff. The ablation compares v3, v4-full, and v4-slim
on selected Round 5 tasks. These experiments do not establish
production rework reductions or a general accuracy advantage.

The harness, conformance suite, and raw evaluation logs live in an internal
repository that has not yet been published publicly.

## Large briefs still left contracts ambiguous

The corpus analysis counted 11,081 sessions,
325,344 substantive messages, 9,825 agent-to-agent handoffs, 1,030,600 tool calls,
and 484.56 million API output tokens. Median handoff size was 29,695 bytes,
compared with 383 bytes for an operator message. These medians describe different
message roles, agent handoffs and operator messages, rather than a before-and-after change.

Among 11,040 sessions with briefs, the prose-only tier (n = 1,176) had a median
brief size of 399 bytes and a 21.60% supervisor-correction rework rate. The
semi-structured tier, with one or two structural primitives (n = 1,277), had a
4,095-byte median and 3.60% rework; the high-structure tier, with at least three
primitives (n = 8,587), had a 34,815-byte median and 5.07% rework. In the Codex
cohort (n = 7,449), prose-only versus lightly structured briefs corresponded to 29.73%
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
tokens per concept for Cyrillic as for ASCII technical text. The 71.5% is the
share of messages containing Cyrillic; the 1.8x estimate applies per concept
and depends on the tokenizer and content. Compact ASCII contracts were therefore a design
candidate; switching notation has to preserve every constraint to be useful.

## Five dialects give each fact a place

A lease contract buried in paragraphs can leave the expiry boundary or error
identity implicit. The v3 core asks the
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
expiry boundary and sentinel error visible. This simplified excerpt has no
measured benchmark result; the full benchmark lease task also includes a `Grace` state:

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
`ops_verify`, the verification context, was primary in only 1.6% of handoffs
but appeared alongside other contexts in 68.0%.
The design folds planned checks into `VERIFY` in delegations and verification status
into `EVIDENCE` on completion claims or reviews, allowing either `CMD | EXIT | RESULT`
or `UNVERIFIED: <reason>`. A sixth dialect would duplicate verification already
attached to delegations or reviews. The core forbids `EVIDENCE:` on forward
handoffs, while requiring it in `[dialect:review]`; a review passed forward
therefore exposes a rule interaction. Receivers must preserve identifiers, bounds, negative
cases, and caller output requirements, including code-only responses.

## The first compression rules made messages larger

V1 expanded handoffs by 22% to 75% over prose in the 16-cell diagnostic round.
One Round 1 pair, with `gpt-6.1-sol` on the lease state-machine task, grew from
4,847 to 7,314 handoff bytes (+50.9%).
The 3,799-byte core forced a `cmd` wrapper plus a `spec` block and added
`EVIDENCE: UNVERIFIED` to forward handoffs. Repeated facts and empty evidence
ceremony consumed the intended savings. Corpus handoffs often combined multiple
dialects; v1 translated that observation into a mandatory multi-block wrapper,
which contributed to the inflation regression.

The comparison used paired bare profiles, without user or workspace instructions.
Control agents received a neutral instruction to communicate in natural technical
prose; treatment agents received exactly the core, without task-specific coaching.
Each Receiver saw the Sender handoff and its task prompt, never the original
ground-truth brief. Control and treatment ran adjacently for the same task,
Sender, Receiver, and repetition. Both agents received their arm's instructions,
so the design evaluates the combined protocol. Sender formatting has no isolated estimate.

The suite maps six task IDs to concrete deliverables: `T1` is a lease state
machine; `T2` is an HTTP gateway protected against server-side request forgery
(SSRF), using a hash-based message authentication code (HMAC); `T3` reviews and
repairs five seeded concurrency bugs; `T4` is a transactional migrator; `T5` is a
vault trust-boundary model; and `T6` is a storage architecture decision record
(ADR). Hidden compiled Go suites contain 39 tests for `T1` through `T4`;
`T5` and `T6` use 22 deterministic invariant/contradiction checks. A failed Receiver gets at
most one repair turn with verifier feedback, without ground truth. Those checks
test bounded contracts and cannot evaluate unrestricted architectural merit.

V1 also exposed a measurement defect. `ExtractGoSources` discarded valid Go
implementations when a model appended `func Test...` inside the same fence.
The corrected extraction strips model-supplied tests while preserving the
implementation for the hidden suite. A parser failure could otherwise masquerade
as a model failure. Diagnostic v1 counts cannot be pooled with the final accuracy
results as if the core and instrument had stayed unchanged.

## A byte budget became a reasoning task

V2 prohibited repeated facts and made one block the default. Across 36 pairs
(72 cells, zero errors), wire bytes fell 41.5% against control (`p < 0.0001`),
Receiver output fell 21.2%, and all 24 compiled-Go pairs passed. Yet the
3,809-byte core also asked for `target <= 50% of source-brief bytes`.
Round 2 recorded Sender API output,
including vendor-reported thinking, rising from 1,950 to 3,812 tokens: +95.5%,
or +1,862 tokens on average (95% CI [+531, +3,494]; `p = 0.0105`; n = 36 pairs).
The total-tokens-per-task metric rose 13.7% (`p = 0.0304`).

Hidden reasoning traces are not directly observable. The spike is attributed to
complying with the byte cap during reasoning; removing that rule in v3 tested
this explanation. The aggregate API counter includes reasoning, so visible
handoff length alone cannot account for generation work. Several rules changed
together, so the round comparison does not isolate the cap's causal effect.

The prose verifiers also needed repair. Bold Markdown, `0 external daemons`,
`REC: A`, and table columns containing `FAIL (FORBIDDEN)` exposed brittle regex
assumptions. These were failures of the measuring instrument. A checker that
misreads a prohibited option as an allowed one cannot support a quality claim.
These `T5` vault-model and `T6` storage-decision verifier fixes were completed
and frozen before Round 3. Round 2 was not re-scored; the verifiers stayed
frozen across Rounds 3 and 4.

## V3 kept the smaller contract and reduced Sender overhead

V3 removed the numeric target and trimmed the core from 3,809 to 2,355 UTF-8
bytes, about 38%; the final core is estimated at 720 tokens. BPE (byte-pair
encoding) token counts here are heuristic estimates. Round 3's 48 complete
pairs produced 96 cells, zero cell errors, and zero unpaired cells. Together,
the three A/B rounds comprise 184 cells, with Round 3 providing the v3
estimates:

| Metric, 48 paired tasks | Prose control | V3 | Change and uncertainty |
| --- | ---: | ---: | --- |
| Mean handoff bytes | 4,345 | 3,051 | -29.8%; difference -1,294, bootstrap 95% CI [-1,653, -963]; p < 0.0001 |
| Estimated handoff BPE tokens | 1,232 | 877 | -28.9%; p < 0.0001 |
| Scannability (automated formatting heuristic, 0 to 100) | 80.0 | 90.5 | +10.5 points; 95% CI [+9.0, +12.0]; p < 0.0001 |
| Sender API output, including thinking | 1,887 | 2,516 | +33.3%, +629 tokens; p < 0.0001 |
| Total tokens per task, including repairs | 27,533 | 27,219 | -1.1%; difference -314, 95% CI [-3,320, +1,877]; p = 0.9021 |
| First-pass success | 44/48, 91.7% | 44/48, 91.7% | McNemar p = 1.00 |
| Final success, at most one repair | 45/48, 93.8% | 47/48, 97.9% | McNemar p = 0.50 |

Continuous metrics use paired sign-flip tests and 10,000 bootstrap resamples,
with seed 42. Compression is statistically supported; the overall total-token
difference is inconclusive. Scannability is an automated formatting heuristic
(0-100) that awards +10 points directly for a `[dialect:*]` tag, alongside points
for headers, tables, fences, and directives. The +10.5-point change therefore
includes a reward for treatment syntax. Human reading speed was not measured.

Total tokens per task sum Sender and Receiver input, cached input, and output
tokens across the initial run and any repair turn. Input dominates the roughly
27.5k total compared with roughly 4.8k combined initial output tokens in control.
Receiver output and latency columns describe the initial Receiver turn.
Raw token sums do not equal billing dollars because input, cached input, and
output have different prices.

Sender output overhead fell from +95.5% in v2 to +33.3% in v3, roughly two-thirds
of the relative overhead. This compares each round against its own control;
the model matrix also expanded. It is not a fixed-model ablation. In the 32
compiled-Go pairs, both arms passed 32/32, while treatment used 28.0% fewer
Receiver output tokens, 22.0% less Receiver latency, and 6.4% fewer reported
total tokens relative to control. Across all tasks, mean Receiver output was
2,951 versus 2,357 tokens (-20.1%), and latency was 41.7 versus 35.5 seconds
(-14.9%). These overall Receiver deltas and the compiled-Go subset deltas
(-28.0%, -22.0%, and -6.4%) are descriptive, with no significance tests reported.
The Go subset and the overall figures have different denominators.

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
The Terra row's -4.5% measures estimated wire tokens.

Isolation has a limitation in both Rounds 3 and 4. Claude used disabled settings
sources and tools; Codex used an isolated home and ignored user rules.
Antigravity, the `agy` CLI running Gemini 4, ran in an empty working directory
with disabled slash commands and `--settings '{}'`. However, `agy --print`
ignored `ANTIGRAVITY_APP_DATA_DIR` for conversation persistence, risking
persisted local state across runs. Workspace-rule isolation does not establish
fully isolated conversation storage.

## Round 4 exposed a model violation, a rule conflict, and a checker bug

Markers exposed both a model rule violation and a conflict between two core
rules, compounded by an overly strict checker. Round 4 applied the bounded method from
[Instruction Markers as Diagnostics](https://relux.works/en/blog/instruction-markers-as-diagnostics/)
to the v3 core. The earlier study compared clean and tagged responses inside a
shared envelope. Adding `clean-bare` measures total overhead against untagged,
envelope-free production dialect output as well as incremental marker overhead.

The design used four cross-vendor pairs across six tasks: `n = 24` matched triples,
72 bare-profile cells, and zero harness errors. Claude, Codex, and Antigravity each
served as both Sender and Receiver. Diagnostic IDs identify three rule families:
`A2A-C*` for Sender core rules, `A2A-D*` for dialect rules, and `A2A-R*` for
Receiver rules. Every triple used these three arms:

| Arm | System core size | Prompt and output format |
| --- | ---: | --- |
| `clean-bare` | 2,355 B | Exact untagged production `CORE.md` v3; no envelope |
| `clean-enveloped` | 2,600 B | `<<<SEG>>>`, without rule IDs |
| `tagged-enveloped` | 2,880 B | `<<<SEG rules="...">>>`, with 10 reversible IDs: `A2A-C1..C3`, `A2A-D1..D5`, `A2A-R1..R2` |

The production v3 core was pinned to SHA-256
`ab1bfec876e0327b4927118ba9b1af8d7dbf8a4de7f614ca8d46de387d7bd2d8`.
The harness concatenated returned segments before passing handoffs to Receivers
or deliverables to verifiers. Each failed Receiver had at most one repair turn.

The tagged arm produced 46 valid enveloped outputs: 24/24 Senders and 22/24
Receivers. `gpt-6-luna` broke the Receiver envelope on `T2` and `T3`; those outputs
are excluded from citation counts. The valid outputs emitted 159 citations
(99 Sender, 60 Receiver), zero unknown IDs, and zero empty-link abstentions.
Every valid response used exactly one segment covering its entire answer.
`clean-enveloped` Receivers kept 24/24 valid envelopes, so both `gpt-6-luna`
envelope failures occurred only when markers were added (`tagged-enveloped`: 22/24).

`A2A-C1` means "One fact, one slot": state each identifier, sentinel, limit,
and edge case once, dropping backstory and filler. Its 24/24 compatible handoffs
passed only the checker's length proxy, handoff bytes <= source bytes;
that result does not by itself prove zero duplicate facts. `A2A-C2`, one dialect
block by default, was compatible in 24/24 responses under the block-count check.
All four Senders chose `spec` for the Go gateway deliverable (`T2`).
On the transactional migrator (`T4`), Claude and Gemini chose `spec`,
while the two Codex Senders chose `cmd`. That 2-2 split made `A2A-D3` (`cmd`)
the rarest dialect citation, at 2/24 Sender responses.

The checker flagged three of 121 in-role citations, but only one is a clean
model contradiction. All four Senders used `[dialect:review]` for the concurrency
review (`T3`). Two, `gemini-4-neon-high` and `gpt-6.1-sol`, cited `A2A-C3` while
emitting `EVIDENCE: UNVERIFIED`. `A2A-C3`, "No false completion claims",
forbids `EVIDENCE:` on forward handoffs
while allowing evidence, including `UNVERIFIED: <reason>`, on completion claims
and reviews. The review dialect also requires `EVIDENCE:`. The checker rejected
any `EVIDENCE: UNVERIFIED` substring across all dialects, without exempting
reviews. These two flags exposed the rule interaction and an overly strict
checker. In the vault trust-boundary task (`T5`), Receiver `claude-opus-5-5`
cited `A2A-R1`, requiring every handoff constraint to hold, while failing
`FORBIDDEN` constraints. That is the one clean model contradiction.

Cross-role leakage accounted for 38/159 citations (23.9%). Senders cited Receiver
rules 13/99 times, all from Codex: eight from `gpt-6.1-terra`, five from
`gpt-6.1-sol`. Receivers cited Sender rules 25/60 times across all four Receiver
models, concentrated on `A2A-C1` (12), `A2A-C2` (7), and the prose tasks `T5`
and `T6`. Both roles read the same ten-rule core; a citation still needs checking
against the rule's role and the returned text.

The three arms also separated envelope overhead from marker-and-citation overhead.
The table reports paired API output-token and latency changes across 24 triples;
output counters include vendor-reported thinking/reasoning tokens where providers
bill them as output. Continuous-metric p-values use paired sign-flip tests.

| Role | Comparison | API output-token change | Latency change |
| --- | --- | --- | --- |
| Sender | Envelope: `clean-bare` to `clean-enveloped` | -1.6%; p = 0.7111 | -1.2%; p = 0.7080 |
| Sender | Markers: `clean-enveloped` to `tagged-enveloped` | +32.0%, +925.5 tokens; p = 0.0003 | +19.6%; p = 0.0008 |
| Sender | Total: `clean-bare` to `tagged-enveloped` | +29.8%, 2,940 to 3,817 tokens; p = 0.0002 | +18.1%; p = 0.0004 |
| Receiver | Envelope: `clean-bare` to `clean-enveloped` | +16.0%, +397.8 tokens; p = 0.0039 | +12.0%; p = 0.0045 |
| Receiver | Markers: `clean-enveloped` to `tagged-enveloped` | +29.2%; p = 0.2265 | +17.5%; p = 0.4589 |
| Receiver | Total: `clean-bare` to `tagged-enveloped` | +49.8%, 2,487 to 3,726 tokens; p = 0.0237 | +31.6%; p = 0.0228 |

Total tokens per task rose 7.5% overall (`clean-bare` to `tagged-enveloped`;
`p = 0.2086`, not significant). Handoff wire bytes fell 4.2% for the marker
increment (`clean-enveloped` to `tagged-enveloped`; `p = 0.0297`) and 2.3%
overall (`p = 0.1432`, not significant).

The Sender envelope delta was statistically inconclusive; the marker-and-citation
increment was significant. Receiver marker overhead was vendor-skewed and
inconclusive in aggregate. Against `clean-bare`, Gemini 4 had the largest
API-output surges including thinking: +38.0% for Sender `gemini-4-neon-high`,
and +96.1% for Receiver `gemini-4-argon-high`, whose latency rose 81.8%.
Claude Opus 5.5 added 24.2% Sender and 6.1% Receiver output tokens. Codex token
deltas ranged from +3.2% to +21.1%, yet Codex produced all 13 Sender cross-role
citations and both Receiver envelope failures (`gpt-6-luna`). Each pair contributed
six tasks, so these vendor differences remain small-sample observations.

Stripping both markers and envelopes, from `tagged-enveloped` back to `clean-bare`,
restored the production baseline's lower output and latency. Final pass was
24/24 (100.0%) for both clean arms, versus 22/24 (91.7%)
for `tagged-enveloped`. McNemar `p = 0.5000` is non-significant at `n = 24`;
this observed recovery does not establish a general quality advantage.

The original checker marked 118/121 in-role citations compatible, flagged two
review/evidence interactions, and caught one model contradiction. Compatibility
establishes alignment with those checks only, including the length proxy.
Causal provenance, chain-of-thought access, and precision/recall
remain unsupported; the full negative candidate universe is unlabeled. With one
segment per valid response and zero abstentions, the study measures response-level
alignment, with no span-level attribution. Markers belong solely in disposable,
SHA-256-pinned evaluation copies and never in production `CORE.md`.

## Round 5 broke the Go ceiling below the flagship tier

Round 3's 32/32 Go result in both arms left hard-engineering failure modes
invisible. Round 5 kept v3 and replaced short briefs with 11–22 KB chronological
multi-document threads: a superseded Draft RFC v1, an incident postmortem,
a bilingual dated review with overrides, and a release-freeze sign-off.
The six tasks cover a lease/fencing state machine (`T7`), authenticated wire
frames (`T8`), a concurrent dependency DAG (`T9`), an answer-key-free three-file
write-ahead log (WAL) bug hunt (`T10`), independent producer/consumer wire
implementations (`T11`), and a capability gate with exhaustive 512-combination
refusal precedence (`T12`). The frozen suite contains 104 hidden
`go test -race` tests and kills 84 deliberate mutants. In `T11`, one Sender
handoff drives two independent Receivers whose code is compiled together.

The fully balanced matrix contains 16 Claude/Codex Sender–Receiver combinations
across `T7..T12`, with two repetitions: 192 paired comparisons, 384 clean runs,
exactly 32 pairs per task, zero errors, zero unpaired runs, and zero duplicate
keys. Run A paused at 135/240 during a temporary Anthropic OAuth 403 outage,
then resumed cleanly to 240/240 with zero errors. Run B added 144 non-overlapping
Codex runs. Each failed Receiver had at most one repair turn.

Aggregate pass rates matched exactly. Here `b` counts Control-only successes
and `c` counts Treatment-only successes; pass@1 means first-pass success.

| Cohort | Pairs | Pass@1, Control -> v3 | Final, Control -> v3 | McNemar p, first / final |
| --- | ---: | --- | --- | --- |
| All | 192 | 173/192 -> 173/192 (90% -> 90%); b=12, c=12 | 188/192 -> 188/192 (98% -> 98%); b=4, c=4 | 1.0000 / 1.0000 |
| Claude-involved | 108 | 101/108 -> 101/108 (94% -> 94%) | 107/108 -> 105/108 (99% -> 97%) | 1.0000 / 0.6250 |
| Codex-only | 84 | 72/84 -> 72/84 (86% -> 86%) | 81/84 -> 83/84 (96% -> 99%) | 1.0000 / 0.6250 |

Round 5 economics differed from Round 3. Across 192 pairs,
wire bytes fell 18.5%, from 8,430 to 6,874 B (`p < 0.0001`). Sender API output,
including reasoning, rose only 2.6%, or 105 tokens (`p = 0.2339`, not significant).
The relative output overhead was 12.8 times smaller than Round 3's +33.3%;
the tasks and model matrix changed, so this is a cross-round comparison.
Receiver output fell 4.2%, or 290 tokens (`p = 0.0353`), while total tokens
fell 1.9% (`p = 0.3533`, not significant). Scannability rose 8.3%, from 84.1
to 91.0 (`p < 0.0001`), under the same formatting heuristic that rewards tags.

Claude Senders (`n = 60`) reduced wire bytes 31.1% (`p < 0.0001`), with a
1.2% Sender latency increase (`p = 0.6795`, not significant). Codex Senders
(`n = 132`) reduced bytes 9.3% (`p < 0.0001`), but Sender latency increased
8.5% (`p < 0.0001`). Aggregate parity also conceals capability differences:

| Sender -> Receiver tier | Pairs | Pass@1, Control -> v3 | McNemar p | Final, Control -> v3 |
| --- | ---: | --- | --- | --- |
| Flagship -> Flagship | 72 | 72/72 -> 71/72 (100% -> 99%) | 1.0000 | 100% -> 100% |
| Flagship -> Mid/Fast | 60 | 55/60 -> 57/60 (92% -> 95%) | 0.7266 | 98% -> 100% |
| Mid Senders | 36 | 25/36 -> 27/36 (69% -> 75%; +6 pp) | 0.7744 | 92% -> 92% |
| Fast Senders | 24 | 21/24 -> 18/24 (88% -> 75%; -12.5 pp) | 0.2500 | 100% -> 96% |

These are descriptive tier differences; final-pass tier p-values were not
reported. Flagship models here are `claude-opus-5-5`, `gpt-6.1-terra`, and
`gpt-6.1-sol`. Their 72 pairs used 8.9% fewer Receiver output tokens, or 684
tokens (`p = 0.0145`). Mid Senders, `claude-sonnet-5-5` and `gpt-6-luna`,
raised the first-pass check fraction from 0.80 to 0.91. Code audits found that
Control prose from `gpt-6-luna` collapsed 17–21 KB briefs into 1.8–3.2 KB
summaries, while v3 `[dialect:spec]` handoffs preserved declarations. Such omissions caused three of four
permanent Control failures. On `gpt-6-luna -> gpt-6-astra` (`n = 12`),
pass@1 rose from 58% to 83% and final success from 83% to 100%; pair-level
significance was not reported. Fast Sender `gpt-6-astra` had three Control-only
first-pass successes and zero Treatment-only successes, all on
`gpt-6-astra -> gpt-6-luna` (`b=3`, `c=0`, `p = 0.2500`). Its 24 pairs still
reduced Receiver output 9.2% (`p = 0.0075`) and latency 7.4% (`p = 0.0259`).

Equal aggregate failures hid a changed failure mix. These counts cover 192
pairs; they are code-audited categories, without category-level significance tests.

| Failure category | First pass, Control -> v3 | Final, Control -> v3 |
| --- | --- | --- |
| `compile_error` | 10 -> 6 | 3 -> 1 |
| `dropped_invariant` | 5 -> 3 | 1 -> 3 |
| `error_precedence` | 3 -> 6 | 0 -> 0 |
| `concurrency_race` | 0 -> 3 | 0 -> 0 |
| `forbidden_behavior` | 1 -> 1 | 0 -> 0 |

The `concurrency_race` label denotes stress-test failures; neither arm emitted
`WARNING: DATA RACE` across the 384 runs.

In `T7`, the table guard `Supplied duration <= 0` led a `gpt-6-luna` Receiver
to write `if ttl != 0 && ttl <= 0`, accepting zero TTL on operations requiring
a positive duration. All four audited Treatment runs on the two affected
routes failed first pass. In `T9`, Sender `gpt-6-luna` selected `[dialect:cmd]`
instead of `[dialect:spec]`, omitted `RegisterRoot` active-head creation, and
the Receiver failed 15/22 checks. In `T12`, sequential step tables invited
short-circuit interpretation of ranked refusals; `error_precedence` failures
across `T7`/`T12` doubled from three to six.

The source-attached WAL review (`T10`, `n = 32`) passed 100%/100% on first
attempt while adding 5.0% total tokens (`p < 0.0001`): the Receiver already
held all three source files. The producer/consumer task (`T11`, `n = 32`)
finished with 63/64 (98.4%) interoperable dual-Receiver builds across both arms,
32/32 Control and 31/32 Treatment, while handoff tokens fell 24.7%.
Six of seven first-pass failures shared the same `bodyLen > MaxChunkBytes`
comparison between `uint32` and `int`. The fan-out compression delta is
descriptive; its p-value was not reported. Literal predicates and shared types
became concrete revision targets alongside dialect selection and refusal ranking.

## Five inline fixes reduced the larger v4 core's output tax

The expanded v4 candidate repaired precedence failures while making Sender
output more expensive. The three-way micro-ablation compared v3 (2,355 B),
v4-full (3,284 B, +929 B), and v4-slim (2,692 B, +337 B). Its 128 new clean
bare-profile runs comprise 38 v4-full paired comparisons and 26 v4-slim pairs,
with zero cell errors. V3 results reuse the corresponding Round 5 slices.
Each new pair includes its own prose Control, so Control outcomes can vary.

The common hardest slice contains 18 comparisons: `gpt-6-astra -> gpt-6-luna`,
`claude-sonnet-5-5 -> gpt-6-luna`, and `gpt-6-luna -> claude-sonnet-5-5`
across `T7`, `T9`, `T12`, with two repetitions. All deltas below compare
each variant with its own Control; continuous-metric p-values use paired
sign-flip tests. Unreported p-values leave descriptive comparisons.

| Variant, n = 18 each | Pass@1, Control -> Treatment; McNemar p | Final, Control -> Treatment | Handoff bytes | Sender output | Total tokens |
| --- | --- | --- | --- | --- | --- |
| v3 | 61% -> 44% (-17 pp); p = 0.51 | 94% -> 83% | -10.6%; p = 0.062 | +3.3%; p = 0.39, not significant | -2.8% |
| v4-full | 61% -> 78% (+17 pp); p = 0.45 | 83% -> 100% | +0.1%; p = 0.99 | +18.6%; p = 0.0022 | -7.4% |
| v4-slim | 56% -> 78% (+22 pp); p = 0.29 | 89% -> 89% | -10.5%; p = 0.076 | +5.2%; p = 0.47, not significant | -11.3% |

V3 recorded four `error_precedence` and two `concurrency_race` first-pass
failures on these 18 comparisons; both v4 variants recorded zero of each.
V4-slim reached 78% pass@1 versus v3's 44%, a reported +34 pp; this
between-run difference has no reported significance test. Its `T12` result
rose from v3's 1/6 (17%) to 6/6 (100%), and `astra -> luna` from 2/6 (33%)
to 5/6 (83%). On `luna -> sonnet`, v4-slim achieved 5/6 (83%) versus its
Control's 2/6 (33%); v3 Treatment had 3/6 (50%). These are small-sample
observations. The extended v4-full slice (`n = 30`) reached 73% -> 97% final
success (`b=0`, `c=7`, McNemar `p = 0.0156`), but that final-pass improvement
was not reproduced by v4-slim's 89% -> 89% on the common 18-pair slice.

The flagship check used `claude-opus-5-5 -> gpt-6.1-terra` on `T7`, `T9`,
`T10`, and `T12`, two repetitions each (`n = 8`). Every arm and variant
passed 100% first pass and final. V4-full raised Sender output 35.7%
(`p = 0.0312`), moving the total-token delta from v3's -15.1% to +0.9%
and the `T10` delta from +13.4% to +21.0%. V4-slim preserved lower wire bytes
(-28.3%, `p = 0.0078`), Receiver output (-12.1%, `p = 0.0156`), and Receiver
latency (-11.2%, `p = 0.0312`), with -12.7% total tokens. Sender output
still rose 23.1% (`p = 0.0078`), compared with v3's +17.6% (`p = 0.22`,
not significant), and Sender latency rose 19.0% (`p = 0.0078`), compared
with v3's +15.0% (`p = 0.30`, not significant). At `n = 8`, this check does
not isolate which added rule drove the remaining Sender cost.
V4-slim trimmed `T10` to +10.3% total tokens across two pairs; the total-token
deltas in this flagship check have no reported significance tests.

V4-slim folds five fixes into existing dialect rules: an explicit
`[dialect:spec]` versus `[dialect:cmd]` boundary for API/type/state-machine
contracts; literal code predicates naming exact operations; a separate `RANK:`
list for non-short-circuit precedence; shared constant types alongside wire
widths; and permission to skip review-table boilerplate for small fixes when
the Receiver already holds full source. The +337 B candidate retained the
observed failure-category repairs with less overhead than the +929 B candidate.
The ablation tested these fixes together; it does not isolate any one rule's effect
or establish a universal core-size threshold.

The evaluated 2,692 B v4-slim was promoted verbatim as `CORE.md` v4, apart
from removing `-slim` from the header, yielding 2,687 B. Its SHA-256 is
`c7103c2d7e8391c806fceb90142895855f888922573cc328ff9519072451d691`.
The promoted core passes 34/34 `CONF-001` vectors. Review formatting remains
optional for small source-attached fixes because even the slimmer candidate
retained positive `T10` token overhead.

## Complete prose and short decisions set the boundary

In Round 3, first-pass accuracy stayed at 91.7% in both arms, and the final 93.8% versus
97.9% comparison was not significant (`p = 0.50`). Control Receivers passed all
32/32 compiled-Go tasks using the prose handoffs; treatment Receivers also
passed 32/32. The benchmark mean of 4,345 bytes describes full synthetic briefs;
the corpus median of 399 bytes describes short operator messages in the
prose-only tier. The different roles and mean/median statistics preclude a
like-for-like size comparison. The corpus does not isolate
underspecification as the cause, and the benchmark does not demonstrate that
notation repairs the production failure rates.

Short prose decisions could become more expensive. The storage decision task,
`T6-debate-storage`, passed in both arms across eight pairs but used 8.4% more
reported total tokens under treatment (`p = 0.0078`). The combined threat-model
and decision subset used 12.2% more total tokens, 45.1% more Receiver output,
and 20.8% more Receiver latency, with no significance test reported for these
three subset deltas. The same subset's final pass rose from 81% to 94%:
the vault-model task (`T5`) improved from 5/8 to 7/8 (62% to 88%), accounting
for the entire +2 overall final-pass gain. Even the compiled-Go migrator used 3.3% more
total tokens. The two medium-effort Receiver combinations together had 91.7%
versus 83.3% first-pass success, equal 91.7% final success, and +13.4% total
tokens across 12 pairs. Compression alone is an insufficient deployment gate.

Round 3 left longer contexts and fan-out unmeasured. The corpus prose-only
tier (n = 1,176) had a median of 71 turns; the semi-structured and high-structure
tiers had medians of 61 and 75 turns, respectively. V3 added a mean 629 Sender
output tokens and removed 356 estimated wire tokens per copy.
Two copies would remove about 712 input tokens while incurring the structuring
output cost once. Those token categories have different prices, caching behavior,
and runtime costs; 712 input tokens do not prove repayment of 629 output tokens.
The Round 3 two-agent benchmark did not test that reuse scenario. Round 5's
`T11` measured one handoff read by two independent Receivers, while its overall
total-token change remained inconclusive (`n = 32`, +3.2%, `p = 0.4305`).
The task and pair regressions still prevent a blanket savings claim. The v4
micro-ablation targets selected failures; it does not replace the balanced
192-pair v3 result with a full-matrix v4 estimate.

For deployment, use promoted `CORE.md` v4 with one contract block by default,
state every constraint once, and preserve literal guards, ranked refusals, and
shared constant types. Attach verification evidence or an explicit unverified
status to completion claims and reviews; skip review-table boilerplate for
small fixes when the Receiver already holds full source. Measure Sender output
including reasoning alongside Receiver work on the intended task and reuse
pattern. If an already-terse Sender or a one-shot architecture decision shows a
total-token regression, retain prose for that route. Remove numeric compression
targets from the model's instructions and count bytes in the harness, where
counting cannot consume the model's reasoning budget. Keep diagnostic instruction
markers inside disposable, SHA-256-pinned evaluation runs; strip both markers and
envelopes back to clean untagged text before deployment.
