# lark-cli Document Creation and Media Insertion Quirks

## `docs +create` + `docs +update` — Create Document and Insert Content

**⚠️ Two-step process required.** `+create` does NOT accept `--content @file` in lark-cli 1.0.6x — it errors on the file path. Always split into two steps:

### Step 1: Create empty document

```bash
cd <directory-containing-report> && lark-cli docs +create \
  --title "文档标题" \
  --as user --json
```

Response JSON contains `document.document_id` and `document.url`.

### Step 2: Append report content

```bash
cd <directory-containing-report> && lark-cli docs +update --doc <document_id> \
  --command append --content @report.md --doc-format markdown \
  --as user --json
```

### Key points:
- `--content @report.md` — the `@` prefix tells lark-cli to read from a file. Without `@`, treats value as inline content.
- `--doc-format markdown` — required when content is Markdown. Without it, defaults to XML.
- `--command append` — adds content to the end of the document.
- `partial_success` with `degrade_code=2119` is expected — local image paths in Markdown are NOT imported. Images must be inserted separately via `+media-insert`.

## `docs +media-insert` — Insert Image into Document

```bash
cd <directory-containing-image> && lark-cli docs +media-insert \
  --doc <document_id> \
  --file ./cover.jpg \
  --as user --json
```

### Critical quirks:
1. **Flag is `--doc`, NOT `--doc-id`** — using `--doc-id` produces: `unknown flag "--doc-id" for "lark-cli docs +media-insert" (hint: did you mean --doc?)`
2. **`--file` MUST be a relative path** — using an absolute path produces: `unsafe file path: --file must be a relative path within the current directory`. Solution: `cd` to the image directory first, then use `./filename.jpg`.
3. **The image is appended to the end of the document** — there is no flag to insert at a specific position. If you need the image at a specific location, use `docs +update --command append` with inline content after positioning.

### Successful response:
```json
{
  "ok": true,
  "data": {
    "block_id": "doxcn...",
    "document_id": "Caysd...",
    "file_token": "XUlP...",
    "type": "image"
  }
}
```

## `docs +fetch` — Verify Document Content

```bash
lark-cli docs +fetch --doc <document_id> --scope full --as user --json
```

- `--scope full` returns the complete document content as HTML.
- Verify section headings and image tokens are present in the output.
- The `content` field in the response contains the full document as HTML — check for `<h2>` tags for section headings and `<img>` tags for images.

## Workflow Order

1. `cd` to report directory
2. `docs +create --title "..." --as user --json` → create empty doc, get `document_id`
3. `docs +update --doc <id> --command append --content @report.md --doc-format markdown --as user --json` → insert content
4. `docs +media-insert --doc <id> --file ./cover.jpg` → insert cover
5. `docs +fetch --doc <id> --scope full` → verify
6. After verification, run `python3 ~/.hermes/skills/video-parser/scripts/cleanup_video_breakdown_run.py --video-path "<video_path>" --report-dir "<report_dir>"` to clean this run's local video and analyzer output
7. Send URL and cleanup result to user
