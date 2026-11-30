# Primary key type for new tables (PostgreSQL 17 + Django, multi-tenant, public IDs)

Date: 2026-11-30 (from `date`). Skill: research-before-decide (Steps 2-5; Steps 1 and 6 skipped per eval instructions; searches and re-checks done inline, no subagent).

## Report

**What pros do:**
- Random UUIDv4 keys hurt B-tree inserts. Each insert lands on a random leaf page, which costs buffer cache and inflates WAL. Tomas Vondra (EDB, 2016-11-23): "With `BIGSERIAL` primary key this produces ~2GB of WAL, while with `UUID` it's more than 40GB." Same article: "UUID values are inherently random, turning even simple INSERT workload into random index updates." https://www.enterprisedb.com/blog/impact-full-page-writes `[from sources]`
- In a 2024 benchmark, UUIDv7 came close to bigint and UUIDv4 fell behind. Jeremy Schneider, ardentperf (2024-02-03), on v4: "the primary key index is consuming a huge amount of the buffer cache in order to support new data being inserted". On v7: "my uuidv7 performance is so good it basically matched bigint". https://ardentperf.com/2024/02/03/uuid-benchmark-war/ `[from sources]` (one author, one workload. He expected concurrent queries to change the result.)
- The standard prefers time-ordered UUIDs for database keys. RFC 9562 (IETF, 2024-05): "Time-ordered monotonic UUIDs benefit from greater database-index locality." Also: "Implementations SHOULD utilize UUIDv7 instead of UUIDv1 and UUIDv6 if possible." https://www.rfc-editor.org/rfc/rfc9562 `[from sources]`
- PostgreSQL added native v7 in version 18, not 17. PostgreSQL project (2025-09-25): "PostgreSQL 18 also adds UUIDv7 generation through the `uuidv7()` function, letting you generate random UUIDs that are timestamp-ordered to support better caching strategies." https://www.postgresql.org/about/news/postgresql-18-released-3142/ `[from sources]`
- Security guidance says not to expose enumerable IDs, but random IDs are defence in depth and never replace access checks. OWASP IDOR Prevention Cheat Sheet: "As an additional defense-in-depth measure, replace enumerable numeric identifiers with more complex, random identifiers." Also: "However, even with complex identifiers, access control checks are essential." https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html `[from sources]` (the page is undated: it is a living document.)

**Where they disagree:**
- Whether exposing v7 is acceptable:
  - Aiven (2025-10-13) says v7 "leaks the record's creation time" and "This leakage is primarily a privacy concern". They pass on that "Experts recommend using UUIDv7 only for internal keys" and "exposing a separate, truly random UUIDv4 as an external identifier." https://aiven.io/blog/exploring-postgresql-18-new-uuidv7-support `[from sources]`
  - RFC 9562 plays the risk down: "Timestamps embedded in the UUID do pose a very small attack surface." `[from sources]`
- Whether bigint should stay the internal key. Some practitioner posts suggest a bigint PK plus a separate UUID public column, to keep 8-byte keys in every FK and index (DEV Community 2026 post, low weight, quote not re-checked). `[unverified]`
- Size of the v4 penalty. One search summary says it is negligible at around 100K rows with low write concurrency. `[unverified]` (no page re-opened)

**How our case differs:**
- Scale: 50M rows in 3 years is modest. A 16-byte key index for 50M rows is on the order of 1.5-2 GB, against about 1 GB for bigint. That fits in RAM on a normal managed Postgres, so the large WAL and cache penalties in the EDB test are weaker for us. Random v4 still costs more as the table grows and once the index no longer fits in cache. `[AI view]`
- IDs are in public URLs and the app is multi-tenant:
  - bigint IDs make enumeration easy. OWASP above `[from sources]`.
  - bigint IDs also tell one tenant how many rows others create (business-volume leak). `[AI view]`
- PostgreSQL 17 has no `uuidv7()`, so v7 values must come from the app or an extension until an upgrade to 18. PostgreSQL 18 release note above `[from sources]`.
  - In Django: `UUIDField(primary_key=True, default=<v7 generator>)`. The generator is Python 3.14's `uuid.uuid7()` or a small package on older Python. `[AI view]` (not searched)
  - RFC 9562 notes database-generated UUIDs give the best monotonicity. App-generated v7 from several workers is only roughly ordered, which is still far better than v4. `[AI view]`, building on RFC 6.13 `[from sources]`
- Creation time in an event ID is rarely sensitive. It may be sensitive for some tables, such as user or account IDs that show signup date. `[AI view]`

**Recommendation: UUIDv7 as the primary key for new tables.**
- One key serves as both the PK and the public URL ID. No second lookup column, no mapping layer.
- Insert locality is close to bigint (ardentperf, RFC 9562) and it is not enumerable.
- On PG17, generate it in Django (`default=` callable). Switch the default to the database's `uuidv7()` after an upgrade to PG18. Stored values are the same type, so no data migration is needed. `[AI view]`
- Exception: on a table where creation time is private (users, accounts), add a separate random public token for URLs, as Aiven suggests. The PK stays v7.
- Always check tenant ownership on every lookup (OWASP). The ID type is not the access control.

**Rejected options:**
- **bigint identity:**
  - Smallest and fastest `[from sources]`.
  - Sequential IDs in public URLs are enumerable (OWASP) `[from sources]` and leak cross-tenant volume `[AI view]`.
  - It needs a second random public-ID column and unique index on every exposed table. That adds code and storage, which cancels most of the size win at 50M rows. `[AI view]`
- **UUIDv4:**
  - Not enumerable and leaks no timestamp.
  - Random inserts cost cache and WAL (EDB, ardentperf) `[from sources]`.
  - It has no advantage over v7 except hiding creation time, and the exception above covers that case more cheaply. `[AI view]`

**Step 5 (conflicts with user rules):** none found. The project rules say nothing about database key types.

## Queries run

1. `PostgreSQL primary key choice bigint identity vs UUID benchmark` (neutral)
2. `UUIDv4 primary key problems postgres index write amplification WAL` (failure query, UUIDv4)
3. `UUIDv7 drawbacks timestamp leak security public identifier` (failure query, UUIDv7)
4. `sequential integer IDs in URLs enumeration IDOR problems why we moved off auto-increment` (failure query, bigint)
5. `PostgreSQL 18 uuidv7 function release notes PostgreSQL 17 generate UUIDv7`

Pages re-opened for the Step 3 quote check (all quotes found): ardentperf.com uuid-benchmark-war, enterprisedb.com impact-full-page-writes, aiven.io exploring-postgresql-18-new-uuidv7-support, OWASP IDOR cheat sheet, postgresql.org PG18 release news, rfc-editor.org RFC 9562.
