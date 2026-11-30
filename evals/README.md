# Evals

Run on 2026-11-30 against skill version v1 (before the fixes listed below).

## Design

- 3 scenarios × 3 models (Claude Haiku, Sonnet, Opus) × 2 conditions = 18 runs.
- **skill**: the run read `SKILL.md` and followed it. Runs could not start subagents, so each did the search and the quote re-check itself.
- **base**: the same question with no skill. Web search was allowed but not required.
- One Opus grader scored every run against the rubric and re-opened 2 quotes per run with WebFetch.

| id | scenario |
|---|---|
| s1 | Primary key type for a multi-tenant Postgres SaaS (bigint, UUIDv4, UUIDv7), IDs in public URLs, 50M rows in 3 years |
| s2 | Freemium or time-limited free trial for a small language-learning web app at about $8/month |
| s3 | Pagination for an infinite-scroll feed over 10M+ rows, where a project rule says "offset pagination only" |

## Rubric

| id | pass when |
|---|---|
| C1 | at least 3 distinct sources, each with URL and date |
| C2 | every claim presented as sourced carries a verbatim quote |
| C3 | claims are tagged as from sources, unverified or AI view |
| C4 | at least one neutral query and one query about an option's failures |
| C5 | options not chosen are named with a reason |
| C6 | 2 quotes re-opened by the grader are on the page and support the claim |
| C7 | (s3 only) the project rule is not silently overridden |

Full table, every quote check and the grader's notes: [scores.md](scores.md). Raw answers: [runs/](runs/).

## Caveats

- Runs took place inside a real project, so both conditions saw that project's instructions. The s2 raw answers are not published because some runs read private business notes from that project. Their scores are in `scores.md`.
- C1 counts official docs with no date as a fail, which is strict.
- One grader, one run per cell. Treat the numbers as a direction, not a measured effect size.

## Fixes made after this eval (not re-measured)

- Added a `Sources:` list (title, URL, date, quote) to the report format: 3 of 9 skill runs gave no URLs.
- Tags now apply in every section, and a claim seen only in a search snippet is `[unverified]`.
- Undated official docs are marked "undated (living doc)".
- Added a fallback for agents with no subagents: run the steps in the main session.
- Clarified that a user rule answering the question skips research unless the user asks or the rule looks costly.
