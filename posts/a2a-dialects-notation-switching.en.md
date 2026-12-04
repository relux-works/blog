---
title: "Technical Notation Cut Agent Handoffs by 18.5%"
description: "Paired benchmarks across 768 isolated runs test whether coding agents can exchange smaller, clearer contracts using standard technical notation without losing accuracy."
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

When two coding agents split a task, one agent (the Sender) turns requirements, design documents, or review findings into a handoff for another agent (the Receiver) that writes or fixes code. We tested whether a compact rule file could make those handoffs smaller and clearer by directing Senders toward standard technical notation. Across 192 paired comparisons (six hard Go tasks across 16 model pairs and two repeats, pairing plain prose against notation), the rule file cut mean handoff size by 18.5% while aggregate first-pass and final accuracy stayed identical. Results varied across model tiers and task shapes.

The rule file, called a core (`CORE.md`) in our `a2a-dialects` project, asks the Sender to choose a technical form suited to the handoff. Examples include typed signatures and state tables for specifications, Mermaid or PlantUML diagrams for architecture, terse delegation keys for commands, issue tables for code reviews, and option matrices for trade-offs. A one-line header such as `[dialect:spec]` identifies the form. All of these forms already appear throughout model pretraining data.

The table compares version 3 of `CORE.md` (2,355 bytes) with plain prose across all 192 balanced Round 5 pairs. `pass@1` means the Receiver passed all hidden tests on its first attempt; final pass allows up to one rework turn. Continuous figures are per-pair means. Total tokens sum input, cached input, and output tokens across both agents.

| Measure (n = 192 balanced pairs) | Plain prose | Version 3 | Delta (version 3 vs prose) |
| --- | ---: | ---: | ---: |
| `pass@1` (higher is better) | 90% (173/192) | 90% (173/192) | 0 pp (parity) |
| Final pass (higher is better) | 98% (188/192) | 98% (188/192) | 0 pp (parity) |
| Mean handoff size (lower is better) | 8,430 B | 6,874 B | -18.5% (better) |
| Mean Sender API output, incl. reasoning (lower is better) | 3,958 tokens | 4,062 tokens | +2.6% (worse, not statistically significant) |
| Mean Receiver API output (lower is better) | 6,859 tokens | 6,569 tokens | -4.2% (better) |
| Mean total tokens (lower is better) | 44,561 | 43,733 | -1.9% (better, not statistically significant) |

The reductions in handoff size and Receiver output reached statistical significance (p<0.0001 and p=0.0353 respectively). The Sender-output increase (p=0.2339) and total-token drop (p=0.3533) did not.

## Handoffs consume context across agent sessions

In an anonymized internal corpus of 11,081 multi-agent sessions, we found 9,825 agent-to-agent handoffs among 325,344 substantive messages. The median handoff was 29,695 bytes, compared with 383 bytes for a human operator message. The corpus also contained 1,030,600 tool calls and 484.56 million API output tokens.

Messages were frequently bilingual: 71.5% contained Cyrillic text, including 63.0% mixed English and Russian and 8.5% Cyrillic-only. Under English-skewed byte-pair encoding (BPE) tokenizers, Cyrillic carries a steep token-per-character penalty, approximated at roughly 1.8 times as many tokens per concept in our harness's estimator. Despite the engineering work in these sessions, typed code signatures appeared in only 546 messages (0.17%), and diagrams appeared in 40 (0.01%).

We also examined explicit supervisor-correction turns, or rework, across 11,040 sessions with briefs, grouping the briefs by their number of structural primitives. Prose-only briefs with zero primitives accounted for 1,176 sessions, had a median size of 399 bytes, and had a 21.60% rework rate. Semi-structured briefs with one to two primitives accounted for 1,277 sessions, had a median size of 4,095 bytes, and had a 3.60% rework rate. High-structure briefs with three or more primitives accounted for 8,587 sessions, had a median size of 34,815 bytes, and had a 5.07% rework rate. Task mix and session length confound these observational figures, so they do not establish that structure caused the differences.

Our [earlier post on compact semantic cores](https://relux.works/en/blog/semantic-core-instead-of-phrasebooks/) describes the general rule-file design. The `a2a-dialects` harness, conformance suite, and raw evaluation logs live in a private repository that has not yet been published publicly.

## A byte quota increased Sender reasoning costs

Across five benchmark rounds and a follow-up version 4 ablation, we executed 768 isolated runs: 16 in Round 1, 72 in Round 2, 96 in Round 3, 72 in Round 4, 384 in Round 5, and 128 in the version 4 ablation. Every run used a clean bare profile: an empty temporary working directory, no workspace rules or agent profiles, and disabled tool use where applicable. Deterministic Go tests verified coding tasks.

Round 2 exposed a costly optimization target. Version 2 of `CORE.md` (3,809 bytes) instructed Senders to keep handoffs at or below 50% of the source brief's byte length. Mean handoff bytes dropped 41.5% (p<0.0001), but Sender API output, including vendor-reported reasoning tokens, spiked 95.5% (p=0.0105), pushing total tokens up 13.7% (p=0.0304). Senders spent extra reasoning tokens trying to meet the numeric byte quota.

Round 3 removed the quota and trimmed `CORE.md` from 3,809 to 2,355 bytes for version 3. Across 48 paired comparisons covering six tasks, four Go tasks and two architecture or trade-off prose tasks, handoff bytes fell 29.8% (p<0.0001) and Sender API output rose 33.3% (+629 tokens, p<0.0001). Receiver output fell 20.1%, leaving total tokens nearly flat at -1.1% (p=0.90). First-pass accuracy was 91.7% in both arms; final accuracy was 93.8% with prose and 97.9% with version 3 (p=0.50).

All four Round 3 Go tasks hit a 32/32 (100%) ceiling in both arms. On those tasks, version 3 cut Receiver output 28.0%, Receiver latency 22.0%, and total tokens 6.4%. On the architecture decision record prose task, total tokens rose 8.4% (p=0.0078). The coding accuracy ceiling led us to build harder benchmarks before drawing operational conclusions.

## Hard tasks exposed model-pair and orchestration differences

Round 5 introduced six Go concurrency and protocol tasks: a lease state machine with fencing, which rejects stale writers using a monotonic counter; bilingual authenticated wire frames with replay protection; a concurrent directed acyclic graph (DAG) with atomic rollback; a three-file bug hunt across a write-ahead log, index, and compactor with eight seeded bugs and full source attached; a one-to-two fan-out in which one handoff drove independent Receivers building an encoder and decoder in one package; and a bilingual capability gate across 512 refusal-precedence combinations.

Senders had to synthesize four chronologically dated documents: a superseded draft proposal, an incident postmortem, a bilingual design-review thread with explicit overrides, and a release-freeze sign-off. Hidden verification used 104 Go tests run with `-race` and 84 killed single-rule mutants, deliberately broken implementations used to check whether tests catch specific rule violations.

The balanced Round 5 matrix covered seven models in three benchmark tiers: flagship (`claude-opus-5-5`, `gpt-6.1-terra`, `gpt-6.1-sol`), mid-tier (`claude-sonnet-5-5`, `gpt-6-luna`), and fast (`gpt-6-astra`, `claude-fable-5-2`). The 16 Sender/Receiver combinations across six tasks and two repeats produced 192 pairs: 384 clean runs, zero run errors, 32 pairs per task, and 12 pairs per model pair.

Sender costs differed by vendor. Claude Senders (60 pairs) cut handoff bytes 31.1% (11,377 to 7,844 B, p<0.0001) with statistically flat latency (+1.2%, +0.9 s, p=0.6795). Codex Senders (132 pairs) cut handoff bytes 9.3% (7,090 to 6,433 B, p<0.0001) while wall latency rose 8.5% (+4.5 s, p<0.0001). Overall Sender output overhead fell to +2.6%, which was not statistically significant and was roughly 12.8 times smaller than Round 3's +33.3%.

The aggregate 90% first-pass parity contained different tier results:

- Flagship to flagship (72 pairs): `pass@1` moved from 100% to 99%, with 100% final pass in both arms. Handoff bytes fell 22.2% (p<0.0001), and Receiver output fell 8.9% (-684 tokens, p=0.0145), with flat Sender output (+2.3%, p=0.54).
- Flagship to mid-tier or fast (60 pairs): `pass@1` moved from 92% to 95%, final pass from 98% to 100%, and handoff bytes fell 20.8% (p<0.0001).
- Mid-tier Senders (36 pairs): `pass@1` rose from 69% to 75%. For `gpt-6-luna` to `gpt-6-astra` (12 pairs), `pass@1` climbed from 58% to 83% and final pass from 83% to 100%. In the prose control, `gpt-6-luna` sometimes collapsed handoffs into 1.8-3.2 KB summaries that omitted exported identifiers, causing three of the four permanent prose failures. Receiver output rose 11.6% for mid-tier Senders (p=0.0168) because Receivers got complete specifications to implement instead of broken stubs.
- Fast Sender `gpt-6-astra` (24 pairs): `pass@1` dropped from 88% to 75% (p=0.2500). All three regressions happened with `gpt-6-luna` as Receiver, while all 12 pairs with `claude-fable-5-2` passed in both arms. Receiver output fell 9.2% (p=0.0075) and Receiver latency fell 7.4% (p=0.0259).

Task shape also affected the economics. On the source-attached bug hunt (32 pairs), both arms kept 100% accuracy and estimated handoff tokens fell 17.7%, yet total API tokens rose 5.0% (p<0.0001). Formatting a review table added Sender work when the Receiver already held full source files. The estimated handoff-token figure comes from our BPE-aware estimator; it is distinct from UTF-8 byte counts and API token measurements.

On the one-to-two fan-out task (32 pairs), `pass@1` moved from 91% to 88% and final pass from 100% to 97%. The independent encoder/decoder pairs interoperated in 32/32 prose runs and 31/32 version 3 runs. Estimated handoff tokens dropped 24.7%, while total tokens rose 3.2% (p=0.4305, not statistically significant).

## Targeted wording fixes competed for core space

Line-level forensics across the 192 version 3 pairs showed first-pass compile errors falling from 10 to 6 and dropped-invariant failures falling from 5 to 3. Error-precedence failures doubled from 3 to 6, and concurrency stress-test failures rose from 0 to 3, with zero Go `-race` data-race reports.

We traced those regressions to three wording gaps in version 3. Senders sometimes routed API, type, or state-machine handoffs into `[dialect:cmd]` instead of `[dialect:spec]`, dropping rules for the active head, the live tip of a versioned graph, in the concurrent DAG task. Vague English table guards such as `"Supplied duration <= 0"` caused `gpt-6-luna` to write `if ttl != 0 && ttl <= 0` in all four lease runs. Receivers also misread non-short-circuit error priority in ordinary specification tables. Under that rule, every applicable check runs and the highest-priority error must win, rather than returning on the first failure.

We tested two version 4 revisions against fresh prose controls in 128 new isolated runs, alongside version 3's Round 5 results on the same pairs. The runs comprised 38 paired comparisons for `v4-full` (3,284 B), which added 929 B of multi-sentence explanations and new bullets across an extended 30-pair hard slice plus 8 flagship pairs, and 26 paired comparisons for `v4-slim` (2,692 B), which folded the same fixes inline into existing bullets for +337 B across the 18 hardest failing pairs plus 8 flagship pairs.

Both revisions mandated `[dialect:spec]` for API, type, and state-machine handoffs; required literal target-language code guards; introduced a separate `RANK:` priority list; placed shared constant types beside wire widths in `[dialect:arch]`; and made the `[dialect:review]` table optional for small source-attached fixes.

| Variant (size) | Hard 18 `pass@1` (prose -> variant) | Hard 18 precedence / stress errors | Hard 18 handoff / Sender out / Total | Flagship 8 handoff / Sender out / Total |
| --- | ---: | ---: | ---: | ---: |
| `v3` (2,355 B, Round 5) | 61% -> 44% (-17 pp) | 4 / 2 | -10.6% / +3.3% / -2.8% | -30.3% / +17.6% / -15.1% |
| `v4-full` (3,284 B) | 61% -> 78% (+17 pp) | 0 / 0 | +0.1% / +18.6% / -7.4% | -26.4% / +35.7% / +0.9% |
| `v4-slim` (2,692 B) | 56% -> 78% (+22 pp) | 0 / 0 | -10.5% / +5.2% / -11.3% | -28.3% / +23.1% / -12.7% |

The 18 hardest failing pairs covered `gpt-6-astra` to `gpt-6-luna`, `claude-sonnet-5-5` to `gpt-6-luna`, and `gpt-6-luna` to `claude-sonnet-5-5` across the lease, DAG, and capability-gate tasks. Both v4 variants eliminated all four precedence errors and both concurrency stress failures, lifting `pass@1` to 78% (p=0.45 for `v4-full`, p=0.29 for `v4-slim`). Under `v4-slim`, the capability-gate task jumped from 17% (1/6) under `v3` to 100% (6/6), and `gpt-6-astra` to `gpt-6-luna` recovered from 33% (2/6) under `v3` to 83% (5/6), matching prose control. On its extended 30-pair slice, `v4-full` lifted final pass from 73% to 97% (p=0.0156); on the 18-pair slice, `v4-slim` held final pass at 89%, matching its prose control.

Core size affected the choice of revision. The 929 bytes added in `v4-full` erased handoff byte savings on the 18-pair slice (+0.1%, p=0.99) and pushed hard-slice Sender output up 18.6% (p=0.0022). On the eight flagship pairs, `claude-opus-5-5` to `gpt-6.1-terra`, all variants passed 100%, but `v4-full` triggered a 35.7% Sender output spike (p=0.0312) and pushed flagship total tokens to +0.9% versus prose.

Folding the same fixes into +337 bytes in `v4-slim` kept hard-slice Sender output statistically flat (+5.2%, p=0.47) and cut total tokens 11.3%. On the eight flagship pairs, `v4-slim` restored -28.3% handoff bytes (p=0.0078), -12.1% Receiver output (p=0.0156), -11.2% Receiver latency (p=0.0312), and -12.7% total tokens. Flagship Sender output remained +23.1% (p=0.0078, +5.5 pp above `v3`'s +17.6%), and Sender latency remained +19.0% (p=0.0078, +4.0 pp above `v3`'s +15.0%), because writing literal code guards and `RANK:` lists demands precision from the Sender. On the source-attached bug hunt (two flagship pairs), `v4-slim` trimmed total-token overhead from +13.4% for `v3` and +21.0% for `v4-full` to +10.3%, still a net token cost when full source is attached.

We promoted `v4-slim` as version 4 of `CORE.md`. After dropping `-slim` from the header, it measured 2,687 bytes and passed all 34 conformance tests. The promoted core keeps `[dialect:review]` optional for small source-attached fixes and mandatory for multi-file diffs or audits without inline source.

## Diagnostic markers added cost and crossed role boundaries

In Round 4, we tested whether inline rule-citation markers and a segmented text envelope could audit live handoffs. The envelope uses `<<<SEG>>>` blocks carrying rule attributes, building on our [instruction-marker diagnostic method](https://relux.works/en/blog/instruction-markers-as-diagnostics/). The round comprised 24 matched triples across four Claude, Codex, and Gemini pairs on six tasks. Adding both markers and envelopes to version 3 raised mean Sender output 29.8% (2,940 to 3,817 tokens, p=0.0002; Sender latency +18.1%, p=0.0004) and Receiver output 49.8% (2,487 to 3,726 tokens, p=0.0237; Receiver latency +31.6%, p=0.0228).

The `<<<SEG>>>` parser accepted Receiver envelopes in 22 of 24 cases. `gpt-6-luna` broke the format on two tasks only when inline markers were also present. Across 159 citations, zero IDs were invented, but 38 citations (23.9%) crossed role boundaries by citing rules written for the other agent. Of the 121 in-role citations, 118 matched the output and three contradicted it: two Senders cited the rule forbidding `EVIDENCE: UNVERIFIED` while emitting that exact line, and one Receiver contradicted a cited implementation invariant.

Removing markers and envelopes restored valid completions to 24 of 24 and returned token costs to baseline. Production cores stay untagged, and diagnostic markers stay inside disposable evaluation harnesses.

Round 5 and the version 4 ablation cover six Go systems tasks across seven Claude and Codex models; Rounds 2-4 also included architecture and trade-off prose tasks and Gemini models (`gemini-4-neon-high` and `gemini-4-argon-high`). The 18-pair and 8-pair ablation slices are smaller than Round 5's 192-pair matrix, and the production corpus rework rates are observational. A full post-rollout verification of at least 48 pairs will trigger a revert to version 3 or a tier exemption if Claude Sender latency exceeds +15% or `pass@1` regresses by at least five percentage points on any balanced tier.
