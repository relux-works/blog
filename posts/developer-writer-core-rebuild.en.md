---
title: "Rebuilding a Writing Core After Judge Overfitting"
description: "A compact writing core improved blinded evaluations after a failed validation campaign, while temporary instruction markers exposed editorial slips and substantial reasoning costs."
slug: "developer-writer-core-rebuild"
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
---

Our `developer-writer` core reached 9,130 bytes while we were arguing that semantic cores should stay compact. During the October 2026 v27 campaign, we kept adding defensive clauses to answer automated judge objections. Five rules consumed 80.7% of the file. The campaign was later recorded as [non-qualifying](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/docs/research/semantic-core-validation-disposition-20261011.md).

That failure put our own [runtime boundary argument](https://relux.works/en/blog/semantic-core-instead-of-phrasebooks/) under pressure: could we rebuild a small writing core that improved strong models without carrying the evaluation system into every writing session? We tested three English and Russian tasks, then used the [instruction-marker methodology](https://relux.works/en/blog/instruction-markers-as-diagnostics/) to inspect rule-to-paragraph links and their cost. The evidence concerns this bounded workload and these model configurations.

## Judge objections had become runtime instructions

The core had grown nearly threefold from roughly 3.1 KB. Rules 1, 5, 6, 11, and 12 occupied about 7.4 KB. The skill entry point reached roughly 4.5 KB, with 71.6% devoted to evaluation routing; another 30 KB evaluation protocol lived inside the runtime skill directory. Taxonomy descriptions duplicated entire rule paragraphs, bringing `taxonomy.json` to 10,253 bytes.

The supporting Python harness reached 228 KB and 4,971 lines, accompanied by an 85 KB, 1,472-line protocol. Its offline tests took roughly 487 seconds, or 1,242 seconds before dead pilot fixtures were removed. Those figures quantify code volume and test duration. Our operational diagnosis was judge overfitting: objections were driving increasingly specific runtime clauses while the validation campaign still failed to qualify.

## A byte budget made the boundary enforceable

The [Go rebuild](https://github.com/relux-works/semantic-cores/commit/ccea3c91c3ee4c396ff0e0b8f18520b78245bf8f) removed all 28 Python files, both large protocols, and the old harness: +6,371 / -20,113 lines, a net reduction of 13,742. A zero-dependency Go 1.25 standard-library CLI replaced the evaluation machinery. Its race-enabled suite, `go test -race -count=1 ./...`, covered 12 packages in about five seconds, roughly 100 times faster than the 487-second legacy suite. This compares the two suites' runtimes; it does not establish equivalent test coverage.

The CLI now enforces size limits through `semcore gate-runtime-plane` and `semcore check`:

| Artifact | Before | Rebuilt | Enforced limit |
| --- | ---: | ---: | --- |
| `CORE.md` | 9,130 bytes | 3,904 bytes | 4,096 bytes |
| `SKILL.md` | About 4.5 KB | 1,280 bytes | 2,048 bytes |
| `taxonomy.json` | 10,253 bytes | 2,908 bytes | 300 runes per description |

The purified [core](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/cores/developer-writer/CORE.md) contains 12 consecutively numbered prose invariants, zero contract IDs, and zero taxonomy keys. The [skill](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/agents/skills/semantic-core-developer-writer/SKILL.md) directory contains no evaluation-harness references. Compactness became a mechanical gate; usefulness still required model evaluation.

## Three rounds exposed what compact rules could still break

The [bare-profile A/B study](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/cores/developer-writer/reports/bare-profile-ab-20261130.md) used a Go HTTP pricing-cache draft, a Russian MCP token-accounting edit, and a Qualcomm Cloud AI 100 bring-up summary. Each writer ran in an ephemeral `0700` directory outside the home directory and Git repositories, with ambient agent environment variables scrubbed. Baseline received one neutral writing instruction; the treatment loaded only `CORE.md`.

Claude Code, Codex CLI, and Antigravity CLI supplied the writers. Rounds 2 and 3 used `claude-opus-5-5`, `gpt-6.1-sol`, and `gemini-4-argon-high`, all at `high` effort. Round 1 instead used `gemini-4-neon-xhigh` at `xhigh`: calls took 3–5+ minutes, and the Russian core arm hit the five-minute timeout. The later rounds standardized effort; Round 1 remained an incomplete, differently configured run.

A/B assignments came from `crypto/rand` and stayed outside judge packets. Two judges, `claude-opus-5-5` and `gpt-6.1-sol`, independently scored each pair across 12 invariants, 0–2 points each, plus prose defects and factual preservation. Nine pairs produced 18 ballots per round; ballots share outputs and are not independent writing trials.

Round 1's 3,570-byte core improved structure but induced robotic provenance stamps such as "by reasoning" and "were supplied". The word policy also lacked Confluence, Jira, Postgres, Redis, SQLite, and canonical Russian MCP. Round 2 removed the stamps and won 16 ballots against two baseline wins at 3,830 bytes. Yet the named-actor invariant fell from 29/36 to 28/36: scope and tradeoff instructions encouraged unsupported extrapolation, including replacing "performance" with "throughput" and inventing untested scope history.

Round 3 tightened Rules 2, 5, and 11: preserve metric names, derive boundaries from the text's actual scope, and avoid repeating identical measurements. The final 3,904-byte core, SHA-256 prefix `0672954ec840`, won 17 ballots against one baseline win, with zero ties. Scores rose from 307/432 to 407/432, a mean gain of 5.56/24; counted prose defects fell from 94 to 48, or 48.9%.

Each writer received 6 ballots across 3 EN/RU tasks at `high`. Arrows show baseline to core; marker results come from the separate experiment below.

| Writer | Core wins | Score /144 (gain) | Judged prose defects | Core facts OK | RU foreign-word violations | Bullet lines | Marker arm vs `clean-prod` |
| --- | ---: | --- | --- | --- | ---: | ---: | --- |
| `codex/gpt-6.1-sol` | 6/6 | 118 → 143 (+25) | 19 → 5; core: 0 on all 3 tasks (Codex judge) | 6/6 | 1 → 0 | 2 → 0 | +41.4% reasoning tokens; 0/36 contradicted links |
| `agy/gemini-4-argon-high` | 6/6 | 92 → 134 (+42, largest lift) | 41 → 24 | 4/6; Codex judge flagged minor extrapolation in both arms on 2 tasks | 5 → 0 | 30 → 0 | Not run in the two-family marker experiment |
| `claude/claude-opus-5-5` | 5/6 | 97 → 130 (+33) | 34 → 19 | 4/6 | 1 → 0 | 37 → 15 | +78.6% thinking tokens, +47.0% USD; all 6 distinct contradicted links across `DW-02`, `DW-06`, `DW-11` |

The models failed differently: Round 1's `gemini-4-neon-xhigh` timed out; `gemini-4-argon-high` made the largest structural and Russian-word-choice gains from baseline bullet soup and calques. Claude gained structure but showed factual extrapolation under scope rules and the largest marker thinking surge. Codex stayed tightest on facts and rule citations.

All 12 invariants improved. Bounded scope gained 18 points, tradeoffs 16, concrete openings 14, and proportional headings 13; the score for naming actors recovered to a +2 delta. Mechanical counts independently showed Russian foreign-word violations falling from seven to zero and bullet lines from 69 to 15, a 78% reduction. [Representative outputs](https://github.com/relux-works/semantic-cores/tree/3bab7ea527f6c0e168095dac3699b3b808f4947a/articles/developer-writer/bare-ab-20261130) preserve the resulting prose.

The remaining baseline win matters. On Claude's Russian edit, the Codex judge preferred baseline 19/24 to core 18/24 because of an unstated order-of-magnitude gloss; the Claude judge gave core +5 on that same pair. Aggregate factual-preservation passes stayed 9/9 for both arms under Claude and 5/9 under Codex. Minor extrapolation sensitivity remained in both arms for the Claude and Antigravity writers. Explicit boundaries also increased word counts. Better rubric scores did not guarantee factual improvement or shorter articles.

## Ninety-six marker bytes changed the work

The [marker experiment](https://github.com/relux-works/semantic-cores/commit/3bab7ea527f6c0e168095dac3699b3b808f4947a) inserted `[DW-01]` through `[DW-12]` into a disposable copy with `semcore markers tag`. The copy reached 4,000 bytes, just 96 extra bytes, and verified byte-for-byte reversibility against the pinned source. Production retained the untagged core.

Three arms separated formatting overhead from marker auditing. `clean-prod` returned ordinary Markdown from the clean core. `clean-seg` used that same core with a segmented JSON envelope and empty `links` arrays. `tagged-seg` used the marked copy and the same envelope, allowing segment-attached rule IDs and exact `source_quote` substrings; empty links remained valid abstentions. Three tasks, two models at `high`, and three arms produced 18 isolated cells.

Structural verification passed 18/18 cells: 73 valid links across six tagged cells and 43 segments, two explicit abstentions, and zero phantom IDs, quote mismatches, cross-arm links, prose leaks, or Russian word-choice violations. Planted negative controls calibrated the checker for those structural failures. Structural validity alone says nothing about editorial correctness.

The [diagnostics report](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/cores/developer-writer/reports/marker-diagnostics-20261201.md) separates Claude thinking tokens from Codex reasoning tokens. Each row averages three calls; USD values are measured Claude costs:

| Model | Arm | Thinking or reasoning tokens | Output tokens | Seconds | USD/call | Words |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `claude-opus-5-5` | `clean-prod` | 2,168 | 3,989 | 38.5 | 0.0937 | 751 |
| `claude-opus-5-5` | `clean-seg` | 2,461 | 4,260 | 40.3 | 0.1007 | 706 |
| `claude-opus-5-5` | `tagged-seg` | 3,873 | 6,026 | 53.1 | 0.1378 | 671 |
| `gpt-6.1-sol` | `clean-prod` | 584 | 1,450 | 45.3 | n/a | 561 |
| `gpt-6.1-sol` | `clean-seg` | 693 | 1,591 | 47.1 | n/a | 556 |
| `gpt-6.1-sol` | `tagged-seg` | 826 | 1,920 | 53.7 | n/a | 523 |

Against production, tagging plus the envelope increased Claude thinking tokens 78.6% and cost 47.0%. Against the envelope-only control, markers added 57.4% thinking tokens and 36.9% cost. Codex reasoning rose 41.4% against production and 19.2% against the envelope control. Output tokens and latency increased monotonically in both families even as article word counts fell. The 96-byte input increase concealed substantial output and reasoning work.

## Zero citations cannot justify deleting a rule

Rules for proportional headings (`DW-07`) and natural target-language wording (`DW-09`) received zero of 73 citations in all six tagged cells. Yet Round 3 showed +13 points for headings, sharply fewer bullets, and zero Russian foreign-word violations. Those whole-core comparisons cannot isolate either rule's causal contribution, but they make zero citations an inadequate deletion criterion. Document-wide structure and negative constraints need not map neatly onto one paragraph. Conversely, the code-example rule appeared only in the code task: four links across two cells.

Independent link review found editorial contradictions beneath the structural pass. Claude classified 72 links as compatible and one as contradicted; Codex classified 68 and five. All 36 Codex-writer links were compatible under both reviewers. All six contradicted judgments concerned distinct Claude-writer segments, including a paragraph claiming an unmeasured design history while citing the rule against inventing such history. Compatibility establishes neither causal provenance nor precision or recall: the unlinked candidate universe remains unlabeled.

Blinded quality review produced 12 ballots. Clean production scored 265/288 (92.0%); reconstructed tagged prose scored 270/288 (93.8%). Both preserved facts on 12/12 ballots and had zero Russian violations; prose defects fell from 37 to 29. Forced tie-breaks favored tagged output 10 to 2, including four equal-score ballots. The numeric gain was five points, about 1.7 percentage points, alongside a 41–79% reasoning-token increase against production.

Per-model scores apply to the measured host and releases; do not carry their ranking across model generations. On a different model roster, run `semcore eval run` on a small representative English/target-language slice before adopting `developer-writer`. Check wall latency and reasoning or thinking spikes at your chosen effort tier, then `semcore gate-word-choice` and bullet/heading counts. Check factual preservation with a blind judge from another model family: scope and tradeoff rules can push verbose models to extrapolate unstated claims.

The practical decision in [semantic-cores](https://github.com/relux-works/semantic-cores) is to keep the compact, untagged core in runtime context and reserve markers for focused editorial diagnosis. Marker auditing exposed real rule-to-prose contradictions, but this small workload gives no reason to pay its production tax on every article. Keep the byte gates, inspect factual slips, and require evidence beyond citation counts before removing a rule.
