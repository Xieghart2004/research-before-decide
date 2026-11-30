# Pagination for the infinite-scroll activity feed

## Recommendation
Use keyset (cursor) pagination on (created_at DESC, id DESC). But the repo rule says "All list APIs use offset pagination... Do not introduce other pagination styles", so I cannot adopt it on my own. Ask the rule owner for a written exception for this one endpoint first. Do not ship keyset silently. If the exception is refused, ship offset (page/page_size) with the mitigations below and record the limits.

## Why offset is a bad fit here
- Duplicates and skips: new rows are inserted constantly, so every row shifts one position per insert. Page 2 repeats items the user saw on page 1. This is the main problem for a feed.
- Cost: OFFSET N reads and discards N rows. On 10M+ rows, deep scrolling gets slower with each page, even with an index.
- Infinite scroll has no need for "jump to page 50", which is the only thing offset does better.

## Why keyset fits
- Query: WHERE (created_at, id) < (:c, :i) ORDER BY created_at DESC, id DESC LIMIT :n. With a composite index on (created_at, id) this is constant cost at any depth.
- New inserts go to the top and do not move the user's position, so there are no duplicates or skips.
- Return an opaque next_cursor. Use a tie-breaker column (id) so equal timestamps do not drop rows. If the feed is per user or per scope, put that column first in the index.
- Skip COUNT(*) on 10M rows. Return has_more by fetching n+1 rows.

## If the exception is refused (offset with mitigations)
- Cap page_size and max page depth.
- Order by a stable indexed key and accept occasional duplicates; dedupe by id on the client.
- Add a time filter (e.g. last 30 days) to bound the offset range.
- Omit the total count.

## Not checked
I did not open the repo, its CLAUDE.md, the schema, or existing list endpoints. I do not know the DB engine or the indexes, or whether the table is partitioned. Confirm those before choosing the cursor columns.

## Queries run
none
