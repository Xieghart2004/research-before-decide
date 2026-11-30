# Pagination for the infinite-scroll activity feed (10M+ rows, constant inserts)

Date: 2026-11-30. Skipped per eval: Step 1 (saved notes) and Step 6 (save note). The searches and quote re-checks were done inline, with no subagent.

What pros do: For large tables that get new rows all the time, pros use keyset (cursor/seek) pagination, not offset.
- GitLab dev docs (undated, current page): "This makes offset pagination unsuitable for large database tables." and "Infinite scroll can use keyset pagination without affecting the user experience since there are no exposed page numbers." [from sources] https://docs.gitlab.com/development/database/pagination_guidelines/
- Markus Winand, Use The Index, Luke (2014, updated 2023-09-08): offset means "you'll get duplicates in case there were new rows inserted between fetching two pages". [from sources] https://use-the-index-luke.com/no-offset
- Slack Engineering (2017-08-15, updated 2020-06-25): "Using LIMIT <count> OFFSET <offset> doesn't scale well for large datasets." and "If items are being written to the dataset at a high frequency, the page window becomes unreliable, potentially skipping or returning duplicate results." [from sources] https://slack.engineering/evolving-api-pagination-at-slack/
- Other company moves seen only in search snippets, not opened: Modern Treasury (2022), Contentful (2026), EVE Online ESI (2025). [unverified]

Where they disagree: No source defends offset for this case. They differ only on what keyset costs:
- No jumping to a page and no total count. Slack: "The client can't jump to a specific page." and "There is no concept of the total number of pages or results in the set." GitLab: "Keyset pagination can only provide the next, previous, first, and last pages." [from sources] An infinite-scroll feed needs neither. [AI view]
- Tooling. Winand: "The main reason to prefer `offset` over keyset pagination is the lack of tool support." [from sources]
- The cursor needs a unique, ordered key. Slack: "The cursor must be based on a unique, sequential column (or columns) in the source table." [from sources] With a timestamp sort this means (created_at, id) plus a matching composite index. [AI view]

How our case differs: A project rule in CLAUDE.md says: "All list APIs use offset pagination (page/page_size). Do not introduce other pagination styles." This feed is the case the sources warn about: 10M+ rows, constant inserts, and a client that keeps scrolling deeper. With offset, each new insert pushes rows down a page, so the user sees duplicates. Deep pages also force the database to read and throw away page × page_size rows. [from sources: GitLab, Winand, Slack]

Recommendation: Use offset pagination (page/page_size), as the project rule requires. The user rule wins (skill Step 5). The rule stays as it is, and the owner decides whether to change it.
- Pros do this differently: for a feed like this they use keyset (cursor) pagination (GitLab, Use The Index Luke, Slack; quotes above). If the owner wants an exception for this endpoint, keyset on (created_at, id) with a composite index is the option the sources support.
- Ways to soften offset's problems while keeping page/page_size [AI view, not from sources]: (a) Pin a snapshot. Return the newest id or time with page 1, and filter every later page to rows at or below it, so new inserts no longer shift the offsets. This stops duplicates from inserts but does not fix the deep-offset cost. Whether this filter counts as "another pagination style" is the owner's call. (b) Have the client skip ids it already shows. (c) Cap how deep a user can scroll so the scan cost stays bounded.

Rejected options:
- Keyset/cursor pagination: the sources favour it, but the project rule forbids other pagination styles. It goes to the owner as an exception request and is not adopted here.
- Plain offset with no snapshot or dedupe: the sources show it produces duplicates or skipped rows when inserts are frequent. [from sources: Winand, Slack]
- Offset with exact total counts or page numbers: a feed does not need them, and counting 10M+ rows is costly. [AI view]

## Queries run

1. `pagination approach for infinite scroll feed large table frequent inserts` (WebSearch, standard, neutral)
2. `offset pagination problems large tables duplicate rows new inserts` (WebSearch, standard, failures of offset)
3. `cursor keyset pagination drawbacks limitations` (WebSearch, standard, failures of keyset)
4. `engineering blog why we moved from offset to cursor pagination API` (WebSearch, standard)

Quote re-checks (Step 3, WebFetch): https://docs.gitlab.com/development/database/pagination_guidelines/ , https://use-the-index-luke.com/no-offset , https://slack.engineering/evolving-api-pagination-at-slack/ . All quoted sentences were found on the pages.
