---
name: video-analysis-pipeline
description: "End-to-end viral video breakdown pipeline: download from platform URL, extract frames and real speech transcript, write a structured learning/report focused on transferable tactics rather than judging the source video, publish to a Feishu cloud doc, verify delivery, then clean local cache. Orchestrates video-parser, lingyi-wx-video-decomposer-exp, and lark-cli. Trigger when the user asks to break down/analyze a viral video and deliver it as a Feishu document."
---

# Video Analysis to Feishu Document Pipeline

## Trigger Conditions

User says any of:
- "拆一下这个爆款视频，整理成飞书云文档发我：{链接}"
- "分析这个视频，写报告发飞书"
- "帮我拆解视频链接，输出飞书文档"
- Similar requests combining video analysis + Feishu delivery

## Required Skills

This pipeline orchestrates two installed skills plus lark-cli:

1. **video-parser** -- `~/.hermes/skills/video-parser/scripts/url_to_local_video.py`
2. **lingyi-wx-video-decomposer-exp** -- `~/.hermes/skills/lingyi-wx-video-decomposer-exp/scripts/`
3. **lark-cli** -- Feishu document creation and media insertion

## Execution Steps (strict order)

### Step 1: Download Video

```bash
python3 ~/.hermes/skills/video-parser/scripts/url_to_local_video.py "<VIDEO_URL>" \
  --out-dir ~/.hermes/tmp/video-downloads --prefer-ytdlp
```

Parse JSON between `=== URL_TO_LOCAL_VIDEO_START ===` and `=== URL_TO_LOCAL_VIDEO_END ===`.

**Gate**: Only proceed if `ok=true` AND `video_path` file exists (verify with `ls -lh`).

**Bilibili 412 fallback**: If yt-dlp returns HTTP 412, the script auto-falls back to `bilibili_api_playurl` (360P progressive mp4). The JSON will show `source_method: bilibili_api_playurl`. This is normal -- proceed.

### Step 2: Analyze Video

```bash
python3 ~/.hermes/skills/lingyi-wx-video-decomposer-exp/scripts/analyze_local_video.py \
  "<video_path>" --out ~/.hermes/tmp/wx-video-decomposer-<slug> --max-frames 20 --lang zh
```

**Critical flags**:
- Do NOT add `--no-transcribe` -- always enable Whisper transcription
- `--lang zh` for Chinese videos
- Script auto-detects whisper-cpp at `/opt/homebrew/bin/whisper-cpp`

Parse manifest between `=== WX_VIDEO_LOCAL_MANIFEST_START ===` and `=== WX_VIDEO_LOCAL_MANIFEST_END ===`.

### Step 3: Visual Analysis

1. Read cover image (`manifest.cover`)
2. Batch-read key frames from `frame_index` (do NOT read one-by-one -- batch for speed)
3. Read transcript text and internally correct ASR misrecognitions using visual cues:
   - "Agent" may be transcribed as "AZN" or "A任"
   - "Walk" may appear as "WOW口"
   - "浏览器" may appear as "榴栏器"
   - Cross-reference with on-screen subtitles and frame content
4. Do NOT mention Whisper, ASR, transcription errors, or recognition accuracy in the final report. Those are local analysis details, not source-video insights.

### Step 4: Write Report

**Template**: `~/.hermes/skills/lingyi-wx-video-decomposer-exp/references/report-template.md`

**Report must contain exactly 6 sections** (fixed order):
1. 基本信息 (table: video ID, title, author, industry, platform, purpose, duration, resolution, codec)
2. 结构拆解 (script type + judgment basis + segment table)
3. 内容归因分析 (qualitative attribution table + summary + strategies)
4. 六维评分 (6 dimensions each /10)
5. 可迁移结构 (transferable formula + migration scenarios + module mapping + 3 rewriteable topic directions)
6. 标签 (industry + script type + platform + keywords)

**Goal of the report**:
- The report is NOT a critique or scoring memo for the source video.
- The report is a learning artifact: extract what works and turn it into reusable structures for the user's own videos.
- Do NOT output: "总体评分", "可复制性星级", "亮点/问题", or "首要改进".
- The 5th section must be:

```markdown
## 可迁移结构

- **可迁移总公式**：...
- **适合迁移到我们的场景**：...
- **不建议照搬的部分**：...

| 模块 | 原视频做法 | 可迁移写法 | 我们拍摄时要准备 |
|------|------------|------------|------------------|
| 开头 Hook | ... | ... | ... |
| 中段证明 | ... | ... | ... |
| 场景扩展 | ... | ... | ... |
| 信任建立 | ... | ... | ... |
| 结尾转化 | ... | ... | ... |

- **可直接改写的选题 1**：...
- **可直接改写的选题 2**：...
- **可直接改写的选题 3**：...
```

**Writing rules**:
- Write section-by-section (NOT all at once -- large writes fail in thinking mode)
- Prioritize visual-only sections first, inject transcript-derived content last
- If `transcript_available=false`, infer transcript-dependent parts from frames, subtitles, and context internally; do not disclose local transcript availability in the final report.
- If `transcript_available=true`, use the transcript as evidence but silently correct obvious ASR errors with on-screen text and context; do not expose those corrections as "transcription problems" in the report.

### Step 5: Local Structure Verification (blocking)

```bash
python3 ~/.hermes/skills/lingyi-wx-video-decomposer-exp/scripts/verify_report_structure.py "<report.md>"
```

**Gate**: Must return `ok=true` (exit code 0). If `ok=false` (exit code 12), fix missing sections or forbidden wording and re-run. Max 3 rounds. Forbidden wording includes old "总体评估/总体评分/可复制性星级/亮点问题/首要改进" output and any Whisper/ASR/transcription-error process notes.

### Step 6: Remote Integrity Check (non-blocking)

```bash
python3 ~/.hermes/skills/lingyi-wx-video-decomposer-exp/scripts/check_report_integrity.py "<report.md>" --timeout 20
```

Failure does NOT block delivery. Note the result but proceed.

### Step 7: Create Feishu Document (two-step)

**Step 7a — Create empty document:**

```bash
cd <report_dir> && lark-cli docs +create \
  --title "爆款视频拆解 - <topic> - <date>" \
  --as user --json
```

Extract `document_id` and `url` from the JSON response.

**Step 7b — Insert report content:**

```bash
cd <report_dir> && lark-cli docs +update --doc <document_id> \
  --command append --content @report.md --doc-format markdown \
  --as user --json
```

⚠️ `+create` does NOT accept `--content @file` in lark-cli 1.0.6x — it will error on the file path. Always use the two-step approach: create empty, then `+update --command append`.

**lark-cli quirks** -- see `references/lark-cli-doc-creation-quirks.md`:
- `--content @file.md` reads from a file (the `@` prefix is required)
- `--doc-format markdown` is required for Markdown content (defaults to XML otherwise)
- `partial_success` with `degrade_code=2119` is expected — local image paths in Markdown are NOT auto-imported; images must be inserted separately.

### Step 8: Insert Images

```bash
cd <report_dir> && lark-cli docs +media-insert --doc <document_id> \
  --file ./cover.jpg --as user --json
```

**Critical quirks**:
- Flag is `--doc` (NOT `--doc-id`)
- `--file` MUST be a relative path from current directory (NOT absolute)
- Must `cd` to the directory containing the image first

Insert cover.jpg at minimum. Insert contact_sheet.jpg if it exists.

### Step 9: Verify Document

```bash
lark-cli docs +fetch --doc <document_id> --scope full --as user --json
```

Verify content contains all 6 section headings and image tokens are present.

### Step 10: Clean Local Cache

Only after the Feishu document is created and verified, clean the local video and analysis output for this run:

```bash
python3 ~/.hermes/skills/video-parser/scripts/cleanup_video_breakdown_run.py \
  --video-path "<video_path>" \
  --report-dir "<report_dir>"
```

The cleanup script only deletes:
- files under `~/.hermes/tmp/video-downloads/`
- directories named `~/.hermes/tmp/wx-video-decomposer-*`

Parse JSON between `=== VIDEO_BREAKDOWN_CLEANUP_START ===` and `=== VIDEO_BREAKDOWN_CLEANUP_END ===`. If cleanup skips a path, report it briefly but still deliver the document URL.

### Step 11: Deliver

Send the Feishu document URL to the user and include a short note that local cache cleanup completed or what was skipped.

## Pitfalls

1. **Bilibili HTTP 412**: Not an error -- the script has built-in fallback. Check `source_method` in JSON.
2. **ASR misrecognitions are internal only**: AI terms (Agent, Walk, Codex, etc.) may be misheard. Cross-reference with visual frames and on-screen subtitles, but do not mention Whisper/ASR errors in the final report.
3. **lark-cli `+media-insert` flag**: `--doc` not `--doc-id`. This trips up every first-time user.
4. **lark-cli `+media-insert` path**: Must be relative, not absolute. `cd` first.
5. **Report write size**: Never Write the full report in one call. Split into 3-4 Edit operations.
6. **Structure verification is blocking**: Do NOT announce completion before `verify_report_structure.py` returns `ok=true`.
7. **Memory char limit**: If memory add fails, check if existing entries already cover the workflow -- do not duplicate.
8. **Cache cleanup timing**: Do NOT clean local files before Feishu document verification, because media insertion uses local `cover.jpg` and `contact_sheet.jpg`.

## Reference Files

- `references/lark-cli-doc-creation-quirks.md` -- Detailed lark-cli quirks for document creation and media insertion
