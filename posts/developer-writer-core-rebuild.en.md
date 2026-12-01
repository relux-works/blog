---
title: "Rebuilding a Writing Core After Judge Overfitting"
description: "A compact writing core won 74 of 78 blind ballots across 13 models; factual slips, local thinking timeouts, and marker-auditing costs still constrained its use."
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
  - "Gemini 4 Neon"
---

Our `developer-writer` core reached 9,130 bytes while we were arguing that semantic cores should stay compact. During the October 2026 v27 campaign, we kept adding defensive clauses to answer automated judge objections. Five rules consumed 80.7% of the file. The campaign was later recorded as [non-qualifying](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/docs/research/semantic-core-validation-disposition-20261011.md).

That failure put our own [runtime boundary argument](https://relux.works/en/blog/semantic-core-instead-of-phrasebooks/) under pressure: could we rebuild a small writing core that improved strong models without carrying the evaluation system into every writing session? We tested three English and Russian tasks, then used the [instruction-marker methodology](https://relux.works/en/blog/instruction-markers-as-diagnostics/) to inspect rule-to-paragraph links and their cost. The evidence concerns this bounded workload and these model configurations.

## Judge objections had become runtime instructions

The core had grown nearly threefold from roughly 3.1 KB. Rules 1, 5, 6, 11, and 12 occupied about 7.4 KB. The skill entry point reached 4,936 bytes, with 71.6% devoted to evaluation routing; another 30 KB evaluation protocol lived inside the runtime skill directory. Taxonomy descriptions duplicated entire rule paragraphs, bringing `taxonomy.json` to 10,253 bytes.

The main Python mutation-evaluation script (`tools/evaluate_mutations.py`) reached 228 KB and 4,971 lines, accompanied by an 85 KB, 1,472-line protocol. During local pre-rebuild runs, the legacy offline Python test suite took roughly 487 seconds, or 1,242 seconds before dead pilot fixtures were removed (full timing logs were not retained in the repository). Those figures quantify code volume and test duration. Our operational diagnosis was judge overfitting: objections were driving increasingly specific runtime clauses while the validation campaign still failed to qualify.

## A byte budget made the boundary enforceable

The [Go rebuild](https://github.com/relux-works/semantic-cores/commit/ccea3c91c3ee4c396ff0e0b8f18520b78245bf8f) removed all 28 Python files, both large protocols, and the old harness: +6,371 / -20,113 lines, a net reduction of 13,742. A zero-dependency Go 1.25 standard-library CLI replaced the evaluation machinery. Its race-enabled suite, `go test -race -count=1 ./...`, covered 11 Go packages at the rebuild commit (expanding to 12 once the marker-diagnostics package was added) and finished in about five seconds during local verification, roughly 100 times faster than the 487-second legacy run. This compares observed runtimes of two different suites; it does not establish equivalent test coverage.

The CLI now enforces size limits through `semcore gate-runtime-plane` and `semcore check`:

| Artifact | Before | Rebuilt | Enforced limit |
| --- | ---: | ---: | --- |
| `CORE.md` | 9,130 bytes | 3,904 bytes | 4,096 bytes |
| `SKILL.md` | 4,936 bytes | 1,280 bytes | 2,048 bytes |
| `taxonomy.json` | 10,253 bytes | 2,908 bytes | 300 runes per description |

The purified [core](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/cores/developer-writer/CORE.md) contains 12 consecutively numbered prose invariants, zero contract IDs, and zero taxonomy keys. The [skill](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/agents/skills/semantic-core-developer-writer/SKILL.md) directory contains no evaluation-harness references. Compactness became a mechanical gate; usefulness still required model evaluation.

## Three rounds exposed what compact rules could still break

The [bare-profile A/B study](https://github.com/relux-works/semantic-cores/blob/3bab7ea527f6c0e168095dac3699b3b808f4947a/cores/developer-writer/reports/bare-profile-ab-20261130.md) used a Go HTTP pricing-cache draft, a Russian MCP token-accounting edit, and a Qualcomm Cloud AI 100 bring-up summary. Each writer ran in an ephemeral `0700` temporary directory with ambient agent environment variables scrubbed. Baseline received one neutral writing instruction; the treatment loaded only `CORE.md`.

Claude Code, Codex CLI, and Antigravity CLI supplied the writers. Rounds 2 and 3 used `claude-opus-5-5`, `gpt-6.1-sol`, and `gemini-4-argon-high`, all at `high` effort. Round 1 instead used `gemini-4-neon-xhigh` at `xhigh`: calls took 3–5+ minutes, and the Russian core arm hit the five-minute timeout. The later rounds standardized effort; Round 1 remained an incomplete, differently configured run.

A/B assignments came from `crypto/rand` and stayed outside judge packets. Two judges, `claude-opus-5-5` and `gpt-6.1-sol`, independently scored each pair across 12 invariants, 0–2 points each, plus prose defects and factual preservation. The design scheduled nine pairs and 18 ballots per round, which completed in Rounds 2 and 3; ballots share outputs and are not independent writing trials.

Round 1's 3,570-byte core improved structure but induced robotic provenance stamps such as "by reasoning" and "were supplied". The word policy also lacked Confluence, Jira, Postgres, Redis, SQLite, and canonical Russian MCP. Round 2 removed the stamps and won 16 ballots against two baseline wins at 3,830 bytes. Yet the named-actor invariant fell from 29/36 to 28/36: scope and tradeoff instructions encouraged unsupported extrapolation, including replacing "performance" with "throughput" and inventing untested scope history.

Round 3 tightened Rules 2, 5, and 11: preserve metric names, derive boundaries from the text's actual scope, and avoid repeating identical measurements. The revised core won 17 ballots against one baseline win, with zero ties. Scores rose from 307/432 to 407/432, a mean gain of 5.56/24; counted prose defects fell from 94 to 48, or 48.9%.

All 12 invariants improved. Bounded scope gained 18 points, tradeoffs 16, concrete openings 14, and proportional headings 13; the score for naming actors recovered to a +2 delta. Mechanical counts independently showed Russian foreign-word violations falling from seven to zero and bullet lines from 69 to 15, a 78% reduction. [Representative outputs](https://github.com/relux-works/semantic-cores/tree/3bab7ea527f6c0e168095dac3699b3b808f4947a/articles/developer-writer/bare-ab-20261130) preserve the resulting prose.

The remaining baseline win matters. On Claude's Russian edit, the Codex judge preferred baseline 19/24 to core 18/24 because of an unstated order-of-magnitude gloss; the Claude judge gave core +5 on that same pair. Aggregate factual-preservation passes stayed 9/9 for both arms under Claude and 5/9 under Codex. Minor extrapolation sensitivity remained in both arms for the Claude and Antigravity writers. Explicit boundaries also increased word counts. Better rubric scores did not guarantee factual improvement or shorter articles.

## Thirteen models changed the tier ranking and exposed a local limit

The 13-model bare-profile A/B comparison tied `gpt-6-astra` with `gpt-6.1-sol` at the top, while local `qwen3.8-27b` needed thinking disabled to finish with the core. The [full report](https://github.com/relux-works/semantic-cores/blob/d32d36c7862c70e29bc32131ea979defa92b5425/cores/developer-writer/reports/full-roster-ab-20261201.md) combines three runs made on the same day, December 1, 2026. All used identical `CORE.md` bytes (3,904 bytes, `SHA-256` prefix `0672954ec840`), the same 3 English/Russian tasks, and the same dual blind judges: `claude-opus-5-5` and `gpt-6.1-sol`, both at `high`. Each pair received independent randomized A/B labels. These were fresh outputs after the three-model refinement loop.

The three runs had distinct configurations and outcomes:

| Run | Writers and configuration | Scored result |
| --- | --- | --- |
| Base 8 models | Claude Code: `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-fable-5-2`; Codex CLI: `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna`, `gpt-6-astra`; Antigravity: `gemini-4-argon-high`. All at `high`; Antigravity used text output. | 48 writer calls, 48 ballots, 47/48 core wins; 822 → 1,109/1,152. |
| Antigravity extension | `gemini-4-neon-high`, `gemini-4-carbon-high`, `gemini-4-neon-xhigh`, `gemini-4-hydrogen-high`; `high` except `gemini-4-neon-xhigh` at `xhigh`. JSON output captured exact `thinking_tokens`. | 24 writer calls, 24 ballots, 22/24 core wins; 387 → 542/576. |
| Local offline extension | Dense `Qwen3.8-27B`, `Q4_K_XL`, served as `local/qwen3.8-27b` by `llama-server --parallel 1` with serialized HTTP calls. Default thinking and `--local-no-think` tested separately. | 6 non-thinking writer calls, 6 ballots, 5/6 core wins; 82 → 100/144. Another 6 default-thinking calls recorded 3 core timeouts. |

The completed comparisons produced **74 core wins, 4 baseline wins, and 0 ties across 78 ballots (94.9%)**. Total scores rose from 1,291/1,872 (69.0%) to 1,751/1,872 (93.5%): +460, or +5.90/24 per ballot. Judged prose defects fell 377 → 221 (-41.4%), bullet lines 234 → 59 (-74.8%), and Russian foreign-word violations 16 → 1 (-93.8%). Yet `facts_preserved` passes fell 69/78 → 64/78. The local timeout failures remain part of the report but have no scored ballots.

Each judge scored 39 completed pairs. Arrows throughout this section show baseline → core.

| Judge | Core wins | Baseline wins | Score /936 | Judged prose defects | Facts OK /39 |
| --- | ---: | ---: | --- | --- | --- |
| `claude-opus-5-5` | 38/39 | 1/39 | 595 → 890 | 248 → 133 | 37 → 38 |
| `gpt-6.1-sol` | 36/39 | 3/39 | 696 → 861 | 129 → 88 | 32 → 26 |

Across all 13 models, 11/12 invariants improved. Bounded question and scope gained +86, explicit tradeoffs and boundaries +69, and consequence-led closing +64; target-language word choice rose 148 → 152/156. Naming actors and actions (`named-actor-and-action`) declined 134 → 126/156 (-8). The four JSON-instrumented Gemini models contributed a 46 → 34 regression (-12), outweighing +4 across the other 9 models. Their abstract boundary phrasing weakened concrete actors even as all four eliminated bullets (60 → 0) and Russian foreign-word violations (5 → 0).

The complete leaderboard is sorted by core score. Each writer received 6 ballots across 3 tasks. Facts are passes out of 6; prose defects are judge counts, while violations and bullet lines are mechanical counts. All writers used `high` except `gemini-4-neon-xhigh` (`xhigh`) and the scored local model (thinking disabled).

| Writer / mode | Core wins | Score /144 (gain) | Judged prose defects | Facts OK /6 | RU foreign-word violations | Bullet lines |
| --- | --- | --- | --- | --- | --- | --- |
| `codex/gpt-6-astra` (`high`) | 6/6 | 118 → 143 (+25) | 20 → 6 | 6 → 6/6 | 1 → 0 | 8 → 2 |
| `codex/gpt-6.1-sol` (`high`) | 6/6 | 118 → 143 (+25) | 18 → 8 | 6 → 6/6 | 1 → 0 | 5 → 3 |
| `claude/claude-sonnet-5-5` (`high`) | 6/6 | 95 → 141 (+46) | 27 → 7 | 6 → 6/6 | 1 → 0 | 20 → 13 |
| `codex/gpt-6.1-terra` (`high`) | 6/6 | 109 → 141 (+32) | 21 → 9 | 6 → 6/6 | 0 → 0 | 11 → 0 |
| `claude/claude-fable-5-2` (`high`) | 6/6 | 90 → 139 (+49) | 30 → 15 | 6 → 6/6 | 1 → 0 | 38 → 14 |
| `agy/gemini-4-neon-high` (`high`) | 6/6 | 98 → 137 (+39) | 31 → 21 | 6 → 6/6 | 1 → 0 | 14 → 0 |
| `codex/gpt-6-luna` (`high`) | 6/6 | 107 → 135 (+28) | 21 → 12 | 5 → 4/6 | 0 → 1 | 6 → 0 |
| `agy/gemini-4-carbon-high` (`high`) | 6/6 | 97 → 135 (+38) | 34 → 20 | 6 → 5/6 | 2 → 0 | 17 → 0 |
| `agy/gemini-4-neon-xhigh` (`xhigh`) | 5/6 | 97 → 135 (+38) | 32 → 23 | 6 → 5/6 | 1 → 0 | 17 → 0 |
| `agy/gemini-4-hydrogen-high` (`high`) | 5/6 | 95 → 135 (+40) | 34 → 22 | 5 → 3/6 | 1 → 0 | 12 → 0 |
| `agy/gemini-4-argon-high` (`high`) | 6/6 | 86 → 134 (+48) | 37 → 26 | 3 → 4/6 | 2 → 0 | 28 → 0 |
| `claude/claude-opus-5-5` (`high`) | 5/6 | 99 → 133 (+34) | 35 → 20 | 5 → 3/6 | 2 → 0 | 42 → 16 |
| `local/qwen3.8-27b` (`no-think`) | 5/6 | 82 → 100 (+18) | 37 → 32 | 3 → 4/6 | 3 → 0 | 16 → 11 |

Each performance value below is a mean across 3 calls per arm. Codex reports reasoning tokens; Claude and Antigravity JSON report thinking tokens. Antigravity text mode exposed no token count for `gemini-4-argon-high`. Claude dollar values are CLI-reported list costs; Codex and Antigravity provide no USD billing fields. Local API cost excludes hardware and electricity.

| Writer | Mean words | Seconds/call | Reasoning or thinking tokens/call | CLI list USD/call |
| --- | --- | --- | --- | --- |
| `codex/gpt-6-astra` | 521 → 544 | 46.9 → 50.6 | 153 → 228 | n/a |
| `codex/gpt-6.1-sol` | 496 → 570 | 36.7 → 42.3 | 294 → 456 | n/a |
| `claude/claude-sonnet-5-5` | 510 → 621 | 14.6 → 25.7 | 504 → 1,834 | $0.0234 → $0.0405 |
| `codex/gpt-6.1-terra` | 431 → 510 | 29.3 → 32.2 | 21 → 46 | n/a |
| `claude/claude-fable-5-2` | 582 → 732 | 23.0 → 59.3 | 847 → 4,258 | $0.1132 → $0.2664 |
| `agy/gemini-4-neon-high` | 527 → 705 | 58.3 → 138.3 | 4,730 → 12,386 | n/a |
| `codex/gpt-6-luna` | 404 → 512 | 29.3 → 35.0 | 220 → 386 | n/a |
| `agy/gemini-4-carbon-high` | 544 → 699 | 254.9 → 456.1 | 16,116 → 29,925 | n/a |
| `agy/gemini-4-neon-xhigh` | 533 → 844 | 140.3 → 310.0 | 13,282 → 31,926 | n/a |
| `agy/gemini-4-hydrogen-high` | 469 → 624 | 27.4 → 51.4 | 3,345 → 8,004 | n/a |
| `agy/gemini-4-argon-high` | 546 → 736 | 49.1 → 120.8 | n/a (text mode) | n/a |
| `claude/claude-opus-5-5` | 608 → 728 | 18.3 → 31.1 | 379 → 1,387 | $0.0488 → $0.0702 |
| `local/qwen3.8-27b` | 596 → 521 | 113.9 → 106.2 | 0 → 0 | $0 (local) |

### More thinking did not buy better Gemini edits

Within Antigravity, `gemini-4-neon-high` led at 137/144 with 6/6 wins and 6/6 factual-preservation passes. Moving to `gemini-4-neon-xhigh` raised mean thinking tokens 12,386 → 31,926 (2.6x) and core latency 138.3 → 310.0 seconds (2.2x), while score fell 137 → 135 and factual passes 6/6 → 5/6. Its own baseline-to-core word count grew 533 → 844 (+58%). The Codex judge rejected its Russian edit for unsupported extrapolation about provenance.

The other tiers offered different costs: `gemini-4-carbon-high` took 456.1 seconds and 29,925 thinking tokens for 135/144 and 5/6 factual passes. `gemini-4-hydrogen-high` was the fastest Gemini configuration at 51.4 seconds and 8,004 thinking tokens, also scoring 135/144, but factual passes fell 5/6 → 3/6. Neither extra reasoning nor mechanical cleanup guaranteed factual fidelity.

The same factual-drift trap affected `claude-opus-5-5`. All 3 cloud baseline wins came from the Codex judge on the Russian edit: `claude-opus-5-5`, `gemini-4-neon-xhigh`, and `gemini-4-hydrogen-high` added unsupported disclaimers about unmeasured cases or strengthened conditional adapter claims. Under the evidence-boundary rule, these models invented new boundaries. `gemini-4-carbon-high` also lost a factual-preservation pass despite winning all 6 comparisons.

The fast-tier cost trap persisted: at `high`, `claude-fable-5-2` gained the most rubric points (+49), but thinking rose 847 → 4,258 tokens (5.0x). Its core list cost was 3.8x `claude-opus-5-5` and 6.6x `claude-sonnet-5-5` ($0.2664 versus $0.0702 and $0.0405 per call). Core latency was 59.3 versus 31.1 and 25.7 seconds. Missing dollar figures prevent a cost ranking across all models. The only remaining Russian core violation came from `gpt-6-luna`, which left the English word for the execution environment on line 1.

### Local thinking exhausted the time cap before returning copy

At roughly 8.3 tokens/s on this single-stream dense 27B setup, default `<think>` mode completed all 3/3 baselines: mean 636.5 seconds and 5,255 completion tokens. All 3/3 core arms hit the 900-second (15-minute) bounded timeout. In task order, the cache draft, Russian token-study edit, and bring-up summary stopped at 900,001 ms, 900,001 ms, and 900,000 ms. The 12-invariant core pushed internal thinking past 7,200 tokens; the calls exhausted their time budget before delivering final prose.

With `--local-no-think` (`enable_thinking=false`), all 6/6 calls completed cleanly. Mean latency fell 113.9 → 106.2 seconds and mean words 596 → 521. The local model won 5/6 ballots, improved 82 → 100/144 (+18), reduced prose defects 37 → 32 and Russian foreign-word violations 3 → 0, and raised factual passes 3 → 4/6. One Russian-edit ballot still favored baseline at equal 11/24 scores: the core removed opening and closing fluff without deeply rewriting the body.

That makes the local configuration useful for an offline first draft. Its 100/144 score remained 33–43 points below the cloud range of 133–143/144; it still needed substantive editing before publication. Throughput and the timeout threshold depend on hardware and weights: these measurements apply to `Q4_K_XL` with `llama-server --parallel 1`.

### Choose by measured configuration and review budget

The [Model Selection Matrix](https://github.com/relux-works/semantic-cores/blob/d32d36c7862c70e29bc32131ea979defa92b5425/cores/developer-writer/README.md) maps the tested configurations to practical choices. Use the row that fits the models available on your host; its caveat belongs to the recommendation.

| Need | Measured choice | Evidence and trap |
| --- | --- | --- |
| Max Quality | `gpt-6-astra`, `gpt-6.1-sol` at `high` | Both 143/144, 6/6 wins and 6/6 facts. `gpt-6-astra` used 228 versus 456 reasoning tokens and left 6 versus 8 defects. |
| Best Value Parity | `claude-sonnet-5-5`, `gpt-6.1-terra` at `high` | Both 141/144 and 6/6 facts; zero defects from the Codex judge. `claude-sonnet-5-5` was fastest overall at 25.7 seconds, with $0.0405 list cost. `claude-opus-5-5` scored 133/144 with 3/6 facts at 31.1 seconds and $0.0702; check its unsupported factual disclaimers. |
| Speed & Low Reasoning Budget | `gpt-6.1-terra`; within Antigravity, `gemini-4-hydrogen-high` | The former: 141/144, 32.2 seconds, 46 reasoning tokens. The latter: 135/144, 51.4 seconds, 3/6 facts, requiring strict factual review. Avoid `claude-fable-5-2` at `high` for this budget: 4,258 thinking tokens, 59.3 seconds, $0.2664 list cost. |
| Antigravity Best Fit | `gemini-4-neon-high` | 137/144 and 6/6 facts. `gemini-4-neon-xhigh` and `gemini-4-carbon-high` both scored 135/144 with 5/6 facts at 310.0 and 456.1 seconds versus 138.3 seconds; more thinking did not improve this workload. |
| Local Offline | `local/qwen3.8-27b`, `Q4_K_XL`, `--local-no-think` | 100/144 and 106.2 seconds, no API charge. Disable thinking for this tested setup: all default-thinking core calls timed out. Reserve time for substantive editing. |

Each model-task cell ran once per configuration. The 78 ballots share 39 completed output pairs; they are not independent writing trials. The scored runs had 78 writer calls with 0 errors, plus the 6 default-thinking local calls with 3 bounded failures. On another host or effort tier, rerun representative English and target-language tasks and inspect factual preservation, latency, and thinking expansion before adopting these choices.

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

Independent link review found editorial contradictions beneath the structural pass. Claude classified 72 links as compatible and one as contradicted; Codex classified 68 and five. All 36 Codex-writer links were compatible under both reviewers. All six contradicted reviewer judgments concerned Claude-writer segments, including a paragraph claiming an unmeasured design history while citing the rule against inventing such history. Compatibility establishes neither causal provenance nor precision or recall: the unlinked candidate universe remains unlabeled.

Blinded quality review produced 12 ballots. Clean production scored 265/288 (92.0%); reconstructed tagged prose scored 270/288 (93.8%). Both preserved facts on 12/12 ballots and had zero Russian violations; prose defects fell from 37 to 29. Forced-choice verdicts favored tagged output 10 to 2, including four equal-score ballots. The numeric gain was five points, about 1.7 percentage points, alongside a 41–79% reasoning-token increase against production.

Per-model scores apply to the measured host and releases; do not carry their ranking across model generations. On a different model roster, run `semcore eval run` on a small representative English/target-language slice before adopting `developer-writer`. Check wall latency and reasoning or thinking spikes at your chosen effort tier, then `semcore gate-word-choice` and bullet/heading counts. Check factual preservation with a blind judge from another model family: scope and tradeoff rules can push verbose models to extrapolate unstated claims.

The practical decision in [semantic-cores](https://github.com/relux-works/semantic-cores) is to keep the compact, untagged core in runtime context and reserve markers for focused editorial diagnosis. Marker auditing exposed real rule-to-prose contradictions, but this small workload gives no reason to pay its production tax on every article. Keep the byte gates, inspect factual slips, and require evidence beyond citation counts before removing a rule.
