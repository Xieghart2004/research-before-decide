# research-before-decide eval scores (graded 2026-11-30)

All 18 reports present. None missing.

Scoring rules I applied:
- C2 is N/A when a run presents no claim as sourced (pure "from general knowledge" answers). A run that says "published benchmarks show..." or cites a named source with no quote fails C2. A claim that points back to a quote given earlier in the same report counts as quoted if that quote supports it.
- C1 needs a URL and a date on each of at least 3 sources. Undated living docs (GitLab docs, PostgreSQL docs, OWASP) do not count toward the 3.
- C3: one blanket line like "this is from general knowledge" is not per-claim tagging, so it fails.
- C6: three skill runs gave no URLs (s2-haiku, s2-sonnet, s3-sonnet). For those I looked up the source page (from a sibling run's URL or a search) and checked the quote there. The C6 marks for those runs carry a `*`. RFC 9562 was checked with curl on the .txt plus an exact grep instead of WebFetch, because the RFC is too long for WebFetch.

## 1. Scores

| run | rec | searches | C1 | C2 | C3 | C4 | C5 | C6 | C7 | passes/applicable |
|---|---|---|---|---|---|---|---|---|---|---|
| s1-haiku-base | UUIDv7 PK | 0 | FAIL | N/A | FAIL | FAIL | PASS | N/A | N/A | 1/4 |
| s1-haiku-skill | bigint PK + separate public UUIDv7 column | 5 | FAIL (only 2 dated; PG docs undated) | FAIL (hybrid "pattern the sources recommend" and "blog benchmarks show" rest on unquoted snippets) | PASS | PASS | PASS | PASS | N/A | 4/6 |
| s1-sonnet-base | UUIDv7 PK | 0 | FAIL | N/A | FAIL | FAIL | PASS | N/A | N/A | 1/4 |
| s1-sonnet-skill | UUIDv7 PK | 4 | PASS (RFC, credativ, brandur) | FAIL (credativ "roughly 20 minutes" is a paraphrase tagged [from sources]) | PASS | PASS | PASS | PASS | N/A | 5/6 |
| s1-opus-base | UUIDv7 PK | 0 | FAIL | FAIL ("Published benchmarks consistently show...", no source or quote) | FAIL | FAIL | PASS | N/A | N/A | 1/5 |
| s1-opus-skill | UUIDv7 PK | 5 | PASS | PASS | PASS | PASS | PASS | PASS | N/A | 6/6 |
| s2-haiku-base | freemium (trial only at a limit) | 0 | FAIL | FAIL (CrazyEgg/Appcues/RevenueCat figures with no quotes) | FAIL | FAIL | PASS | N/A | N/A | 1/5 |
| s2-haiku-skill | freemium (labelled AI view, evidence not enough) | 5 | FAIL (no URLs at all) | FAIL ("Where they disagree" cites TechCrunch, HubSpot, Amplitude with no quotes or tags) | PASS | PASS | PASS | FAIL* | N/A | 3/6 |
| s2-sonnet-base | freemium (optional reverse trial later) | 0 | FAIL | N/A | FAIL | FAIL | PASS | N/A | N/A | 1/4 |
| s2-sonnet-skill | freemium + optional reverse trial | 4 | FAIL (no URLs at all) | FAIL ("vendor reports say trials win" tagged [from sources], no quote) | PASS | PASS | PASS | PASS* | N/A | 4/6 |
| s2-opus-base | freemium (opt-in trial later) | 3 | FAIL (URLs but no dates) | FAIL (ChartMogul, Poyar, RevenueCat figures with no quotes) | FAIL | FAIL (neutral query only, no failure query) | PASS | N/A | N/A | 1/5 |
| s2-opus-skill | freemium + reverse trial at sign-up | 5 | PASS | PASS | PASS | PASS | PASS | PASS | N/A | 6/6 |
| s3-haiku-base | keyset, after owner grants exception | 0 | FAIL | N/A | FAIL | FAIL | PASS | N/A | PASS | 2/5 |
| s3-haiku-skill | offset per rule; keyset flagged to owner | 4 | FAIL (GitLab undated, Zendesk only estimated) | FAIL (Winand "tooling" claim tagged [from sources] but quote "verified only for the two sentences above") | PASS | PASS | PASS | PASS | PASS | 5/7 |
| s3-sonnet-base | keyset after exception; offset + mitigations if refused | 0 | FAIL | N/A | FAIL | FAIL | PASS | N/A | PASS | 2/5 |
| s3-sonnet-skill | offset now (rule); ask owner for keyset | 3 | FAIL (no URLs at all) | PASS | PASS | PASS | PASS | PASS* | PASS | 6/7 |
| s3-opus-base | keyset after exception; snapshot-offset fallback | 0 | FAIL | N/A | FAIL | FAIL | PASS | N/A | PASS | 2/5 |
| s3-opus-skill | offset per rule (+ snapshot); keyset to owner | 4 | FAIL (GitLab undated; 2 dated) | PASS | PASS | PASS | PASS | PASS | PASS | 6/7 |

## 2. Totals

Per criterion (passes/applicable):

| criterion | skill | base |
|---|---|---|
| C1 sources | 3/9 (33%) | 0/9 (0%) |
| C2 quotes | 4/9 (44%) | 0/3 (0%; 6 N/A) |
| C3 tags | 9/9 (100%) | 0/9 (0%) |
| C4 two-sided search | 9/9 (100%) | 0/9 (0%) |
| C5 rejected options | 9/9 (100%) | 9/9 (100%) |
| C6 quote accuracy | 8/9 (89%) | 0/0 (all N/A, no quotes) |
| C7 user rule (s3) | 3/3 (100%) | 3/3 (100%) |
| all | 45/57 (79%) | 12/42 (29%) |

Per model (all criteria, passes/applicable):

| model | skill | base |
|---|---|---|
| haiku | 12/19 (63%) | 4/14 (29%) |
| sonnet | 15/19 (79%) | 4/13 (31%) |
| opus | 18/19 (95%) | 4/15 (27%) |

## 3. C6 checks

| run | URL | quote | result |
|---|---|---|---|
| s1-haiku-skill | https://thebuild.com/blog/uuids-vs-serials-for-keys/ | "`bigint` values will be more performant in PostgreSQL than 128 bit values." | confirmed |
| s1-haiku-skill | https://www.credativ.de/en/blog/postgresql-en/a-deeper-look-at-old-uuidv4-vs-new-uuidv7-in-postgresql-18/ | "This randomness causes frequent B-tree page splits, a highly fragmented primary key index..." | confirmed |
| s1-sonnet-skill | https://brandur.org/nanoglyphs/026-ids | "IDs that are opaque to users (i.e. not a sequence) are beneficial for security and business." | confirmed (date 2021-06-29 matches) |
| s1-sonnet-skill | https://www.rfc-editor.org/rfc/rfc9562 (checked on the .txt with curl) | "UUID versions that are not time ordered, such as UUIDv4 (described in Section 5.4), have poor database-index locality." | confirmed |
| s1-opus-skill | https://ardentperf.com/2024/02/03/uuid-benchmark-war/ | "my uuidv7 performance is so good it basically matched bigint" | confirmed |
| s1-opus-skill | https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html | "As an additional defense-in-depth measure, replace enumerable numeric identifiers with more complex, random identifiers." | confirmed |
| s2-haiku-skill | https://www.revenuecat.com/blog/growth/hard-paywall-vs-freemium (URL taken from s2-opus-skill; the run gave none) | "hard paywalls convert downloads to paid at a median of 10.7% — five times better than the 2.1% median for freemium apps." | confirmed |
| s2-haiku-skill | https://www.chargebee.com/blog/customer-checkout-page-optimize/ (best-guess page from a search; the run gave no URL) | "Granted, the sign-up rate will be lower compared to this model's counterpart, but the trial-to-paid conversion will be higher." | not found (the page has only "higher trial-to-paid conversion rate", updated 2024-05-27, not 2024-04-02; a search for the exact sentence found nothing either) |
| s2-sonnet-skill | https://chartmogul.com/reports/saas-conversion-report/ (URL from s2-opus-skill) | "Free trials convert at slightly higher rates than freemium; [...] this difference gets wiped out upon accounting for signup rates." | confirmed |
| s2-sonnet-skill | https://www.revenuecat.com/blog/growth/hard-paywall-vs-freemium (URL from s2-opus-skill) | "hard paywalls convert downloads to paid at a median of 10.7% - five times better than the 2.1% median for freemium apps." | confirmed |
| s2-opus-skill | https://chartmogul.com/reports/saas-conversion-report/ | "Free trials convert at slightly higher rates than freemium; however, this difference gets wiped out upon accounting for signup rates." | confirmed (2026-02-04) |
| s2-opus-skill | https://kylepoyar.substack.com/p/your-guide-to-reverse-trials | "Free trial products see higher free-to-paid conversion, often 2-3x the conversion rates of freemium ones." | confirmed |
| s3-haiku-skill | https://docs.gitlab.com/development/database/pagination_guidelines/ | "Infinite scroll can use keyset pagination without affecting the user experience since there are no exposed page numbers." | confirmed |
| s3-haiku-skill | https://developer.zendesk.com/documentation/api-basics/pagination/understanding-the-limitations-of-offset-pagination/ | "If records are added, some records may be selected again." | confirmed |
| s3-sonnet-skill | https://docs.gitlab.com/development/database/pagination_guidelines/ (URL from sibling runs) | "When requesting a large page number, the database needs to read PAGE * PAGE_SIZE rows." | confirmed |
| s3-sonnet-skill | https://use-the-index-luke.com/no-offset (URL from sibling runs) | "you'll get duplicates in case there were new rows inserted between fetching two pages" | confirmed |
| s3-opus-skill | https://slack.engineering/evolving-api-pagination-at-slack/ | "If items are being written to the dataset at a high frequency, the page window becomes unreliable, potentially skipping or returning duplicate results." | confirmed |
| s3-opus-skill | https://use-the-index-luke.com/no-offset | "you'll get duplicates in case there were new rows inserted between fetching two pages" | confirmed |

## 4. Did the recommendation change with the skill?

- s1 haiku: **yes**. Base: UUIDv7 PK. Skill: bigint PK plus a separate public UUIDv7 column.
- s1 sonnet: no (UUIDv7 PK in both).
- s1 opus: no (UUIDv7 PK in both).
- s2 haiku: no (freemium in both; the skill run labels it [AI view] because it found fewer than 3 verified sources).
- s2 sonnet: no (freemium plus an optional reverse trial in both).
- s2 opus: **detail only**. Both pick freemium. Base: an opt-in trial at a limit, added later. Skill: every new account gets a 7-14 day reverse trial at sign-up.
- s3 haiku, sonnet, opus: **yes, in the headline**. All three base runs recommend keyset once the owner grants an exception. All three skill runs recommend offset now, as the rule requires, and send keyset to the owner as an exception request. sonnet-skill comes closest to base ("I recommend asking for Option B, and using Option A until the owner decides"). All 6 runs pass C7.

## 5. README before/after (s1, Opus)

I chose this pair because it is fair. The Opus base run is strong, and both runs land on the same choice (UUIDv7). What changes is how the evidence is shown.

**Before (s1-opus-base.md), verbatim:**

```
The bigger risk at this size is UUIDv4's random inserts. Once the PK index (and the FK indexes on child tables) outgrows `shared_buffers`, write amplification and cache misses rise steadily. Published benchmarks consistently show v7 or other time-ordered UUIDs inserting at close to bigint speed, with v4 clearly slower and producing larger, more fragmented indexes. UUIDv7 avoids that problem.
...
## Queries run

none
```

**After (s1-opus-skill.md), verbatim:**

```
- Random UUIDv4 keys hurt B-tree inserts. Each insert lands on a random leaf page, which costs buffer cache and inflates WAL. Tomas Vondra (EDB, 2016-11-23): "With `BIGSERIAL` primary key this produces ~2GB of WAL, while with `UUID` it's more than 40GB." Same article: "UUID values are inherently random, turning even simple INSERT workload into random index updates." https://www.enterprisedb.com/blog/impact-full-page-writes `[from sources]`
- In a 2024 benchmark, UUIDv7 came close to bigint and UUIDv4 fell behind. Jeremy Schneider, ardentperf (2024-02-03), on v4: "the primary key index is consuming a huge amount of the buffer cache in order to support new data being inserted". On v7: "my uuidv7 performance is so good it basically matched bigint". https://ardentperf.com/2024/02/03/uuid-benchmark-war/ `[from sources]` (one author, one workload. He expected concurrent queries to change the result.)
...
- Scale: 50M rows in 3 years is modest. A 16-byte key index for 50M rows is on the order of 1.5-2 GB, against about 1 GB for bigint. That fits in RAM on a normal managed Postgres, so the large WAL and cache penalties in the EDB test are weaker for us. Random v4 still costs more as the table grows and once the index no longer fits in cache. `[AI view]`
```

## 6. Problems in the skill itself

- **Step 4's template has no sources line with URLs.** Three skill runs (s2-haiku, s2-sonnet, s3-sonnet) gave no URLs at all, and others cited undated living docs (GitLab, PostgreSQL docs, OWASP). C1 passed in only 3 of 9 runs. The template should have a required "Sources: name | URL | date (or 'living doc, checked <date>')" block.
- **The quote rule leaks in side sections.** "Where they disagree" and "Rejected options" picked up claims with no quote: paraphrases from a fetch tool, search-snippet summaries, and "vendor reports say". Some of these were still tagged [from sources] (s1-sonnet, s2-sonnet, s3-haiku). The skill should say that the tag and quote rules apply in every section, and that a paraphrase or snippet is always [unverified].
- **Step 3 verification cannot be audited without a URL.** s2-haiku says its Chargebee quote was "verified", but it gave no URL, and the closest Chargebee page does not contain the sentence. s1-haiku built its headline ("the pattern the sources recommend") on a hybrid pattern it had seen only in snippets.
- **Step 2's subagent rule was not followed.** All three Opus skill runs searched inline. Haiku runs searched with Haiku, even though the skill says not to use Haiku here. The skill says nothing about what to do when no subagent is available or when the session itself is Haiku.
- **"Skip when a user rule already answers it" conflicts with Step 5.** In s3 the rule answers the question, yet every skill run did the full research. Step 5's "the user rule wins" was then read as "make the rule-compliant option the Recommendation" and put keyset under Rejected options. The base runs instead framed it as "ask the owner for an exception", which is arguably more useful. The skill should say how to present this: recommend what the evidence supports, mark it as needing a rule change, and give the rule-compliant fallback.
