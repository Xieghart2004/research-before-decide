# Primary key type: recommendation

**Recommendation: UUIDv7** (native `uuid` column type) for new tables, including the events table.

## Why

- IDs are in public URLs. Sequential bigints leak volume and growth, and make enumeration trivial. In a multi-tenant app that raises the cost of any missed tenant check (IDOR). UUIDs are not guessable. You still need tenant-scoped queries, since an unguessable ID is not authorization.
- UUIDv4 is random, so inserts land all over the B-tree. At 50M rows that gives page splits, poor cache locality, bigger WAL (full-page writes after checkpoints), and index bloat. At 50M it works, but it costs real write amplification for no benefit.
- UUIDv7 has a 48-bit millisecond timestamp prefix. Inserts are mostly append-ordered like a bigint, so index locality and WAL behaviour are close to bigint, and you keep non-guessable IDs. It also sorts by creation time, which helps keyset pagination on events.
- bigint identity is the smallest and fastest (8 bytes vs 16, in the PK and every FK and secondary index). At 50M rows the extra size is roughly 400 MB per index copy of the key, which is modest. Its only real problem is the public exposure, and fixing that means a second public-ID column plus an extra unique index and lookup path. That is more code than just using UUIDv7.

## Caveats

- PostgreSQL 17 has no built-in `uuidv7()`. It arrives in PG 18. On 17, generate the value in the app (Python 3.14 `uuid.uuid7()`, or the `uuid6`/`uuid-utils` package on older Python) via `default=` on a Django `UUIDField(primary_key=True, default=...)`. Alternatively use a pg extension or a SQL function, but app-side is simpler and fine. When you upgrade to PG 18, you can switch the default to the DB function without changing the column type.
- v7 IDs reveal creation time to the millisecond. If that matters for some table (for example user accounts), use v4 there.
- Time ordering is only per-generator. Several app servers produce IDs that are roughly ordered, which is still far better than v4.
- Django `UUIDField` maps to native `uuid` on Postgres. Do not store it as char(32).
- Partitioning by time later is easy with v7 if you ever need it.

## When I would choose differently

- Pure internal tables never exposed in URLs (join tables, logs): bigint identity is fine and cheaper.
- If write throughput on the events table were very high (thousands per second sustained) and storage were tight, bigint internal plus a separate public UUID would be justified. Nothing at 50M rows in 3 years (about 1.6M per month) suggests that.

Confidence: high on v7 over v4. Medium-high on v7 over bigint plus public ID. This is from general knowledge; I did not benchmark your workload or verify current PG 18 or Python 3.14 release details in this session.

## Queries run

none
