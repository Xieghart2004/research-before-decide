# Research: primary key type for new multi-tenant Django + PostgreSQL 17 tables

Date: 2026-11-30

Decision: bigint identity vs UUIDv4 vs UUIDv7 as primary key for new tables. Context: multi-tenant SaaS, PostgreSQL 17, Django, main events table expected at 50M rows in 3 years, IDs appear in public URLs.

What pros do: Use a bigint identity column as the internal primary key, and keep random or time-ordered UUIDs for the places where the ID is exposed outside (API, URL). Where UUIDs are used as the primary key, UUIDv7 is preferred over UUIDv4 because its time order keeps B-tree inserts near the end of the index. (thebuild.com 2023-02-16; credativ.de 2025-12-05; search snippets from dev.to and the PostgreSQL 18 announcement.)

Where they disagree: Sources differ on how large the UUIDv7-vs-bigint gap is. Blog benchmarks show UUIDv7 close to bigint on insert and VACUUM, while others report bigint still faster and about half the index size. Source for the public-URL argument is for random keys, which is a point in favour of UUIDs for exposed IDs. The UUIDv4 fragmentation claim has one dissenting 2015 mailing-list reply. "none found" does not apply.

How our case differs: PostgreSQL 17 has no uuidv7() function (only gen_random_uuid(), which returns v4). UUIDv7 would have to be generated in Django/Python or by an extension. The 50M-row events table is large enough that a 16-byte key versus 8-byte key shows up in index size, and every secondary index stores the PK. IDs in public URLs raise an enumeration concern for bigint: a sequential ID lets a client guess other rows (this is a general security point, not from the sources here).

Recommendation: bigint identity as the primary key on new tables, plus a separate public UUID column (UUIDv7, generated in the application) for anything that appears in a URL. This is the pattern the sources recommend for exposed IDs. Do not use UUIDv4 as the primary key. Do not use UUIDv7 as the primary key unless cross-database key generation is required.

Rejected options:
- UUIDv4 as primary key: random inserts cause B-tree page splits and low leaf density. Quote verified (credativ.de). [from sources]
- UUIDv7 as primary key: viable, but 2x key width versus bigint, and PG17 has no native uuidv7(), so generation sits in the app. Better than v4, still behind bigint on size and speed. [from sources]
- bigint only, with no public UUID: rejected because IDs appear in public URLs (enumeration). [AI view]

## Sources and quote check

[from sources] "`bigint` values will be more performant in PostgreSQL than 128 bit values." - https://thebuild.com/blog/uuids-vs-serials-for-keys/ (blog post dated 2023-02-16 by its URL; opened in Step 3)
[from sources] "PostgreSQL has to move twice as much data (and store twice as much data on disk)." - same page
[from sources] "Purely random keys avoid this, and may be a good choice if the key is exposed to the public in an API or URL." - same page
[from sources] "This randomness causes frequent B-tree page splits, a highly fragmented primary key index..." - https://www.credativ.de/en/blog/postgresql-en/a-deeper-look-at-old-uuidv4-vs-new-uuidv7-in-postgresql-18/ (dated 2025-12-05 in search result; opened in Step 3)
[from sources] "The UUIDv7 primary key index was about 26–27% smaller, with fewer leaf pages and much higher average leaf density" - same credativ page (v7 vs v4 only, not vs bigint)
[from sources] "PostgreSQL 18 introduces native support for the new time-ordered UUIDv7 via uuidv7() function," - same credativ page
[from sources] Release notes entry: "Add UUID version 7 generation function uuidv7() (Andrey Borodin)" - https://www.postgresql.org/docs/18/release-18.html (opened in Step 3; the page does not contain the words "PostgreSQL 18 adds uuidv7()", the entry is the closest match)
[from sources] PostgreSQL 17 functions page lists only gen_random_uuid(), uuid_extract_timestamp() and uuid_extract_version(); gen_random_uuid(): "This function returns a version 4 (random) UUID." - https://www.postgresql.org/docs/17/functions-uuid.html (opened in Step 3)
[unverified] Cybertec: identity columns over serial; "make sure all your primary key columns are of type bigint." - https://cybertec-postgresql.com/en/?p=26230 . Page returned HTTP 403 on fetch; claim seen only in a search snippet.
[unverified] Hybrid pattern (identity BIGINT PK + public_id UUID) - search snippet only, the example schema was not opened.
[unverified] "UUIDv7 vs bigint" benchmark numbers (leaf density, index sizes, insert times) - blog and vendor posts from search snippets, not opened. Used only as direction, not as figures.
[unverified] "PostgreSQL 18 released September 2025" - from search result snippet, not from the release page.
[AI view] Enumeration risk for bigint IDs in public URLs; reason for the separate public UUID column.

Sources not opened (in search results only): dev.to articles (gabrielanhaia, Philip McClarence, Adil Khan, Iurii Rogulia, Ahmet Gedik), levelup.gitconnected.com, c-sharpcorner.com, sitepoint.com, classmethod.jp, pgedge.com, 2015 postgresql.org mailing list post (message-id 20151222124018.bee10b60b3d9b58d7b3a1839%40potentialtech.com).

Budget note: 5 standard searches used (the budget). No extended search run. Migration postmortems found were integer-to-bigint (Adzuna, Buildkite), not UUID-to-bigint, so "why we moved off UUID" has no direct postmortem; this is reported as a gap, not as evidence.

## Queries run

1. UUIDv7 vs bigint primary key PostgreSQL index performance
2. UUIDv4 primary key PostgreSQL index fragmentation problems
3. bigint identity versus UUID primary key PostgreSQL recommendation
4. why we moved off UUID primary keys to bigint postmortem
5. PostgreSQL 18 uuidv7 function release notes

Pages opened in Step 3 (WebFetch, not searches): https://www.postgresql.org/docs/18/release-18.html ; https://www.postgresql.org/docs/17/functions-uuid.html ; https://cybertec-postgresql.com/en/?p=26230 (403) ; https://www.credativ.de/en/blog/postgresql-en/a-deeper-look-at-old-uuidv4-vs-new-uuidv7-in-postgresql-18/ ; https://thebuild.com/blog/uuids-vs-serials-for-keys/
