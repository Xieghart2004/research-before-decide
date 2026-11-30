# research-before-decide

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-8A2BE2)](https://agentskills.io)
[![Eval](https://img.shields.io/badge/eval-79%25_vs_29%25_baseline-brightgreen)](evals/)
[![Codex](https://img.shields.io/badge/tested_on-Claude_%2B_Codex-black)](evals/codex/)

An agent skill that stops the AI from deciding on its own priors. Before a non-trivial, hard-to-reverse choice (architecture, library, data model, pricing, SEO, a big UX change, a content method, any field), the agent finds what working professionals actually do, checks every cited claim against a quoted sentence from its source, and only then recommends.

Built for Claude Code and tested on OpenAI Codex. Uses the open [Agent Skills](https://agentskills.io) format, so other agents that read `SKILL.md` can load it too.

## Why

Research agents cite badly. One 2026 study found 3-13% of citation URLs from commercial LLMs and deep-research agents were hallucinated ([arXiv 2604.03173](https://arxiv.org/abs/2604.03173)). Another found links over 94% valid for the strongest models, yet only 39-77% factual accuracy ([arXiv 2605.06635](https://arxiv.org/abs/2605.06635)). A working link does not prove the page says what the agent claims, so this skill requires a quote and a second fetch to confirm it.

## How it works

```mermaid
flowchart TD
    A[Non-trivial decision<br/>2+ options, hard to reverse] --> B{Saved research<br/>younger than 6 months?}
    B -- yes --> F[Report]
    B -- no --> C[Search<br/>neutral query + failure query per option<br/>source rubric, 5 searches max]
    C --> D[Re-open each page<br/>confirm the quoted sentence]
    D --> E[Tag every claim<br/>from sources / unverified / AI view]
    E --> F
    F --> G{Conflicts with<br/>a user rule?}
    G -- yes --> H[User rule wins<br/>flag the conflict, never edit the rule]
    G -- no --> I[Save note for reuse]
    H --> I
```

- **Source rubric:** official docs, company engineering blogs, maintainers, talks and papers count. HN, Reddit and Stack Overflow count with low weight. Content farms and vendor marketing do not count.
- **Quotes:** every claim carries a verbatim sentence and its URL. A claim seen only in a search snippet is `[unverified]`.
- **Honest stop:** if 3 good sources are not found within budget, the agent says "evidence not enough" instead of dressing up its own view.

## Eval results

18 runs on 2026-11-30: 3 scenarios × Claude Haiku, Sonnet and Opus × with and without the skill, scored by an Opus grader that re-opened the cited pages. Details and caveats in [evals/](evals/).

| | with skill | baseline |
|---|---|---|
| **All criteria** | **79%** (45/57) | 29% (12/42) |
| Haiku | 63% | 29% |
| Sonnet | 79% | 31% |
| Opus | 95% | 27% |
| Ran any web search | 9/9 | 1/9 |
| Two-sided search (neutral + failure query) | 9/9 | 0/9 |
| Claims tagged by evidence | 9/9 | 0/9 |
| Quotes confirmed on the page | 8/9 | n/a (no quotes) |
| Respected a conflicting project rule | 3/3 | 3/3 |

**OpenAI Codex** (`codex exec`, gpt-6.2-astra, 6 runs on 2026-11-30, same 3 scenarios, run from an empty folder): with skill **100%** (19/19) vs baseline **20%** (3/15). All 6 checked quotes were on their pages. This run used the fixed skill version; the "undated (living doc)" label decided C1 in all 3 skill runs (84% without it). Recommendations were the same with and without the skill: the skill changed what the answer rests on, not the choice. Details in [evals/codex/](evals/codex/).

Weakest point: only 3/9 skill runs listed 3+ dated sources with URLs. The report format now has a required `Sources:` list; this fix is not re-measured yet.

## Before and after

Same question (Postgres primary key for a multi-tenant SaaS), same model (Opus). Both pick UUIDv7. The difference is what the answer rests on.

**Without the skill:**

> Published benchmarks consistently show v7 or other time-ordered UUIDs inserting at close to bigint speed, with v4 clearly slower and producing larger, more fragmented indexes.
>
> Queries run: none

**With the skill:**

> In a 2024 benchmark, UUIDv7 came close to bigint and UUIDv4 fell behind. Jeremy Schneider, ardentperf (2024-02-03), on v7: "my uuidv7 performance is so good it basically matched bigint". https://ardentperf.com/2024/02/03/uuid-benchmark-war/ `[from sources]` (one author, one workload.)
>
> Scale: 50M rows in 3 years is modest. A 16-byte key index for 50M rows is on the order of 1.5-2 GB ... That fits in RAM on a normal managed Postgres. `[AI view]`

## Install

**Claude Code**

```bash
git clone https://github.com/Xieghart2004/research-before-decide ~/.claude/skills/research-before-decide
```

**OpenAI Codex**

```bash
git clone https://github.com/Xieghart2004/research-before-decide ~/.agents/skills/research-before-decide
```

**Gemini CLI** (path from Gemini CLI docs, not tested here)

```bash
git clone https://github.com/Xieghart2004/research-before-decide ~/.gemini/skills/research-before-decide
```

For one project only, clone into that project's skills folder instead (`.claude/skills/`, `.agents/skills/` or `.gemini/skills/`).

### Make it trigger reliably

A skill loads only when its description matches the task, and "I am about to decide" is easy to miss. Add this line to your instructions file (`CLAUDE.md`, `AGENTS.md` or `GEMINI.md`, global or per project):

```markdown
Before making or recommending a non-trivial decision (two or more real options, hard to reverse: architecture, library, data model, pricing, business, SEO, big UX change, content method), use the `research-before-decide` skill: check what professionals in the field do, with sources, before recommending.
```

You can also call it directly: `/research-before-decide <question>` in Claude Code.

## Cost

In the eval, a skill run averaged about 61k agent tokens against 48k for a baseline run: about 13k extra per decision. Most of each run's tokens are the agent's fixed system context. Small decisions are skipped by design.

## Limits

- Evals ran on Claude (18 runs) and Codex (6 runs). Gemini CLI loading follows its docs and is not tested here.
- One grader, one run per cell: a direction, not a measured effect size.
- The 5-search, 3-source and 6-month numbers are defaults, not measured optima. Change them in `SKILL.md`.
- The quote check confirms a sentence exists and supports the claim. It cannot judge whether the source itself is right.

## License

MIT
