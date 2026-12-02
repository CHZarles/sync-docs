---
name: sync-docs
description: Mirror authenticated web documents into a local Markdown directory tree with assets and verification. Use when the user asks to clone, sync, export, or copy notes/docs from Feishu/Lark or another browser-rendered document into local files.
---

# Sync Docs

Use a _mirror_ workflow: capture the rendered source, rebuild a local directory tree, then prove the clone matches the requested scope.

## Workflow

1. **Define the mirror**
   - Identify the source URL, target root, expected hierarchy, and whether this is a first clone or an update.
   - If the target exists, replace it only when it has a local clone marker such as `.feishu_clone_manifest.json`; otherwise choose a new folder or ask.
   - Complete when the source, target, overwrite rule, and hierarchy rule are explicit.

2. **Open an authenticated browser**
   - Prefer an existing visible WSL/Linux browser with remote debugging, or start Chromium with `--remote-debugging-port=<port>` and a dedicated profile.
   - If the page shows login or QR auth, pause and let the user scan/login in that browser window.
   - Complete when page text proves the requested document, not a login shell, is loaded.

3. **Capture rendered content**
   - Use browser automation/CDP against the authenticated tab. Do not rely on unauthenticated `curl` for private docs.
   - For virtualized documents, scroll from the true top to bottom and collect only blocks visible in or near the viewport. Preserve first-seen order, not DOM residue order or numeric block IDs.
   - Capture each block's type, text, links, record/source id, and image references.
   - Complete when the scroll reaches the bottom and the first and last captured blocks match the visible document boundaries.

4. **Export assets**
   - Save images into `assets/` when the browser exposes fetchable data or data URLs.
   - For blocked blobs or oversized images, leave a clear placeholder at the original location and record the image id, size/error, and source in `images.json`.
   - Complete when every image reference is either linked to a local asset or has an explicit unavailable marker.

5. **Build the local tree**
   - Make a root `README.md` with source link, section index, and export stats.
   - Use the source hierarchy unless the user specified another rule. For large Feishu docs, default to H1 folders, H2 Markdown files, and deeper headings inside those files.
   - Preserve links as Markdown links and keep code, bullets, ordered lists, and quotes readable.
   - Complete when every captured block is written to exactly one Markdown file.

6. **Verify the mirror**
   - Count Markdown files, saved assets, captured blocks, headings, and unavailable images.
   - Check local Markdown asset links resolve.
   - Spot-check the first section, a middle technical section, and the final section for ordering artifacts from virtualization.
   - Complete only when counts and spot checks support the clone, and any fidelity gaps are named.

7. **Clean up**
   - Remove scratch scrape files unless the user asked to keep them.
   - Close only browser processes started for this sync.
   - Complete when `git status --short` shows only the intended local mirror changes.

## Output

Report the root path, organization rule, counts, verification checks, and any unavailable assets. Keep the fidelity caveat specific: name how many images or sections were incomplete rather than saying "some content may be missing."
