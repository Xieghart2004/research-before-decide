What pros do: use keyset (cursor) pagination for large, frequently written feeds and infinite scroll; keep offset for small data or jump-to-page UIs.
- Offset reads and discards skipped rows, so deep pages are slow. [from sources] GitLab docs (undated): "When requesting a large page number, the database needs to read PAGE * PAGE_SIZE rows." and "This makes offset pagination unsuitable for large database tables." PlanetScale, Aaron Francis, 2023-04-18: "Very deep pages can take multiple seconds to load."
- Offset gives duplicates when rows are inserted between page fetches. [from sources] Use The Index, Luke (2014, updated 2023-09-08): "you'll get duplicates in case there were new rows inserted between fetching two pages". PlanetScale: "One weakness of offset/limit pagination is that pages can drift."
- Infinite scroll fits keyset. [from sources] GitLab docs: "Infinite scroll can use keyset pagination without affecting the user experience since there are no exposed page numbers."
- Keyset costs. [from sources] Use The Index, Luke: "you cannot directly navigate to arbitrary pages". PlanetScale: "cursor-based pagination is more complicated to implement than offset-based pagination." Needs an index matching the sort order and a unique tie-breaker such as id. [unverified: search-result summaries only, not re-fetched]

Where they disagree: none found. Sources are consistent. One note: PlanetScale does not mention insert duplicates, only delete-caused skips; Use The Index, Luke covers inserts.

How our case differs: 10M+ rows, constant inserts, infinite scroll (no page numbers needed, newest first so inserts at the head shift every offset window). Repo rule in CLAUDE.md: "All list APIs use offset pagination (page/page_size). Do not introduce other pagination styles." Stack and DB engine not known [AI view].

Recommendation: Per Step 5 the user rule wins, so I do not pick keyset on my own. Pros differ from the rule, per the sources above. The choice is yours:
- Option A, follow the rule: use offset (page/page_size) on this endpoint, with ORDER BY created_at DESC, id DESC and an index on that. Accept duplicates and drift on new inserts. The client should de-duplicate by id. Cap page depth. Skip COUNT(*). [AI view]
- Option B, ask the owner for an exception: keyset on (created_at, id) for this feed only, which is what the sources recommend for this case. [from sources]
I recommend asking for Option B, and using Option A until the owner decides. I will not change the CLAUDE.md rule myself.

Rejected options:
- Offset with deep pages and no mitigation: slow and unstable at 10M rows (sources above).
- Deferred join on offset: faster for deep pages (search-result summary, [unverified]) but still drifts on inserts.
- Silently adding keyset: breaks the project rule.

Queries run
1. offset vs cursor pagination large table infinite scroll feed
2. offset pagination problems duplicate skipped rows inserts deep pages performance
3. keyset pagination problems limitations why we moved off cursor pagination
