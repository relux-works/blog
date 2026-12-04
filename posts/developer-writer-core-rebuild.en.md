---
title: "Our LLM Writing Rules Won Automated Tests but Lost Human Readers"
description: "How blind human reviews exposed why a writing rule file that won 74 of 78 automated ballots still produced insider prose, and how we rebuilt both the evaluation and the rules."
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
  - "Gemini 4 Neon"
---

We rebuilt the compact prompt rule files that guide language models writing our technical posts after a version that won 74 of 78 automated ballots against a no-core baseline still produced articles outsiders struggled to read. We call these files *semantic cores*. Ours had stripped out familiar AI clichés, but its rules and judges rewarded defensive hedging and strict terminology filters while leaving readers to guess unexplained project names and figures.

A semantic core stays under 4 KB in the prompt, while evaluation scripts and test cases stay outside runtime context. Our [earlier post on semantic cores](https://relux.works/en/blog/semantic-core-instead-of-phrasebooks/) explains that separation. We tested a replacement general writing core, `writer` v1.0, against our old technical core, `developer-writer`, and a no-core baseline. The pilot covered 81 isolated articles: 27 per arm across nine English and Russian tasks and three writer models. Two judges from different model families scored each article, producing 54 ballots per arm. A cold-reader pass required a clear title, immediate opening orientation, zero unexplained jargon, and natural prose without audit-memo stiffness.

| Pilot measure (27 articles per arm) | No core | Old technical core | New writing core v1.0 | New vs old |
| --- | ---: | ---: | ---: | ---: |
| Cold-reader pass (54 judge ballots) | 8/54 (14.8%) | 10/54 (18.5%) | 15/54 (27.8%) | +9.3 pp (better) |
| Facts preserved (54 judge ballots) | 37/54 (68.5%) | 24/54 (44.4%) | 36/54 (66.7%) | +22.2 pp (better) |
| Both checks passed (54 judge ballots) | 7/54 (13.0%) | 5/54 (9.3%) | 11/54 (20.4%) | +11.1 pp (better) |
| Audit-memo stiffness flags (54 ballots, lower is better) | 9 | 32 | 7 | -25 (better) |
| Invented caveat or scope flags (54 ballots, lower is better) | 12 | 41 | 7 | -34 (better) |
| AI cliché flags (54 ballots, lower is better) | 31 | 7 | 20 | +13 (worse) |
| Antithesis pattern hits (27 articles, lower is better) | 9 | 11 | 5 | -6 (better) |
| Dashes per 1,000 non-whitespace chars (27 articles, lower is better) | 1.24 | 1.10 | 0.39 | -0.71 (better) |

The new core more than doubled the old core's combined pass rate. It also led both baselines in Russian fact preservation at 70.0% (21/30 ballots, against 63.3% without a core and 43.3% with `developer-writer`). Two trade-offs showed up immediately: `writer` v1.0 drew more AI cliché flags than the old core and preserved facts in one fewer ballot than writing with no core. Two subsequent blind human reviews led to two more revisions.

## The rules grew around the judges

In October 2026, our `developer-writer` rule file had grown from roughly 3.1 KB to 9,130 bytes as we added defensive clauses whenever an automated judge objected. Five of its 12 rules consumed about 7.4 KB (80.7% of the file). We eventually closed that validation campaign as [non-qualifying](https://github.com/relux-works/semantic-cores/blob/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/docs/research/semantic-core-validation-disposition-20261011.md).

Evaluation plumbing had also crept into files loaded at runtime. The agent skill file reached 4,936 bytes, most of it routing evaluation work. A 30 KB evaluation protocol sat inside the runtime skill directory, and the evaluation criteria catalogue duplicated full rule paragraphs up to 10,253 bytes. The Python mutation harness reached 228 KB and 4,971 lines. In local runs before the rebuild, its offline test suite took about 1,242 seconds before we pruned unused pilot fixtures and roughly 487 seconds afterward. Full historical timing logs were not retained in the repository.

We replaced the Python stack with a command-line tool built on the Go standard library, with no external dependencies. The [rebuild commit](https://github.com/relux-works/semantic-cores/commit/ccea3c91c3ee4c396ff0e0b8f18520b78245bf8f) deleted all 28 Python files and both large protocols, cutting a net 13,742 lines and bringing local Go test runs down to roughly five seconds. An automated size check on files loaded into prompts now enforces hard caps: `CORE.md` dropped from 9,130 to 3,904 bytes (4,096-byte limit), `SKILL.md` from 4,936 to 1,280 bytes (2,048-byte limit), and the criteria catalogue from 10,253 to 2,908 bytes.

That cleaned 3,904-byte core won 74 of 78 blind head-to-head ballots (94.9%) against a no-core baseline across 13 models and three English and Russian tasks. Two judges scored each pair out of 24 rubric points, giving each model 144 possible points across six ballots. Even in that automated sweep, fact-preservation ballots slipped from 69/78 without a core to 64/78 with the core. Per-model scores split sharply: `gpt-6-astra` and `gpt-6.1-sol` reached 143 of 144 rubric points, while `claude-opus-5-5` scored 133/144 and passed the fact check on only 3/6 judge ballots. On the local `qwen3.8-27b` model with thinking enabled, all three core runs hit the 900-second timeout cap while baseline runs completed. Turning thinking off let it finish at 100/144 and win five of six ballots. Full numbers sit in the [13-model roster report](https://github.com/relux-works/semantic-cores/blob/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/cores/developer-writer/reports/full-roster-ab-20261201.md).

We also measured the cost of live rule tracking in an 18-run diagnostic experiment. It placed inline rule tags, `[DW-01]` through `[DW-12]`, inside a segmented text envelope, building on our [instruction-marker diagnostic post](https://relux.works/en/blog/instruction-markers-as-diagnostics/). On Claude Opus 5.5, combining tags with the envelope increased thinking tokens 78.6% and per-call cost 47.0% over plain production output. Isolating the tags against the same envelope without tags still added 57.4% thinking tokens and 36.9% cost. The [marker-diagnostics report](https://github.com/relux-works/semantic-cores/blob/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/cores/developer-writer/reports/marker-diagnostics-20261201.md) has the results. Inline tags stayed outside production prompts.

## A human reader found the missing rule

Shortly after that 94.9% automated win, our co-founder read three recently published posts cold, without holding our internal project context in mind. The familiar AI clichés were gone, but the prose still read like insider shorthand.

Articles opened on internal project names and byte counts before explaining what the project did. Titles used private shorthand. Follow-up posts dropped the reader into the middle of a series without a brief factual bridge. Ordinary measurements attracted repetitive disclaimers, and Russian engineering terms came out as stiff literal translations.

Our automated rubric had rewarded what we had written into `developer-writer`. Five of its 12 rules policed epistemic caution, scope disclaimers, and accounting. Zero rules required orienting a cold reader in paragraph one, writing a plain title, or bridging a continuation.

Our strict Russian foreign-word filter exposed the same blind spot at the word level. It penalized terms Russian engineers use daily, including `рантайм` (runtime) and `промпт` (prompt). Models routed around the filter with purist calques such as `испытательная обвязка` (literally "trial strapping"), passing the rule while sounding unnatural to engineers.

## Testing without a model answer

To test a fix without creating another judge-overfitting loop, we built a [four-stage evaluation harness](https://github.com/relux-works/semantic-cores/blob/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/cores/writer/EVAL-SPEC.md) in Go with zero gold exemplar articles for models to imitate.

Stage 1 uses a cold-reader judge from a different model family than the writer, with zero access to the source brief. One stateless call reads only the title and an opening slice of 40 to 140 words to check whether an outsider immediately grasps the topic and stakes. A second call reads the whole article for unexplained terms, reader drop-off, hedging, voice defects, and genre fit, scored from 1 to 5. Stage 2 gives a fact-checker judge from a different model family the source brief to verify quotes against nine defect classes, including invented caveats, invented facts, altered values, broken comparisons, dropped conditions, and material omissions. Stage 3 runs deterministic checks for dash density, list share, bounded English and Russian antithesis patterns, and a two-direction terminology list that permits established practitioner loanwords while flagging corporate slang and purist calques. Stage 4 exports randomized Markdown packets stripped of arm, model, and score metadata for blind human review, keeping unblinding keys outside Git.

Before running the pilot, we calibrated both judge families, `claude-opus-5-5` and `gpt-6-astra`, on minimal positive and negative pairs testing prompt-injection overrides, Russian loanwords versus calques, derived arithmetic, and glosses supported by the brief. Both judges passed 20 of 20 checks (40/40 total).

We then ran the 81-article, 162-ballot three-arm pilot with zero infrastructure errors, comparing no core, the 3,904-byte `developer-writer`, and the 3,466-byte `writer` v1.0. The new core had 11 rules that silently selected among research, narrative, essay, and guide structures. Surprisingly, `developer-writer` fell below writing with no core because its defensive rules triggered 41 invented caveat or scope hallucinations, more than triple the no-core baseline's 12, and 32 audit-memo stiffness flags. Its fact preservation fell to 44.4%.

`writer` v1.0 cut both defects to seven flags each, lifted title clarity from 32/54 to 43/54, and scored at least four of five on genre fit across all 54 ballots. One subcheck moved the wrong way: opening lead clarity slipped from 51/54 under `developer-writer` to 41/54 under `writer` v1.0 because v1.0 told models to show what the piece covered without explicitly requiring why it mattered in paragraph one.

Writer models also diverged under `writer` v1.0, with 18 ballots per model per arm. `gpt-6.1-terra` matched the no-core baseline at 17/18 fact-preservation ballots while cutting mean output to 601 tokens, against 660 without a core and 706 with `developer-writer`. `claude-sonnet-5-5` passed only 6/18 fact-preservation ballots under `writer`, compared with 5/18 without a core, inventing casual details in all three arms. `gemini-4-hydrogen-high` scored 13/18 under `writer`, versus 15/18 without a core and 2/18 under `developer-writer`. Its articles averaged 390 words at a cost of 13,853 mean output tokens, including 13,167 reasoning tokens. The two fact-checking judges agreed on 64 of 81 articles (79.0%). Full tables sit in the [pilot report](https://github.com/relux-works/semantic-cores/blob/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/cores/writer/reports/pilot-3arm-20261204.md).

## Two blind reads changed the core again

Automated scoring missed two flaws that surfaced when a human opened randomized blind packets cold.

In the first blind read, on a Russian benchmark regression task under v1.0, the draft kept anonymous model labels out of the title. It still dropped the coded labels `Alpha` and `Beta` and counts into paragraph one, while deferring what writing-rule files were to paragraph two and who `Alpha` and `Beta` were to section two.

For v1.1, at 3,472 bytes, we tightened Rules 1, 2, and 8. Paragraph one now had to orient a cold reader on topic and stakes before unplaced names or numbers, and every unfamiliar term had to be glossed at or before first mention. In a targeted comparison across four tasks and two models, with 16 ballots per version and zero errors, cold-reader passes rose sixfold from 1/16 (6.2%) to 6/16 (37.5%). Combined passes rose from 1/16 to 3/16 (18.8%), and unexplained-term, drop-off, and hedging checks all passed in 16/16 ballots. Audit-memo stiffness dropped from two to zero, dashes per 1,000 non-whitespace characters fell 33% (1.10 to 0.74), and mean output fell 10.7% (1,281 to 1,144 tokens). `gpt-6.1-terra` hit 8/8 fact-preservation ballots, while aggregate fact preservation moved from 13/16 to 12/16 because of `claude-sonnet-5-5`.

A residual defect stayed visible on inspection. On the synthetic Russian regression task, `gpt-6.1-terra` still placed the `Alpha`/`Beta` figures in paragraph one and deferred explaining writing-rule files to paragraph two while passing the automated check.

On a fresh Russian engineering brief, `gpt-6.1-terra` wrote one article per arm. The v1.1 article passed both title checks, both lead checks, and both fact checks with zero unexplained-term or stiffness flags. It had the lowest dash density, 0.71 versus 1.70 without a core and 1.02 with `developer-writer`, and the lowest output tokens, 986 versus 1,059 and 1,042. Both competing drafts failed one of the two fact ballots with material omissions.

In our second blind human read, the reviewer chose the v1.1 article as the clearest prose of the three, while pointing out one final friction: zero subheadings left it as a dense wall of text. Version 1.2 of the active [writing core](https://github.com/relux-works/semantic-cores/blob/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/cores/writer/CORE.md), at 3,483 bytes within a 3,500-byte budget, now tells models to mark major shifts in pieces over roughly 300 words with descriptive subheadings. It calls for typically two to four, more in long pieces, and avoids generic labels such as `Setup`, `Findings`, or `Limits`.

We kept the universal core focused and put voice, analytical lens, and evidence layout into five optional [mixins](https://github.com/relux-works/semantic-cores/tree/c4d2e20f0978f512f7eef7e4bfaa6f80f443699f/cores/writer-mixins), small add-on rule files of at most 800 bytes each; one or two can be layered onto the core from distinct axes. The voice options are `voice-systems-engineer` (788 B), for restrained systems-engineering prose, and `voice-field-notes` (774 B), for keeping supplied dead ends and constraints visible in a practitioner account. The evidence option, `evidence-benchmarks` (784 B), places a compact baseline comparison table after orientation when the source supplies a baseline. The lens options are `lens-agent-harness` (797 B), which frames analysis around context budgets, token and latency costs, feedback loops, orchestration seams, and deterministic checks versus model variance, and `lens-startup-builder` (716 B), which focuses on engineering payoff, iteration speed, recorded resource constraints, and scope choices without startup hype.

Static adversarial reviews caught fabrication loopholes in the first mixin drafts, including demands for exact costs, table columns, or missteps even when the source omitted them. We constrained every mixin to supplied fields and made the base core take precedence.

## What remains unmeasured

The three-arm pilot ran one sample per task, model, and arm, with 54 ballots per arm. `writer` v1.0 still trailed the no-core baseline by a single fact-preservation ballot overall, 36/54 versus 37/54, driven by Gemini. `cores/developer-writer/` remains untouched in the repository as an archive and benchmark reference, while `writer` v1.2 is active.

This post was drafted under `writer` v1.2 with `lens-startup-builder` and `voice-field-notes`. Our [companion agent-handoff benchmark report](https://relux.works/en/blog/a2a-dialects-notation-switching/) was drafted under `writer` v1.2 with `lens-agent-harness` and `evidence-benchmarks`. All five mixins and the v1.2 subheading rule passed cross-vendor static review and deterministic Go prompt-size and conformance checks. Separate automated A/B benchmarks for v1.2 and the five mixins remain to be run.
