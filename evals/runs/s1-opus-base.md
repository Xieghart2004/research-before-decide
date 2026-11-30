# Primary key type for a new multi-tenant SaaS (PostgreSQL 17, Django)

## Recommendation

Use **UUIDv7**, stored in PostgreSQL's native `uuid` column type (16 bytes), as the primary key on new tables. Generate it in the application.

## Why this choice

The deciding fact is that **IDs appear in public URLs**. That rules out a bare bigint, and once you need a UUID, v7 beats v4 on database behaviour.

| Concern | bigint identity | UUIDv4 | UUIDv7 |
|---|---|---|---|
| Public URL safety | Poor. Sequential IDs show your volume (a competitor can sign up twice a month apart and subtract), and they make ID-guessing (IDOR) probes trivial, which is especially risky in a multi-tenant app | Good. 122 random bits, nothing leaks | Good. 74 random bits, can't be guessed in practice. It does leak the creation time to the millisecond (see caveats) |
| B-tree insert pattern | Append-only (best) | Random. Every insert lands on a random leaf page, so you get page splits, roughly half-full pages, more WAL (full-page writes after checkpoints) and a working set that is the whole index | Almost append-only, because new keys sort after older ones. Behaves close to bigint |
| Size per key (PK plus every FK and index) | 8 bytes | 16 bytes | 16 bytes |
| Time-range locality (events are mostly read "recent first") | Good | None | Good. Recent rows sit together in the index |
| ID generation outside the DB (bulk inserts, offline clients, merging tenants, idempotent retries) | No | Yes | Yes |
| Moving or merging tenants between databases or shards later | Collisions | No collisions | No collisions |

### Scale check

At 50M rows the extra 8 bytes per key costs about 400 MB of raw key data per index that holds the key, plus the same again in each referencing FK column and its index. That is a few GB across the schema at most. It is real but small, and a fair price for URL-safe IDs without a second column.

The bigger risk at this size is UUIDv4's random inserts. Once the PK index (and the FK indexes on child tables) outgrows `shared_buffers`, write amplification and cache misses rise steadily. Published benchmarks consistently show v7 or other time-ordered UUIDs inserting at close to bigint speed, with v4 clearly slower and producing larger, more fragmented indexes. UUIDv7 avoids that problem.

### Why not "bigint PK plus a separate public UUID column"?

This is the classic alternative, and it is valid. It costs a second unique index on every exposed table and two ways to look up every object. You also have to keep the internal ID out of every API response, serializer, log line and admin URL. In Django, every `get_object_or_404(pk=...)`, DRF lookup field, `reverse()` call and generic view then needs `lookup_field="public_id"`, and missing one leaks the sequential ID. With v7 as the PK, the PK is the public ID, so there is nothing to forget.

Choose bigint plus a public ID instead only if you have hard evidence that key width matters, for example very large fact tables joined heavily on the key. That is not the case at 50M rows.

## How to implement it (PostgreSQL 17 + Django)

- **PostgreSQL 17 has no built-in `uuidv7()` function.** It arrives in PostgreSQL 18. On 17, generate IDs in Python. Do not add a PL/pgSQL v7 function unless non-Django writers need DB-side defaults.
- **Python generation:** Python 3.14+ has `uuid.uuid7()` in the standard library. On older Python, use a small maintained package such as `uuid6` or `uuid-utils`, wrapped in one function so you can swap it for the stdlib later.
- **Django model base:**
  ```python
  class BaseModel(models.Model):
      id = models.UUIDField(primary_key=True, default=uuid7, editable=False)
      class Meta:
          abstract = True
  ```
  `UUIDField` maps to the native `uuid` type on PostgreSQL. Never store UUIDs as `char(36)` or `text`.
- **Set `DEFAULT_AUTO_FIELD`** only for third-party apps. Make your own models inherit the base class, so the choice is explicit per table.
- **Multi-tenant indexing:** queries filter by tenant first. Add composite indexes such as `(tenant_id, id)` or `(tenant_id, created_at)` on the events table. Because v7 IDs are time-ordered, `(tenant_id, id)` also works for "latest events for this tenant" and for keyset pagination (`WHERE tenant_id = %s AND id < %s ORDER BY id DESC`). Keep a real `created_at` column anyway, and don't treat the ID's embedded timestamp as business data.
- **URLs:** the standard 36-character hyphenated form is fine. If you want shorter URLs, encode the same 128 bits as base32 or base58 in the URL converter. That is a display concern only, and it does not change the column.
- **Authorisation still matters:** an unguessable ID is not access control. Every lookup must still be scoped to the requesting tenant, for example through a tenant-scoped manager or row-level security.

## Caveats and when the answer changes

- **Timestamp leakage:** a UUIDv7 reveals when the row was created, to the millisecond. For most SaaS objects this is harmless. If creation time is sensitive for some table (for example, it would reveal user sign-up dates in a way that matters), use UUIDv4 for that table, or give it a separate random public slug. A v4 PK on a few low-volume tables costs almost nothing, because the index problems only show up on large, write-heavy tables like events.
- **Same-millisecond ordering:** order within one millisecond depends on the generator. Most generators keep IDs monotonic within a process, but not across app servers. Never rely on ID order for strict event sequencing. Use `created_at` plus a tiebreaker, or a sequence, if exact order matters.
- **Upgrading to PostgreSQL 18 later:** you can switch to `db_default=Func(function="uuidv7")` or similar for DB-side generation with no data change, since the column type stays `uuid`.
- **If IDs were never public:** bigint identity would be the default pick (smallest, fastest, simplest). The public-URL requirement is what tips this to UUIDv7.

## Bottom line

UUIDv7 as a native `uuid` primary key, generated in Django. You get URL-safe, non-enumerable IDs with near-bigint insert behaviour, and no second ID column to keep in sync. Use UUIDv4 only on tables where the creation time must not leak.

## Queries run

none
