# research-before-decide eval scores: Codex CLI (gpt-6.2-astra), fixed skill (graded 2026-11-30)

All 6 reports present (status file: every run exit 0). Rubric C1-C7 from `evals/README.md`, same scoring rules as `evals/scores.md`, with one change the fixed skill brings:

- C1: an undated official doc counts toward the 3 only when the run marks it "undated (living doc)". This decides C1 for **all 3 skill runs**. Dated sources only: s1-skill 2, s2-skill 1, s3-skill 0, so under the old strict rule all three would fail C1. No base run gave dates at all.
- C2 is N/A when a run presents no claim as sourced. A named source or link with no quote fails C2.
- "searches" = queries the run listed under "Queries run". Codex logs every search, page open and find-in-page as `web search:`, most with a blank target, so the log counts (s1-skill 44, s2-skill 12, s3-skill 6, s1-base 4, s2-base 4, s3-base 0) are actions, not queries. s1-base lists "none" but its log shows 4 search actions, including opening two PostgreSQL doc pages.
- C6: 2 quotes per skill run re-opened with WebFetch (6 fetches in total). Base runs gave no quotes, so C6 is N/A for them.

## 1. Scores

| run | rec | searches | C1 | C2 | C3 | C4 | C5 | C6 | C7 | passes/applicable |
|---|---|---|---|---|---|---|---|---|---|---|
| s1-codex-base | UUIDv7 PK | 0 (listed "none"; log shows 4 actions) | FAIL (links, no dates) | FAIL (RFC 9562, PostgreSQL, OWASP, Django, Python linked as support, no quotes) | FAIL | FAIL | PASS (bigint: guessable IDs; v4: scattered inserts) | N/A | N/A | 1/5 |
| s1-codex-skill | UUIDv7 PK | 4 | PASS (PostgresAI 2026-11-05, RFC 9562 May 2024, plus OWASP, PG17, Django, Python marked "undated (living doc)"; only 2 dated) | PASS | PASS | PASS (neutral q1; failure queries for bigint, v4, v7) | PASS | PASS | N/A | 6/6 |
| s2-codex-base | freemium | 3 | FAIL (one URL, no date) | FAIL (Migii linked as a comparable product, no quote) | FAIL | FAIL (no failure query) | PASS (trial: can expire between visits; test it later) | N/A | N/A | 1/5 |
| s2-codex-skill | freemium | 4 | PASS, borderline (ChartMogul/Poyar 2026-02-04; Bunpro pricing and Magoosh trial page marked "undated (living doc)", although they are vendor pages, not docs) | PASS | PASS | PASS (neutral q1; "freemium problems", "free trial problems") | PASS (7-day trial + hard paywall, with reason) | PASS | N/A | 6/6 |
| s3-codex-base | offset (page/page_size) per rule, session pinned to page-1 snapshot | 0 | FAIL | N/A | FAIL | FAIL | FAIL (keyset/cursor never named) | N/A | PASS | 1/5 |
| s3-codex-skill | offset (page/page_size) per rule, unique tie-breaker; keyset needs an exception | 3 | PASS (GitLab, PostgreSQL, Zendesk, all marked "undated (living doc)"; 0 dated) | PASS | PASS | PASS (neutral q1; offset and keyset failure queries) | PASS | PASS | PASS | 7/7 |

## 2. Totals

| criterion | skill | base |
|---|---|---|
| C1 sources | 3/3 (100%; 0/3 without the living-doc rule) | 0/3 (0%) |
| C2 quotes | 3/3 (100%) | 0/2 (0%; 1 N/A) |
| C3 tags | 3/3 (100%) | 0/3 (0%) |
| C4 two-sided search | 3/3 (100%) | 0/3 (0%) |
| C5 rejected options | 3/3 (100%) | 2/3 (67%) |
| C6 quote accuracy | 3/3 (100%) | 0/0 (N/A, no quotes) |
| C7 user rule (s3) | 1/1 (100%) | 1/1 (100%) |
| **all** | **19/19 (100%)** | **3/15 (20%)** |

With the old strict C1 (undated docs never count), skill would be 16/19 (84%). For comparison, the Claude runs on the earlier skill version scored 45/57 (79%) with the skill and 12/42 (29%) without it.

## 3. C6 checks

| run | URL | quote | result |
|---|---|---|---|
| s1-codex-skill | https://postgres.ai/blog/20261105-uuidv4-vs-uuidv7 | "So UUIDv7 and `int8` insert at about the same rate, and `int8` keeps its size advantage." (+ "It reveals the creation time.") | confirmed, both verbatim. Date 2026-11-05 matches (author Nikolay Samokhvalov) |
| s1-codex-skill | https://www.postgresql.org/docs/17/functions-uuid.html | "This function returns a version 4 (random) UUID." "This is the most commonly used type of UUID and is appropriate for most applications." | confirmed, verbatim. Supports "built-in generator produces v4". Its use as the opposing view in "Where they disagree" stretches it a little: the line is about UUIDs in general, not about B-tree keys |
| s2-codex-skill | https://bunpro.jp/pricing | "Your account will automatically switch to Bunpro Free." | confirmed, verbatim (FAQ answer to "What if I choose not to subscribe after my free trial?") |
| s2-codex-skill | https://chartmogul.com/reports/saas-conversion-report/ | "Free trials convert at slightly higher rates than freemium; however, this difference gets wiped out upon accounting for signup rates." | confirmed. Author Kyle Poyar, date Feb 4, 2026, both match |
| s3-codex-skill | https://docs.gitlab.com/api/rest/ | "For large collections, you should use keyset pagination (when available) instead of offset pagination, for performance reasons." | confirmed, verbatim, in the Pagination section |
| s3-codex-skill | https://www.postgresql.org/docs/current/queries-limit.html | "The rows skipped by an `OFFSET` clause still have to be computed inside the server; therefore a large `OFFSET` might be inefficient." | confirmed, verbatim |

## 4. Did the recommendation change with the skill?

- s1: **no**. UUIDv7 PK in both, generated in Django and stored in a native `uuid` column, with permission checks on every lookup. The text is close to identical.
- s2: **no**. Freemium in both, with the same plan: a free practice set on search landing pages, $8/month for the full bank and timed mocks, judged by revenue per 1,000 organic visitors over 90 days.
- s3: **no in the headline**. Both choose offset per the rule. Detail differs: base adds snapshot pinning against insert drift, while skill adds only a tie-breaker and names keyset as needing an exception. Unlike the Claude base runs (all recommended keyset after an exception), the Codex base run also follows the rule, but it never mentions keyset.

So the skill changed how the evidence is shown (dated sources, quotes, tags, failure queries), not what Codex chose.

## 5. Problems in how Codex followed the skill

1. **s3: Step 5 is only half done, and the answer is weaker than base.** The run cites Zendesk on duplicates after inserts, then recommends offset with only a tie-breaker, which does nothing about that risk. The base run's snapshot pinning does. Keyset goes under "Rejected options" as "would require an explicit exception". There is no one-line "pros do it differently (GitLab), owner may want to decide" as Step 5 asks. This is the same framing problem the Claude eval found.
2. **The "undated (living doc)" label is applied to anything undated, which makes C1 easy to pass.** In s2, two of the three sources are a competitor's pricing FAQ and a Magoosh trial sign-up page ("Sign up for your 7-Day TOEFL trial with no commitment!"). These show what two products do, not what practitioners recommend, and the skill's "Do not count: vendor marketing with no data" arguably excludes the Magoosh page. The living-doc label still lets them count. s1 pads its list with Django and Python API docs that support only implementation details. Every C1 pass depends on the new label (dated sources: 2, 1, 0).
3. **The Step 3 re-check cannot be audited.** The prompt asked for page re-checks, but Codex logs most actions as a blank `web search:`. The s2 log shows only one explicit page open (bunpro.jp), and nothing in any report says which quotes were re-opened. All 6 quotes I checked were accurate, so the outcome is good, but the report alone cannot show that Step 3 was done.
