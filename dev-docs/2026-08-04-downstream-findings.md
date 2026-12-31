# Dev notes

Dated, additive notes from using wp-index in the field. Newest first. These are observations and gaps found downstream, not a changelog - see git history for releases.

---

## 2026-12-21 - page-builder pages come back as raw shortcodes

**Fixed 2027-01-01.** WPBakery and Divi shortcodes are removed, the inner text stays, and the item is marked in the `page_builder` column and the run summary. Text kept in a shortcode's settings is still missing.

**Found in** pro-marketing-web-agency, clients/honour-health/research/ingest/wp-2026-12-21/, against honourhealth.com.au (v0.2.3, WordPress 4.9.26, WPBakery js_composer with the Bridge theme).

**Behaviour.** For every page built with WPBakery, the extracted body is the raw `[vc_row]`, `[vc_column]` and `[vc_column_text]` shortcodes with the text inside them, not rendered HTML. Seven of the nine pages carried them (2 to 18 shortcodes each); the eight posts, written in the classic editor, came back clean. Word counts and SEO scores on those pages are therefore inflated or wrong, and the text is not usable as copy without stripping.

**Why.** `content.rendered` in the REST response runs `the_content`, but WPBakery registers its shortcodes only on front-end page loads, so the REST context leaves them unexpanded.

**Worked around by** taking the copy from a wget mirror of the rendered pages and using wp-index only for dates, titles and checking.

**Possible fix.** Detect `[vc_` (and similar builder shortcodes such as `[et_pb_`) in a body, flag the item in the index, and either strip the shortcode tags while keeping their inner text, or fetch the item's public `link` and take the main content from the rendered HTML.

---

## 2026-10-15 - a blocked users endpoint leaves every author as "Author N"

**Fixed 2027-01-01.** `--authors <file.json>` supplies the names, and the run summary counts the unnamed items for each author id with an example page. Reading bylines from the page was not built.

**Found in** pro-marketing-web-agency, clients/wide-bay-kids/research/ingest/, against widebaykids.com.au (v0.2.2, then v0.2.3).

**Behaviour.** The site's security plugin answers /wp-json/wp/v2/users and /users/me with a 302 to the homepage, even for a valid Application Password, and anonymous requests get a 403 at the host's edge. 0.2.3 already handles the credential check by falling back to a draft-posts query. But `fetch_users` still returns an empty map, and `_embedded.author` is empty too, so `resolve_author` writes "Author 10" on 2,165 of 2,361 items. welcometobundaberg.com, on the same host and plugins, did embed the author name, so the embed is not reliably blocked.

**Downstream workaround.** The client's launcher (`wbk_wp_index.py`) wraps `fetch_users` to fall back to an `authors.json` map of id to name, read from the public bylines (`rel="author"` links, or schema.org `"@type":"Person","name"` in the page). It gave three names for four ids. The fourth owned only store pages with no byline.

**Possible fix.** When `fetch_users` comes back empty, collect one published post URL per unresolved author id and read the byline from the page HTML, or accept an `--authors <file.json>` map. Either way, say in the run summary how many items fell back to "Author N", because today it is silent.

---

## 2026-08-04 - `reconcile_orphans` sweeps non-content files into `orphaned/`

**Fixed 2027-01-01.** `CLAUDE.md`, `README.md`, `AGENTS.md` and dotfiles stay put (`REPO_FILES`). Vendored copies need the new file.

**Found in** `idd-blog-index`, running v0.2.2 vendored, against both the main site and the academy.

**Behaviour.** `reconcile_orphans(type_dir, written_paths, orphan_root)` moves every file in `type_dir` that is not in `written_paths` into `orphan_root`. That is correct for content whose post has left the site, which is the function's purpose. But it does not distinguish content from **repository files that live alongside content**.

On every extraction run it moved:

- `output/articles/CLAUDE.md`
- `output/pages/CLAUDE.md`

Those are per-directory documentation that `idd-blog-index`'s own root `CLAUDE.md` documents as expected to exist. Nothing is lost (the move is a move, not a delete) but it recurs on every run, it makes the diff noisy, and a session that does not notice will commit the repo's own docs into an `orphaned/` folder.

**Suggested fix.** Skip dotfiles and a small set of known repo filenames when collecting orphan candidates. Something like:

```python
SKIP = {'CLAUDE.md', 'README.md', '.gitkeep', '.DS_Store'}
# ... when scanning type_dir for orphan candidates:
if path.name in SKIP or path.name.startswith('.'):
    continue
```

A caller-supplied `ignore` set would be more flexible than a hardcoded list, since a consumer may keep other sidecar files in the same directory.

**Why it was not fixed downstream.** `idd-blog-index` vendors `wp_index.py` byte-identical to upstream and its CLAUDE.md states the file is never hand-edited - improvements belong here. The workaround there is to move the two files back after each run.

---

## 2026-08-04 - `_embed` is a reliability risk on large or slow WordPress sites

**Fixed 2027-01-01.** The first page that fails with `_embed` and loads without it turns `_embed` off for the rest of the run, and the summary names the content types affected.

**Found in** `idd-blog-index`'s academy extractor (not wp-index code itself, but relevant to anything built on this pattern).

`academy.instituteofdigitaldentistry.com` runs WordPress plus LearnDash plus Patchstack with ~141 courses. Embedding author and featured media per item progressively degraded as the site grew - `per_page=50` began returning 500s, then `per_page=20` did too, and by 4 August the request was **timing out** rather than erroring, which killed the run outright. The identical request without `_embed` returns 200 immediately.

**Worth building in.** Treat `_embed` as best-effort rather than required. On the first failure, drop it for the remainder of the run and continue with whatever fallbacks the record-processing step already has (author name, featured image), then report the degradation. Failing an entire multi-hundred-item crawl because an optional enrichment parameter timed out is the wrong trade.

The downstream fix is in `idd-blog-index/extract-wp-academy.py`, `fetch_all_courses()`, if a reference implementation is useful.
