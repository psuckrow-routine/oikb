# Zotero HTML Snapshot Extraction — Implementation Plan

Status: draft, no code yet.
Target: `main` (upstream), no docling.

## Problem

`ZoteroConnector.build_manifest()` filters attachments through
`_is_pdf_attachment` (zotero.py:234). Zotero items of type `webpage`,
`blogPost`, `forumPost`, etc. carry an attachment with
`contentType: "text/html"` — the saved page snapshot. That filter drops
them silently, so users who build their library with the "Save to Zotero"
browser connector never see those pages in their KB.

This PR adds HTML snapshot ingestion through the existing pipeline. It
**does not** introduce docling or any other remote extractor — it lands
cleanly on top of upstream `main` and runs on the existing `[zotero]`
extra, with `[web]` as a soft optional for better text quality.

## How Zotero snapshots work

When the browser connector saves a page, Zotero creates two linked items:

- A **parent item** of type `webpage` / `blogPost` / `forumPost` / etc.,
  carrying metadata (`title`, `url`, `accessDate`, …).
- An **attachment child** describing the stored bytes:
  - `itemType: "attachment"`
  - `linkMode: "imported_url"` — Zotero downloaded and stored the page.
  - `contentType: "text/html"` — identifies it as an HTML snapshot.
  - `title: "Snapshot"` by default, or the page title.

The stored "file" for `imported_url` is a **zip** containing `index.html`
plus image/CSS/JS assets. It is retrievable via:

- **Zotero cloud storage** — `GET /items/<key>/file` returns the zip blob
  (handled transparently by `pyzotero`'s `Zotero.file()`).
- **WebDAV** — `<webdav_url>/<key>.zip` returns the same zip layout, which
  is what the existing `_webdav_file` already fetches for PDFs.

Other HTML-bearing link modes we need to recognise:

| `linkMode`      | `contentType` | Storage           | Reachable? |
|-----------------|---------------|-------------------|------------|
| `imported_url`  | `text/html`   | Zotero zip        | yes — unzip, read `index.html`   |
| `imported_file` | `text/html`   | Zotero raw bytes  | yes — body is already the HTML   |
| `linked_file`   | `text/html`   | User's local path | no — skip                        |
| `linked_url`    | `text/html`   | None              | no — skip                        |

**Zotero's own full-text index.** Zotero runs an indexer over snapshots
just like PDFs. `/items/<key>/fulltext` already returns extracted text
for HTML attachments when the indexer has caught up. The existing
`_attachment_text` path tries `fulltext_item` first and short-circuits on
a hit, so for the common case we never need to parse HTML client-side.
The HTML parser only runs on the miss path.

## Design

### 1. Loosen the attachment filter

Rename `_is_pdf_attachment` → `_is_supported_attachment`. Accept:

- `contentType == "application/pdf"` → PDF path (unchanged).
- `contentType == "text/html"` **and** `linkMode in {imported_url,
  imported_file}` → HTML path.
- Title or path ending in `.pdf` / `.html` / `.htm` → fallback inference,
  same semantics.

Explicitly reject `linked_url` / `linked_file` for HTML (no bytes to
fetch). An `ZOTERO_SKIP_HTML=true` env flag bypasses the new HTML branch
entirely for users who want strict prior behavior.

### 2. Content-type dispatch in `_attachment_text`

The existing path is PDF-specific at two points: the local variable name
(`pdf_bytes`) and the `_extract_pdf_text` call. Shape after the change:

```
# fulltext short-circuit stays identical — works for both.
text = _zot.fulltext_item(key).get("content", "")
if text:
    return text

file_bytes = _download(key)  # Zotero cloud or WebDAV
if content_type == "application/pdf":
    return _extract_pdf_text(file_bytes)
# text/html
html_bytes = _unwrap_html_bytes(file_bytes)
return _extract_html_text(html_bytes)
```

`_unwrap_html_bytes` reuses the existing `zipfile` import. If the bytes
are a zip, pick the largest `.html` member (favours `index.html` by size
over asset HTML fragments). Otherwise decode as raw HTML — that's the
`imported_file` path.

Store `content_type` on `_ZoteroFile` so dispatch doesn't need to re-walk
the attachment dict.

### 3. HTML-to-text helper (shared)

`web.py` already carries `_html_to_text` (BeautifulSoup with a stdlib
regex fallback — `web.py:20-32`). Promote it to a new tiny module
`src/oikb/_text.py` and import from both `web.py` and `zotero.py`. Zero
behavior change; one duplicated helper collapses into one.

### 4. WebDAV loop

`_webdav_file`'s zip loop only matches `.pdf` today. Pass `content_type`
in and return the first matching extension (`.pdf` for PDFs, largest
`.html` for snapshots — same "prefer index.html" rule as above).

### 5. Filename

`_filename` already produces `<title>.txt`. Leave it. `.txt` is honest
for both pymupdf-extracted and bs4-extracted text. **Important:** PDF
filenames stay byte-identical, so manifest keys don't drift.

## Dependency strategy

Reuse `beautifulsoup4`, which already lives in the `[web]` extra.

- **Chosen:** soft dependency. `_html_to_text` keeps its stdlib regex
  fallback for the `ImportError` case. HTML extraction works without
  `[web]`, degraded quality. README install note updated: *"For HTML
  snapshot extraction, also install `oikb[web]` for better text quality."*
- Not chosen: adding `beautifulsoup4` to the `[zotero]` extra — bloats
  every PDF-only install.
- Not chosen: making bs4 strictly required — breaks every existing
  Zotero user on upgrade.

## Backward compatibility / manifest stability

- Existing PDF entries flow through the same `_extract_pdf_text` path,
  with the same `_filename` output → **identical manifest keys and
  checksums**. No re-ingest.
- `ZOTERO_CHECKSUM=version` users: HTML entries hash on item/attachment
  version, same semantics as PDFs.
- `ZOTERO_CHECKSUM=content` users: HTML entries hash on extracted-text
  bytes, same semantics as PDFs.
- `ZOTERO_SKIP_HTML=true` restores exact prior behavior for anyone who
  wants to opt out of the new entries.

## Testing

The repo has no existing test suite as of `main @ 26bbdc9`. Ship this
PR with a single-file, framework-free smoke check:

`tests/test_zotero_html.py` — plain `assert`s under
`if __name__ == "__main__": ...`, runnable with `python
tests/test_zotero_html.py`. Covers:

1. `_is_supported_attachment` accepts `text/html` with `imported_url` /
   `imported_file`; rejects `linked_url` / `linked_file`; still accepts
   PDF cases.
2. `_unwrap_html_bytes` returns the largest `.html` from a zip fixture;
   passes raw HTML through unchanged.
3. `html_to_text` strips `<script>`, `<style>`, `<nav>`, `<footer>`,
   `<header>`; returns readable text on both the bs4 and
   regex-fallback paths (monkeypatch the bs4 import for the fallback).
4. Manifest-build smoke with a mocked `pyzotero.Zotero` serving a mixed
   PDF + HTML collection: both land in the manifest, PDF checksum
   matches a pre-HTML-change baseline (regression guard against
   accidental manifest drift).

No `pytest` dependency. No fixtures framework. One file, one
`__main__`, one `python tests/test_zotero_html.py` command in CI if the
repo later adds one.

## Rollout

- Purely additive: no migration, no manifest-key change, no re-ingest.
- Daemon users pick up HTML entries on the next sync tick after upgrade.
  PDF entries are untouched.
- Downstream pinners (fork SHAs in Dockerfiles, etc.) bump their pin
  and restart. Persistent manifest DB survives restart.

## Files touched

- `src/oikb/connectors/zotero.py` — filter rename, dispatch, unwrap
  helper, WebDAV loop, `content_type` on `_ZoteroFile`, env toggle.
- `src/oikb/connectors/web.py` — swap inline `_html_to_text` for the
  shared import.
- `src/oikb/_text.py` — new, ~15 lines, holds `html_to_text`.
- `tests/test_zotero_html.py` — new, self-contained smoke check.
- `README.md` — one-line note about `oikb[web]` for Zotero HTML.

## Estimated diff size

~120 lines added (bulk in `_text.py` + tests), ~30 lines modified in
`zotero.py`, one-line change in `web.py`.

## Non-goals

- Docling-based extraction of HTML (tracked separately in the docling
  work).
- OCR of image-only snapshots.
- Re-scraping the live URL when the snapshot bytes are missing.
- Supporting `linked_url` / `linked_file` attachments (no reachable
  bytes).
