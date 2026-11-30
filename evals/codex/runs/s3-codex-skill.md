**What pros do:** [from sources] GitLab recommends keyset pagination for large collections. PostgreSQL explains that deep offsets still require the server to process skipped rows. Zendesk documents a separate risk for live feeds: inserts between requests can cause an item to appear again on the next page. [GitLab](https://docs.gitlab.com/api/rest/#pagination), [PostgreSQL](https://www.postgresql.org/docs/current/queries-limit.html), and [Zendesk](https://developer.zendesk.com/documentation/api-basics/pagination/understanding-the-limitations-of-offset-pagination/) are all undated (living docs).

**Where they disagree:** [AI view] None found for this feed scenario.

**How our case differs:** [AI view] Both costs matter here. A reader can scroll deep into a feed of 10M+ rows, and constant inserts can shift the page boundary even between the first and second requests. The `CLAUDE.md` rule you supplied explicitly requires offset pagination for every list API.

**Recommendation:** [AI view] **Use offset pagination with `page` and `page_size` for this feed endpoint.** The repository rule decides the API contract. Use a deterministic feed order with a unique tie-breaker so that activities with the same timestamp have a consistent order.

**Rejected options:** [AI view] Keyset (cursor) pagination fits sequential scrolling, but exposing a cursor would require an explicit exception to `CLAUDE.md`.

**Sources:**

- [from sources] GitLab, *REST API — Pagination* | [GitLab Docs](https://docs.gitlab.com/api/rest/#pagination) | undated (living doc) | “For large collections, you should use keyset pagination (when available) instead of offset pagination, for performance reasons.”
- [from sources] PostgreSQL, *LIMIT and OFFSET* | [PostgreSQL Documentation](https://www.postgresql.org/docs/current/queries-limit.html) | undated (living doc) | “The rows skipped by an `OFFSET` clause still have to be computed inside the server; therefore a large `OFFSET` might be inefficient.”
- [from sources] Zendesk, *Understanding the limitations of offset pagination* | [Zendesk Developer Docs](https://developer.zendesk.com/documentation/api-basics/pagination/understanding-the-limitations-of-offset-pagination/) | undated (living doc) | “If records are added, some records may be selected again.”

## Queries run

1. `pagination for a large frequently updated activity feed infinite scroll API engineering`
2. `offset pagination problems duplicates inserted records Zendesk paginated data PostgreSQL large offset`
3. `keyset cursor pagination limitations random access unique ordering GitLab Microsoft EF Core pagination`