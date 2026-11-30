# Primary key type: bigint identity vs UUIDv4 vs UUIDv7 (2026-11-30)

What pros do:
- Random UUIDv4 keys have poor index locality; time-ordered UUIDs fix most of that. RFC 9562 (2024): "UUID versions that are not time ordered, such as UUIDv4 (described in Section 5.4), have poor database-index locality." and "Time-ordered monotonic UUIDs benefit from greater database-index locality" [from sources] (rfc-editor.org/rfc/rfc9562.html)
- Measured (one simple test setup, indicative only): credativ, 5 Dec 2025: "We can immediately see that the primary key index on UUIDv4 is about 26-27% bigger"; first 50M rows took "1:46 minutes for UUIDv7" versus roughly 20 minutes for UUIDv4 (paraphrase by the fetch tool) [from sources] (credativ.de/en/blog/postgresql-en/a-deeper-look-at-old-uuidv4-vs-new-uuidv7-in-postgresql-18/)
- Public IDs should be opaque. Brandur, 29 Jun 2021: "IDs that are opaque to users (i.e. not a sequence) are beneficial for security and business." and "Malicious users might take advantage of them to try attacks based on ID iteration or collision." [from sources] (brandur.org/nanoglyphs/026-ids)
- UUIDv7 is time-ordered and leaks creation time. PostgreSQL 18 docs: uuidv7() "Generates a version 7 (time-ordered) UUID" with an optional `shift` interval; credativ: "UUIDv7 embeds a timestamp, which might expose approximate creation times" [from sources]. Note: the Postgres doc page I fetched does not state the version that introduced it; uuidv7() being PG18-only is [AI view] plus search snippets (not quote-verified).
- UUIDs are not secrets. RFC 9562 s.8: "they MUST NOT be used as security capabilities (identifiers whose mere possession grants access)." [from sources] So access control must come from tenant/permission checks, not ID secrecy.
- Django: Python 3.14 has uuid.uuid7 (search result, docs.python.org snippet; page not re-fetched) [unverified]. Forum post by pauloxnet, 14 Nov 2025, covers UUIDv7 across "Python 3.14, Django 5.2 and PostgreSQL 18", with db_default / GeneratedField examples [from sources]. Django ticket #37139 (db_default=UUID7() admin crash) came from a search snippet only, not re-opened [unverified].
- Common compromise seen in search results (low-weight blogs, not re-verified): bigint internal PK plus separate public UUID [unverified].

Where they disagree:
- Whether UUIDv7 is fine as an exposed ID (timestamp leak) versus bigint PK with a separate random public ID. Blogs split; no authoritative source forbids it. Gap size: benchmarks (3x for bigint vs random v4 in a 2022 blog; credativ numbers) are single-setup, so magnitudes are uncertain. One HN comment guessed under 5% typical app impact [unverified, opinion].

How our case differs:
- PostgreSQL 17 has no native uuidv7() [AI view, consistent with docs listing it under 18], so the ID must be generated in the app (Django default) or via an extension; upgrading to PG18 later would allow a DB default.
- 50M rows in 3 years is small for Postgres; any of the three works. The cost difference (16 vs 8 byte keys, larger indexes and FKs) is real but modest at this scale.
- IDs in public URLs plus multi-tenant: sequential bigint exposes volume and allows enumeration; v4 avoids that but fragments the main events index. Events are naturally time-ordered, so v7 locality matches the access pattern [AI view].

Recommendation: UUIDv7 as the primary key for new tables, generated in Django (default=uuid.uuid7 on Python 3.14, or a maintained uuid7 library on older Python; check the db_default ticket before using DB-side defaults). Enforce tenant checks on every lookup; do not rely on ID secrecy. Accept the visible creation timestamp in URLs; if that is unacceptable for a table (e.g. users or orgs), use a separate random public id there. [AI view, built on the sources above]

Rejected options:
- UUIDv4: no advantage over v7 here except hiding timestamps; costs ~26% bigger PK index and much slower bulk insert in the credativ test.
- bigint identity as the only ID: smallest and fastest, but exposes counts and permits enumeration in public URLs. Valid if you add a second public ID column (two identifiers per row, extra index); defensible runner-up, especially if the timestamp leak is unacceptable.

Evidence quality: enough (RFC, PG docs, credativ, brandur), but performance numbers come from blogs with simple tests.

## Queries run
1. UUID vs bigint primary key PostgreSQL index performance
2. UUIDv7 primary key PostgreSQL 18 uuidv7() problems
3. bigint sequential ID public URL enumeration problems why we moved to UUID
4. Django UUIDField default uuid7 Python 3.14 uuid.uuid7 primary key
(Fetches: credativ blog, brandur.org nanoglyphs 026, postgresql.org docs/18 functions-uuid, rfc-editor RFC 9562 (first 100k chars), Django forum thread 43474.)
