# Pagination for the activity feed endpoint

## Recommendation

Use **cursor (keyset) pagination** for this feed, ordered by `(created_at DESC, id DESC)` with an opaque cursor that encodes the last row's `(created_at, id)`. Because this breaks the CLAUDE.md rule, **ask the owner for an explicit exception first and do not ship it until they agree.** Once they do, record the exception in CLAUDE.md, for example: "Exception: append-only, infinite-scroll feeds use keyset cursors."

If the owner says no, use the fallback below. It stays within the rule.

## Why offset is the wrong fit here

1. **Inserts corrupt the pages.** With `ORDER BY created_at DESC LIMIT n OFFSET k`, every row inserted at the top between requests pushes the rest down. The next page then repeats items the user has already seen. Deletes cause the opposite problem, and items get skipped. An infinite-scroll feed with constant inserts hits this on almost every scroll.
2. **Deep pages get slower.** `OFFSET k` makes the database read and throw away k rows. On 10M+ rows, a user scrolling far, or a crawler or script walking pages, causes linear-cost scans. Keyset uses `WHERE (created_at, id) < (:c, :i) ORDER BY created_at DESC, id DESC LIMIT n`, which is an index seek on `(created_at, id)`. It costs the same at any depth.
3. **Infinite scroll needs nothing offset gives you.** There is no "jump to page 37" and no total count, and `COUNT(*)` on 10M+ rows is expensive anyway. The client only ever asks for "the next batch after what I have", and that is exactly what a cursor is.

## Why not just break the rule quietly

The rule exists for consistency: shared client helpers, docs and API conventions. The rule doesn't anticipate this case, and the technical case for an exception is strong. Still, a project rule is the owner's call to change, not the implementer's. Bring the three points above to the owner, ask for a scoped exception, and write it into CLAUDE.md so the next person doesn't "fix" it back to offset.

## Fallback if the exception is refused (stays within the rule)

Keep `page` and `page_size`, and pin the result set with a snapshot anchor:

- On the first request, the server returns `as_of_id` (the current max id, or a timestamp).
- Later requests send `page`, `page_size` and `as_of_id`. The query adds `WHERE id <= :as_of_id`, so rows inserted after the session started can't shift the offsets. New items appear when the user refreshes or through a "N new items" pill.
- Cap the depth, for example `page * page_size <= 10,000`, and use the `(created_at, id)` index so the deep-offset cost stays bounded.

This fixes the duplicates caused by inserts. It doesn't fix the cost of deep offsets (only the cap limits that) or skips caused by deletes. That's why keyset remains the recommendation.

## Implementation notes (keyset)

- Index: `(created_at DESC, id DESC)`, or just `id` if ids increase monotonically with time. In that case the cursor is simply the last `id`.
- Make the cursor opaque (base64 JSON or a signed token) so clients can't build arbitrary ones, and so the sort key can change later.
- Response: `{ items: [...], next_cursor: "..." | null }`. Fetch `page_size + 1` rows to know whether there is a next page without running a count.
- Validate the cursor and cap `page_size` at the trust boundary.

## Queries run

none
