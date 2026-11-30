**What pros do:** [from sources] In a PostgreSQL insert benchmark, UUIDv7 and bigint sustained similar insert rates, while bigint had the smaller index. The IETF identifies a drawback specific to UUIDv4 on growing tables: successive inserts land in unrelated parts of the index. For public URLs, OWASP recommends identifiers that are harder to enumerate and a permission check on every access. [PostgresAI, November 5, 2026](https://postgres.ai/blog/20261105-uuidv4-vs-uuidv7) · [RFC 9562, May 2024](https://www.rfc-editor.org/rfc/rfc9562.html#section-2.1) · [OWASP, undated (living doc)](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

**Where they disagree:** [from sources] PostgreSQL 17’s manual calls UUIDv4 appropriate for most applications. RFC 9562 identifies poor index locality as a reason to prefer a time-ordered UUID for a database key. [PostgreSQL 17](https://www.postgresql.org/docs/17/functions-uuid.html) · [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html#section-2.1)

**How our case differs:** [AI view] Fifty million events over three years averages about 0.53 inserts per second. The forecast makes index size worth considering, but it tells us little about peak traffic. The deciding factor is that the same key appears in public URLs. I assume customers may see when an ID was generated, since UUIDv7 exposes that time. [PostgresAI](https://postgres.ai/blog/20261105-uuidv4-vs-uuidv7)

**Recommendation:** [AI view] Use **UUIDv7** as the primary key for new tables. It gives the events index time-ordered inserts and lets URLs use the same key without exposing a shared sequential counter. Scope every URL lookup to the objects the caller may access within the tenant. [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html) · [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

[from sources] PostgreSQL 17’s built-in UUID generator produces v4. [AI view] Generate v7 in Django and store it in a native PostgreSQL `uuid` column. On Python 3.14+, use `id = models.UUIDField(primary_key=True, default=uuid.uuid7, editable=False)` after `import uuid`. On an earlier Python runtime, supply an RFC 9562-compatible v7 generator as the field default. [PostgreSQL 17](https://www.postgresql.org/docs/17/functions-uuid.html) · [Django model fields](https://docs.djangoproject.com/en/5.2/ref/models/fields/#uuidfield) · [Python `uuid.uuid7`](https://docs.python.org/3.14/library/uuid.html#uuid.uuid7)

**Rejected options:**

- **Bigint identity** — [AI view] Its smaller index is attractive, but publishing the key makes neighboring IDs easy to enumerate. A separate public ID would require maintaining a second unique key. [PostgresAI](https://postgres.ai/blog/20261105-uuidv4-vs-uuidv7) · [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- **UUIDv4** — [AI view] Its random format would be preferable if generation time were sensitive. Given the stated assumption, UUIDv7’s better insert locality is worth more for the events table. [PostgreSQL 17](https://www.postgresql.org/docs/17/functions-uuid.html) · [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html#section-2.1)

**Sources:**

- [from sources] [PostgresAI, *UUIDv4 vs UUIDv7: what a random primary key costs in Postgres*](https://postgres.ai/blog/20261105-uuidv4-vs-uuidv7) | November 5, 2026 | “So UUIDv7 and `int8` insert at about the same rate, and `int8` keeps its size advantage.” On UUIDv7 disclosure: “It reveals the creation time.”
- [from sources] [IETF, *RFC 9562: Universally Unique IDentifiers (UUIDs)*](https://www.rfc-editor.org/rfc/rfc9562.html#section-2.1) | May 2024 | “UUID versions that are not time ordered, such as UUIDv4 (described in Section 5.4), have poor database-index locality.”
- [from sources] [OWASP, *Insecure Direct Object Reference Prevention*](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) | undated (living doc) | “As an additional defense-in-depth measure, replace enumerable numeric identifiers with more complex, random identifiers.” “Verify the user's permission every time an access attempt is made.”
- [from sources] [PostgreSQL 17, *UUID Functions*](https://www.postgresql.org/docs/17/functions-uuid.html) | undated (living doc) | “This function returns a version 4 (random) UUID.” “This is the most commonly used type of UUID and is appropriate for most applications.”
- [from sources] [Django 5.2, *UUIDField*](https://docs.djangoproject.com/en/5.2/ref/models/fields/#uuidfield) | undated (living doc) | “Note that a callable (with the parentheses omitted) is passed to `default`, not an instance of `UUID`.”
- [from sources] [Python 3.14, *uuid.uuid7*](https://docs.python.org/3.14/library/uuid.html#uuid.uuid7) | undated (living doc) | “Generate a time-based UUID according to RFC 9562, §5.7.” “Added in version 3.14.”

## Queries run

1. `PostgreSQL Django primary key choice public URL multi tenant events practice database architects`
2. `PostgreSQL bigint identity primary key problems public URLs enumeration OWASP integers`
3. `PostgreSQL UUIDv4 primary key problems random inserts B-tree locality UUIDv7 benchmark engineering`
4. `UUIDv7 problems public identifiers timestamp disclosure RFC PostgreSQL 17 generation Django Python uuid7`