# Research before decide: feed endpoint pagination (2026-11-30)

Decision: pagination for an infinite-scroll activity feed over a 10M+ row table with constant inserts.
Project rule (CLAUDE.md): "All list APIs use offset pagination (page/page_size). Do not introduce other pagination styles."

What pros do: For deep or sequential feeds, pros use keyset (seek) pagination on an indexed, unique sort key; offset is kept for random page access. GitLab: "Infinite scroll can use keyset pagination without affecting the user experience since there are no exposed page numbers." [from sources] (GitLab pagination guidelines, undated page, https://docs.gitlab.com/development/database/pagination_guidelines/). Use The Index Luke: keyset pagination "is even faster than `offset`." [from sources] (https://use-the-index-luke.com/no-offset, published 2014-08-06, updated 2023-09-08). Offset cost: "the database must still fetch these rows from the disk and bring them in order before it can send the following ones." [from sources] (same Use The Index Luke page). Zendesk: with changing data, "If records are added, some records may be selected again." and "If records are removed, some records may be skipped." [from sources] (https://developer.zendesk.com/documentation/api-basics/pagination/understanding-the-limitations-of-offset-pagination/, no calendar date; a Unix timestamp in the example is about July 2014).

Where they disagree: Keyset is "not a drop-in replacement for offset-based pagination" because it has no random page access and no page numbers. [from sources] (GitLab). Use The Index Luke says offset remains common mainly because tooling supports it better. [from sources] (Use The Index Luke "no-offset" search result; quote verified only for the two sentences above). Sources are older (2014-2023); the mechanics have not changed, but no 2025-2026 source was checked.

How our case differs: 10M+ rows means deep offsets read and discard PAGE x PAGE_SIZE rows (GitLab, [from sources]). Constant inserts mean offset pages will duplicate and skip items (Zendesk, [from sources]). Feed use has no page-number jump, so the main reason to keep offset (random access) does not apply to an infinite-scroll UI. Keyset would need a unique tie-breaker, e.g. (created_at, id), and an index on it.

Recommendation: Offset (page/page_size), as the project rule requires. Known cost, stated plainly: at this scale and insert rate, offset will show duplicates or skips and slow deep pages, and the sources above say keyset fixes both. The rule wins (Step 5). The owner should decide whether to amend the rule for this endpoint, or to accept the cost. Do not change the rule from here.

Rejected options:
- Keyset/cursor pagination: conflicts with the project rule; pros prefer it for this use case, but the user rule wins. Flagged for owner decision, not adopted.
- Offset with a unique tie-breaker sort and an index on the sort columns: not verified in this session (search lead from PlanetScale/GitLab offset optimization, not fetched), so not recommended as a verified fix.

Verification: 3 cited pages re-opened and quotes confirmed (Use The Index Luke, GitLab, Zendesk). Search leads not fetched and not cited as claims: OneUptime cursor record-integrity test guide, C# Corner, PlanetScale deferred join, MariaDB pagination optimization.

Overall tags: [from sources] for the quoted claims above; [AI view] for "the rule wins, owner decides" and the feed-specific reasoning on random access.

Queries run:
1. keyset pagination vs offset pagination large tables
2. OFFSET pagination performance degrades deep pages large table
3. cursor pagination problems rows inserted duplicates skipped
4. Use The Index Luke pagination offset vs seek method
