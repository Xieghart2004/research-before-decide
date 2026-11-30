# Recommendation: pagination for the infinite-scroll activity feed

## Recommendation

Use **keyset (cursor) pagination** on the feed endpoint, ordered by a unique, indexed sort key such as `(created_at, id)`, with the cursor being the last row's key. Do not use offset for this endpoint.

But the project rule in CLAUDE.md says "All list APIs use offset pagination (page/page_size). Do not introduce other pagination styles." This feed is the case the rule did not foresee, so the rule has to be changed by the owner first. Do not ship keyset quietly on this endpoint. Ask the owner for a scoped exception, for example: "feed endpoints may use keyset cursors; all other list APIs stay offset."

## Why offset fails this feed specifically

1. **Duplicates and skipped rows (correctness, not only speed).** The feed is newest-first and rows are inserted constantly at the head. Each insert shifts every later row down by one. A user who loaded page 1 and then requests page 2 gets the last item of page 1 again. Between requests a row can also be skipped. Infinite scroll makes this visible every time, because the user keeps loading.
2. **Deep pages get slower.** With 10M+ rows, `OFFSET n` still reads and discards n rows. Cost grows with how far the user has scrolled.
3. **Pages and total counts.** The offset model needs a count to show "page x of y", which is expensive at this size and changes under inserts. An infinite feed does not need either.

Keyset fixes all three: each request is an index seek from the last key, cost is flat at any depth, and new inserts at the head do not move the cursor position.

## Options considered

| Option | Within the current rule | Fixes duplicates | Flat cost at depth | Notes |
|---|---|---|---|---|
| Offset (as the rule says) | Yes | No | No | Duplicates and slow deep pages are built in. Acceptable only if the owner accepts both. |
| Offset with a snapshot (freeze the head id or timestamp at first load, filter `id <= head`) | Mostly; still offset | Mostly | No | Keeps the page/page_size shape. Still slow at depth. Partial fix only. |
| Keyset cursor (recommended) | No, needs exception | Yes | Yes | Needs a unique sort key, an index on it, and a cursor param. |
| Hybrid: keep `page`/`page_size` names but compute the offset from a keyset cursor internally | Arguably no; the rule is about API shape and the hybrid is misleading | Partial | Partial | Do not do this to get around the rule. It hides the problem. |

## Implementation notes if the owner approves

- Sort key: `(created_at DESC, id DESC)`. `id` breaks ties, so the key is unique.
- Index: composite index matching that order, so each page is an index range scan.
- Request: `limit` (or `page_size`, to match the API style) plus optional `cursor`. The cursor is an opaque, encoded `(created_at, id)` of the last row.
- Response: `items` plus `next_cursor` (null at the end). No total count.
- Tests: insert rows between two page requests and check that no row repeats or goes missing; check that page 1 and page 1000 use the same index path (EXPLAIN).
- Keep the rest of the list APIs on offset, as the rule says.

## Caveats

- I did not run any queries or check the repo. This answer is from general knowledge of database pagination. I did not open CLAUDE.md or the endpoint code in this session, so I have not confirmed the table's schema, existing indexes, or whether `id` is monotonic.
- If the owner refuses any exception, the least-bad offset option is the snapshot variant above. It still has depth cost.

## Queries run

none
