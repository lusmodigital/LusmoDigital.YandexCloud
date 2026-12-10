# Indexability Audit

- Site: `local`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 6 |
| WORTHY | 3 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 3 |
| Hard failures | 3 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/2017/03/` | 72 | NOT-INDEXABLE | canonical, sitemap, word_count, meta_description, structured_data |
| `/2017/03/09/hello-world/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
| `/author/admin/` | 72 | NOT-INDEXABLE | canonical, sitemap, word_count, meta_description, structured_data |
| `/category/uncategorized/` | 72 | NOT-INDEXABLE | canonical, sitemap, word_count, meta_description, structured_data |
| `/sample-page/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
