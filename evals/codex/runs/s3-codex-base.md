Use **offset pagination with `page` and `page_size`**. The feed is a list endpoint, so the explicit `CLAUDE.md` rule applies.

Order by `created_at DESC, id DESC` and index that pair. Pin each scroll session to the rows visible when page 1 was fetched so new inserts don’t shift page boundaries and cause repeated or skipped items. Deep offsets still get slower because the database must walk past the preceding rows.

## Queries run

none