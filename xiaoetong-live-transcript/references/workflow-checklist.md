# 小鹅通直播回放文字稿工作流清单

Use this checklist when executing the skill.

## 1. 输入判断

先判断用户给了什么：

| 输入 | 推荐路径 |
| --- | --- |
| 已有文字稿或字幕 | 直接清洗、校对、整理结果 |
| 本地视频或音频 | 提取或读取音频后转写，再清洗 |
| 小鹅通回放链接 | 用已登录浏览器检查页面，优先找字幕、音频、HLS 播放列表 |
| 只有课程名或标题 | 先查当前浏览器标签和已有 job，必要时再做一次聚焦搜索 |
| 多个回放 | 建立批次目录，逐个编号处理 |
| 只有课程名没有素材 | 说明还缺少可处理来源，让用户提供链接、视频、音频或字幕 |

## 2. 权限和边界

- 可以处理：用户自己拥有、购买、录制、管理或被授权整理的内容。
- 不处理：绕过付费、破解加密、抓取无权限内容、批量搬运课程。
- 不接收：账号密码、cookie、token、私密请求头。
- 可以建议：用户在小鹅通后台或已授权页面里下载回放、导出字幕、复制官方文字总结，或者在浏览器里自行完成登录。

## 3. 文件结构建议

默认项目位置建议：

```text
Projects/XiaoetongLiveTranscriptWorkflow/
|-- AGENTS.md
|-- scripts/
|-- reading/
|   |-- 00-index.md
|   |-- YYYY-MM-DD-readable-title.md
|-- jobs/
|   |-- 00-index.md
|   |-- YYYY-MM-DD-live-title/
|       |-- 00-open-this-first.md
|       |-- job.json
|       |-- source/
|       |-- transcript/
|       |   |-- raw.md
|       |   |-- clean.md
|       |-- summary/
|       |   |-- chapters.md
|       |   |-- key-points.md
|       |   |-- action-items.md
|       |   |-- quotes.md
|       |   |-- lessons-for-agent-workflow.md
|       |-- qa/
|       |   |-- checklog.md
|       |   |-- cleanup-log.md
|       |-- temp/
```

If the user says the transcript belongs to an active project, place the job folder inside that project instead and follow its existing rules.

## 4. 获取素材策略

Default to finishing efficiently while still controlling bandwidth. Use the best available route in this order:

1. Existing subtitles or platform-generated transcript.
2. User-provided or platform-exported audio file.
3. Audio-only HLS stream when available.
4. HLS-to-audio extraction that saves only an audio file.
5. Parallel full HLS download only when a small test or clear evidence shows it is much faster than slow audio extraction, followed by cleanup after verification.
6. Authorized replay page access.
7. Ask for a usable source if none of the above works.

When using the in-app browser:

- Use the user's logged-in tab when available.
- Look for page assets such as `get_subtitle_url`, `playlist_eof.m3u8`, `.m3u8`, `.mp4`, `.m4a`, `.aac`, `.vtt`, or `.srt`.
- If direct API access returns login redirects because browser session headers are not exportable, do not chase cookies; continue with media or ask for an official subtitle export.
- Do not store signed HLS URLs. Pass them through stdin to helper scripts when possible.
- Inspect playlists for `#EXT-X-KEY`. If encryption is present, stop instead of bypassing.

## 5. 转写质量策略

For long media:

- Split by natural breaks or equal time blocks.
- Keep every segment's time range visible.
- Merge only after preserving raw segment text.
- For interrupted work, keep the partial transcript, transcribe the missing tail, then merge and de-duplicate by timestamp.
- Track uncertain terms in `qa/checklog.md`.
- Use an initial prompt and hotwords for recurring words and names when the transcription tool supports them.
- Consider a second pass on low-confidence or quote-worthy segments rather than retranscribing the whole file.

## 6. 清洗规则

Keep meaning stable:

- Remove repeated filler words only when they add no meaning.
- Convert spoken fragments into readable paragraphs without changing claims.
- Preserve technical terms, names, prices, dates, and URLs exactly when known.
- Mark uncertain text instead of guessing.
- If the speaker says something factually questionable, preserve it as speech rather than silently correcting it.
- Label outputs clearly as machine transcript, machine-cleaned transcript, or manually verified transcript.

## 7. 交付标准

A complete transcript package should include:

- `00-open-this-first.md`
- `transcript/raw.md`
- `transcript/clean.md`
- `summary/chapters.md`
- `summary/key-points.md`
- `summary/action-items.md`
- `summary/quotes.md`
- `qa/checklog.md`

For strategic, learning-heavy, or workflow content, also consider:

- `summary/chapters-curated.md`
- `summary/key-points-curated.md`
- `summary/action-items-curated.md`
- `summary/quotes-curated.md`
- `summary/lessons-for-agent-workflow.md`

For a small one-off request, it is acceptable to deliver only `clean.md` plus a short uncertainty note.

## 8. 清理标准

Keep:

- `job.json`
- `transcript/`
- `summary/`
- `qa/`
- reusable `scripts/`
- project rule files

Delete only after explicit user authorization:

- `source/replay*.ts`
- `source/*.mp4`
- `source/*.mkv`
- `source/*.wav`
- `source/*.m4a`
- temporary audio/video files
- partial downloads
- `temp/segments/`

Before deletion:

- Resolve absolute paths.
- Confirm each target is inside the intended job folder.
- Report what was deleted and estimated freed space.
- Write or update `qa/cleanup-log.md`.

## 9. 最小验证

Before finishing:

- Confirm all produced files exist.
- Check that the cleaned transcript has title, source, date, and uncertainty notes.
- Spot-check at least three positions when media is available: beginning, middle, end.
- Confirm no private credentials or platform secrets were saved.
- Tell the user what was verified and what still depends on the source quality.
