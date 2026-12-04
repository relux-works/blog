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

We rebuilt the compact prompt rule files (which we call *semantic cores*) that steer how language models write our technical posts after a version that won 74 of 78 head-to-head automated ballots against a no-core baseline still produced articles outsiders struggled to read. The rules had stripped out familiar AI clichés, yet both the rules and our judges rewarded defensive hedging and strict terminology filters while leaving readers to guess unexplained project names and figures.

Unlike long style guides or cliché phrasebooks, a semantic core stays under 4 KB in the prompt while evaluation scripts and test cases stay outside runtime context; our [earlier post on semantic cores](https://relux.works/en/blog/semantic-core-instead-of-phrasebooks/) covers that separation. When we tested a replacement general writing core (`writer` v1.0) against both our old technical core (`developer-writer`) and a no-core baseline across 81 isolated articles (27 articles per arm across nine English and Russian tasks and three writer models, scored by two cross-family judges for 54 ballots per arm), the picture flipped. A cold-reader pass required a clear title, immediate opening orientation, zero unexplained jargon, and natural prose without audit-memo stiffness.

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

The new core more than doubled the old core's combined pass rate and led both baselines in Russian fact preservation at 70.0% (21/30 ballots, against 63.3% without a core and 43.3% with `developer-writer`). Two trade-offs showed up immediately: `writer` v1.0 drew more AI cliché flags than the old core and preserved facts in one fewer ballot than writing with no core at all. Two subsequent blind human reviews pushed us through two more revisions.

## The rules grew around the judges

In October 2026, our `developer-writer` rule file had bloated from roughly 3.1 KB to 9,130 bytes because we kept adding defensive clauses every time an automated judge objected. Five of its 12 rules consumed about 7.4 KB (80.7% of the file). We eventually closed that validation campaign as [non-qualifying](https://github.com/relux-works/semantic-cores/blob/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/docs/research/semantic-core-validation-disposition-20261011.md).

Evaluation plumbing had also crept into files loaded at runtime. The agent skill file reached 4,936 bytes (most of it routing evaluation work), a 30 KB evaluation protocol sat inside the runtime skill directory, and the evaluation criteria catalogue duplicated full rule paragraphs up to 10,253 bytes. The Python mutation harness reached 228 KB and 4,971 lines; in local runs before the rebuild, its offline test suite took about 1,242 seconds before we pruned unused pilot fixtures and roughly 487 seconds afterward (full historical timing logs were not retained in the repository).

We replaced that Python stack with a zero-dependency Go standard-library CLI. The [rebuild commit](https://github.com/relux-works/semantic-cores/commit/ccea3c91c3ee4c396ff0e0b8f18520b78245bf8f) deleted all 28 Python files and both large protocols, cutting a net 13,742 lines. An automated size check on files loaded into prompts now enforces hard caps: `CORE.md` dropped from 9,130 to 3,904 bytes (4,096-byte limit), `SKILL.md` from 4,936 to 1,280 bytes (2,048-byte limit), and the criteria catalogue from 10,253 to 2,908 bytes. The Go test suite ran locally in roughly five seconds.

That cleaned 3,904-byte core won 74 of 78 blind head-to-head ballots (94.9%) against a no-core baseline across 13 models and three English and Russian tasks, with two judges scoring each pair out of 24 rubric points (144 points total per model across six ballots). Even in that automated sweep, fact-preservation ballots slipped from 69/78 without a core to 64/78 with the core. Per-model scores split sharply: `gpt-6-astra` and `gpt-6.1-sol` reached 143 of 144 rubric points, while `claude-opus-5-5` scored 133/144 and passed the fact check on only three of six judge ballots. On the local `qwen3.8-27b` model with thinking enabled, all three core runs hit the 900-second timeout cap while baseline runs completed; turning thinking off let it finish at 100/144 and win five of six ballots. Full numbers sit in the [13-model roster report](https://github.com/relux-works/semantic-cores/blob/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/cores/developer-writer/reports/full-roster-ab-20261201.md).

In an 18-run diagnostic experiment using inline rule tags (`[DW-01]` through `[DW-12]`) inside a segmented text envelope, we measured what live rule tracking costs (building on our [instruction-marker diagnostic post](https://relux.works/en/blog/instruction-markers-as-diagnostics/)). On Claude Opus 5.5, combining inline tags with the segmented envelope increased thinking tokens 78.6% and per-call cost 47.0% over plain production output; isolating the tags against the same envelope without tags still added 57.4% thinking tokens and 36.9% cost (see the [marker-diagnostics report](https://github.com/relux-works/semantic-cores/blob/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/cores/developer-writer/reports/marker-diagnostics-20261201.md)). Inline tags stayed strictly outside production prompts.

## A human reader found the missing rule

Shortly after that 94.9% automated win, our co-founder read three recently published posts cold, without holding our internal project context in mind. The usual AI clichés were genuinely gone, yet the prose still read like unreadable insider shorthand.

Articles opened straight on internal project names and byte counts before explaining what the project did. Titles used private shorthand. Follow-up posts dropped the reader into the middle of a series without a brief factual bridge. Ordinary measurements attracted repetitive disclaimers, and Russian engineering terms came out as stiff literal translations.

Our automated rubric had simply rewarded what we had written into `developer-writer`. Five of its 12 rules policed epistemic caution, scope disclaimers, and accounting. Zero rules required orienting a cold reader in paragraph one, writing a plain title, or bridging a continuation.

Our strict Russian foreign-word filter exposed the same blind spot at the word level. It penalized terms Russian engineers use daily, including `рантайм` (runtime) and `промпт` (prompt). Models routed around the filter with purist calques such as `испытательная обвязка` (literally "trial strapping"), passing the rule while sounding unnatural to actual engineers.

## Testing without a model answer

To test a fix without triggering another judge-overfitting loop, we built a [four-stage evaluation harness](https://github.com/relux-works/semantic-cores/blob/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/cores/writer/EVAL-SPEC.md) in Go with zero gold exemplar articles for models to imitate.

Stage 1 uses a cross-family cold-reader judge with zero access to the source brief. One stateless call reads only the title and an opening slice (40 to 140 words) to check whether an outsider immediately grasps the topic and stakes; a second call reads the whole article for unexplained terms, reader drop-off, hedging, voice defects, and genre fit (1 to 5). Stage 2 uses a cross-family fact-checker judge given the source brief to verify quotes against nine defect classes, including invented caveats, invented facts, altered values, broken comparisons, dropped conditions, and material omissions. Stage 3 runs deterministic checks for dash density, list share, bounded English and Russian antithesis patterns, and a two-direction terminology list that permits established practitioner loanwords while flagging both corporate slang and purist calques. Stage 4 exports randomized Markdown packets stripped of arm, model, and score metadata for blind human review, keeping unblinding keys outside Git.

Before running the pilot, we calibrated both judge families (`claude-opus-5-5` and `gpt-6-astra`) on minimal positive and negative pairs testing prompt-injection overrides, Russian loanwords versus calques, derived arithmetic, and brief-entailed glosses. Both judges passed 20 of 20 checks (40/40 total).

We then ran the 81-article, 162-ballot three-arm pilot (zero infrastructure errors) comparing no core, the 3,904-byte `developer-writer`, and the 3,466-byte `writer` v1.0 (11 rules that silently pick among research, narrative, essay, and guide structures). The uncomfortable surprise was why `developer-writer` fell below writing with no core at all: its defensive rules triggered 41 invented caveat or scope hallucinations (more than triple the no-core baseline's 12) and 32 audit-memo stiffness flags, dragging its fact preservation to 44.4%.

`writer` v1.0 cut both defects to seven flags each, lifted title clarity from 32/54 to 43/54, and scored at least four of five on genre fit across all 54 ballots. One subcheck moved the wrong way: opening lead clarity slipped from 51/54 under `developer-writer` to 41/54 under `writer` v1.0 because v1.0 told models to show what the piece covered without explicitly requiring why it mattered in paragraph one.

Writer models also diverged sharply under `writer` v1.0 (18 ballots per model per arm). `gpt-6.1-terra` matched the no-core baseline at 17/18 fact-preservation ballots while cutting mean output to 601 tokens (against 660 without a core and 706 with `developer-writer`). `claude-sonnet-5-5` passed only 6/18 fact-preservation ballots under `writer` (5/18 without a core), inventing casual details in all three arms. `gemini-4-hydrogen-high` scored 13/18 under `writer` (versus 15/18 without a core and a collapse to 2/18 under `developer-writer`), writing articles averaging 390 words at a cost of 13,853 mean output tokens (13,167 reasoning tokens). The two fact-checking judges agreed on 64 of 81 articles (79.0%). Full tables sit in the [pilot report](https://github.com/relux-works/semantic-cores/blob/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/cores/writer/reports/pilot-3arm-20261204.md).

## Two blind reads changed the core again

Automated scoring still missed two real-world flaws that surfaced the moment a human opened randomized blind packets cold.

In the first blind read (on a Russian benchmark regression task under v1.0), the draft kept anonymous model labels out of the title, yet still dropped coded labels (`Alpha` and `Beta`) and counts into paragraph one while deferring what writing-rule files were to paragraph two and who `Alpha` and `Beta` were to section two.

For v1.1 (3,472 bytes), we tightened Rules 1, 2, and 8 so paragraph one must orient a cold reader on topic and stakes before unplaced names or numbers, and every unfamiliar term must be glossed at or before first mention. In a targeted comparison across four tasks and two models (16 ballots per version, zero errors), cold-reader passes rose sixfold from 1/16 (6.2%) to 6/16 (37.5%), combined passes rose from 1/16 to 3/16 (18.8%), and unexplained-term, drop-off, and hedging checks all passed in 16/16 ballots. Audit-memo stiffness dropped from two to zero, dashes per 1,000 non-whitespace characters fell 33% (1.10 to 0.74), and mean output fell 10.7% (1,281 to 1,144 tokens). `gpt-6.1-terra` hit 8/8 fact-preservation ballots, while aggregate fact preservation moved from 13/16 to 12/16 because of `claude-sonnet-5-5`.

Even then, a residual defect stayed visible on inspection: on the synthetic Russian regression task, `gpt-6.1-terra` still placed the `Alpha`/`Beta` figures in paragraph one and deferred explaining writing-rule files to paragraph two while passing the automated check. Automated judges improved, yet human inspection still caught slips they missed.

With `gpt-6.1-terra` writing one article per arm on a fresh Russian engineering brief, v1.1 passed both title checks, both lead checks, and both fact checks with zero unexplained-term or stiffness flags, at the lowest dash density (0.71 vs 1.70 without a core and 1.02 with `developer-writer`) and lowest output tokens (986 vs 1,059 and 1,042). Both competing drafts failed one of the two fact ballots with material omissions.

In our second blind human read on that fresh Russian packet, the reviewer blindly chose v1.1 as the clearest prose of the three, while pointing out one final friction: zero subheadings left the piece as a dense wall of text. Version 1.2 of the active [writing core](https://github.com/relux-works/semantic-cores/blob/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/cores/writer/CORE.md) (3,483 bytes within a 3,500-byte budget) now tells models to break major shifts in pieces over roughly 300 words with descriptive subheadings (typically two to four, more in long pieces, avoiding generic labels such as `Setup`, `Findings`, or `Limits`).

Rather than cramming house tone into the universal writing core, we placed authorial voice and evidence layout into three optional [mixins](https://github.com/relux-works/semantic-cores/tree/c471b13fbb760894ec4c5cf0fdfb03d27cfd1d3f/cores/writer-mixins), small add-on rule files of at most 800 bytes each: `voice-systems-engineer` (788 B) for restrained systems-engineering prose, `evidence-benchmarks` (784 B) for placing a compact baseline comparison table after orientation when the source supplies a baseline, and `voice-field-notes` (774 B) for keeping supplied dead ends and constraints visible in a practitioner account. Static adversarial reviews caught fabrication loopholes in the first mixin drafts (such as demanding exact costs, table columns, or missteps even when omitted by the source), so we locked every mixin to supplied-only fields and explicit base-core precedence.

## What remains unmeasured

The three-arm pilot ran one sample per task, model, and arm (54 ballots per arm), and `writer` v1.0 still trailed the no-core baseline by a single fact-preservation ballot overall (36/54 vs 37/54, driven by Gemini). `cores/developer-writer/` remains untouched in the repository as an archive and benchmark reference, while `writer` v1.2 is active.

This post itself was drafted under `writer` v1.2 with `voice-field-notes` and `evidence-benchmarks`, and our [companion agent-handoff benchmark report](https://relux.works/en/blog/a2a-dialects-notation-switching/) used `writer` v1.2 with `voice-systems-engineer` and `evidence-benchmarks`. Both the v1.2 subheading rule and the three composable mixins have passed cross-vendor static review and deterministic prompt-size and Go conformance checks, yet separate automated A/B benchmarks for v1.2 and the mixins remain to be run.
