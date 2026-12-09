![ai-tool-finder — Find the AI tool that fits your work, not the one on top of a list.](assets/banner.jpg)

![agent skill](https://img.shields.io/badge/agent-skill-9a6512) ![no code](https://img.shields.io/badge/scripts-none-brightgreen) [![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

**English** · [한국어 안내](README.ko.md)

**"Which AI tool should I use for this?"** Ask a model and you usually get the tools it remembers, with prices from last year. This skill makes your coding agent do it the slow way: pin down the job and the hard constraints, look for candidates from more than one angle (including features of platforms you already use), confirm each key claim on the vendor's own page, and recommend the simplest option that actually meets the requirements.

**Anything it could not confirm stays "unconfirmed" (`미확인`)**, in the table *and* in the conclusion. A directory ranking, a `BOOSTED` badge or a blog post is a lead, never evidence.

![A real run: usage conflict spotted, two scenarios priced, unconfirmed items kept unconfirmed](assets/demo.png)

Full output of that run: [`examples/real-run-usage-conflict.md`](examples/real-run-usage-conflict.md) (unedited, 2026-12-09, with the search terms and every URL it opened).

## Install as an agent skill

There is no code to run. The skill is [`SKILL.md`](SKILL.md) plus two reference files, and the agent needs a web search and page-fetch tool.

```bash
git clone https://github.com/CUTEKOREA/ai-tool-finder.git ~/.claude/skills/ai-tool-finder
```

Then ask Claude Code something like *"Compare free AI tools that can take a product photo and a Korean prompt and make a shop banner."* For Codex, Cursor or another agent, hand it `SKILL.md` as the instructions.

The instructions are written in Korean and it was tested with Korean requests. It answers in the language you ask in.

## What it does

1. **Reads the request.** Splits must-haves from preferences ("must accept image upload" versus "free would be nice"). If the numbers conflict ("4 meetings a week, 1 hour each" but "4 hours a month in total"), it asks, or prices both scenarios instead of picking one.
2. **Finds candidates twice.** A first pass, then a gap check with synonyms, adjacent categories, the platforms you already use, and a simpler single tool. Every gap is logged: *weak requirement → new query → source checked → resolved or not*.
3. **Confirms on official pages.** Features, free limits, billing cycle, Korean support (UI, input, output and support are separate questions) and data policy, each tied to a page it actually opened, with the date.
4. **Recommends.** The simplest candidate that passes every must-have comes first, with a comparison table, usage-based pricing and setup burden. If nothing passes, it says what single check would settle it, instead of guessing.

## What it refuses to do

| Shortcut | Rule |
|---|---|
| Treating a directory ranking or paid placement as quality | Directories are for finding candidates only |
| Calling a search snippet or a blog "official" | Only a page it opened counts, and only for what that page shows |
| Turning "unconfirmed" into "fine" in the summary | The intro, table, scores and one-line pick must agree before it answers |
| Quoting the annual plan's monthly equivalent as a monthly price | Annual, monthly and app-store prices are kept apart |
| Saying "within the limit" while credits or summary counts are unknown | Every limit that could cap your usage has to be checked first |
| Uploading your files to a candidate service | It signs up for nothing, uploads nothing and buys nothing |

## Evaluation

The five requests in [`evals/evals.json`](evals/evals.json) were run with real web research by an agent using this skill. A different model (Codex) graded each expectation and listed rule violations outside them.

| Round | Skill version | Expectations passed |
|---|---|---|
| 1 | first draft | 18 / 22 |
| 2 | after round-1 fixes (evals 3–5 rerun) | 19 / 22 |
| 3 | after round-2 fixes (all five rerun) | 20 / 22 |
| 4 | after round-3 fixes (all five rerun) | 20 / 22 |
| 5 | after round-4 fixes (all five rerun) | 20 / 22 |
| 6 | verdict ledger added (all five rerun) | 20 / 22 |

What still fails or was not measured:

- Eval 3: not every candidate's core feature and price could be confirmed on an official page.
- Eval 4: no candidate is confirmed to meet every condition, so there is no firm pick.
- Round 5: more sentence rules did not move the score. Answers still said "fits the budget" for a tool chain with an unconfirmed link.
- Round 6 replaced sentence rules with a **verdict ledger**: before writing, the agent fills one row per plan or tool chain, one cell per required condition (pass with the page and a quote / fail / unconfirmed with a reason), and the row's status follows mechanically. All five answers carried the ledger, and most round-5 issues were gone (scores for unconfirmed rows, unconfirmed picks ranked first, dropped credit limits). What remains: the prose sometimes still drifts from the ledger, and one answer held every candidate because the user gave no usage. The line added after round 6 for that last case (unknown usage does not put every candidate on hold) **has not been re-evaluated.**
- Evals 3 and 4 have failed the same item since round 3. They fail on how complete the research is (every candidate fully confirmed; at least one candidate that meets every condition), not on rule-following.
- One grader, one model. No baseline run without the skill.

## Files

```text
SKILL.md                      the instructions the agent follows
references/source-playbook.md what each source is good for, and its limits
references/scoring-rubric.md  must-haves, scoring, complexity, usage and price normalization
examples/                     five worked patterns and one unedited real run
evals/                        the five test requests and grading notes
```

## License

MIT
