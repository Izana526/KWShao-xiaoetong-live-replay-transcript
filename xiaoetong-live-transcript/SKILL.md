---
name: xiaoetong-live-transcript
description: "把已授权的小鹅通直播回放整理成可用文字稿、摘要和阅读版合集的通用工作流。适用于处理回放链接、课程名、已下载的视频或音频、字幕文件、原始转写，并产出清洁稿、章节摘要、要点、待办、金句和不确定片段清单。"
---

# Xiaoetong Live Transcript

Help the user turn an authorized Xiaoetong live replay into a reliable transcript package with minimal user effort, good wall-clock speed, and controlled temporary disk use.

## Core Rules

- Start by identifying the input type: replay URL, downloaded video, downloaded audio, exported subtitle, raw transcript, or mixed materials.
- Only process content the user owns or is authorized to access. Do not bypass paywalls, DRM, login controls, or platform restrictions.
- Prefer official exports, downloaded media supplied by the user, or existing subtitles/transcripts.
- If a replay URL requires login, ask the user to log in themselves in the browser or provide an exported file. Never ask for passwords, cookies, tokens, or private headers.
- Keep raw transcript, cleaned transcript, summaries, and uncertainty notes separate. Do not silently rewrite uncertain speech as fact.
- For a fresh workspace, a good default project path is `Projects/XiaoetongLiveTranscriptWorkflow`, unless the user already has another project structure.
- Prefer official subtitle text first. After that, optimize for finishing time while still controlling bandwidth; do not use full video casually.
- Full replay video is allowed only as a measured speed fallback when a small test or clear evidence shows it will finish much faster than audio-only extraction.
- Do not store signed temporary media URLs in files, logs, or command history.
- Keep tool output short. Avoid dumping huge JSON, raw logs, signed URLs, or browser inventories into the conversation.

## Workflow

1. Identify the source.
   - If the user gives a replay URL, open it in the browser and use the user's logged-in session when available.
   - If the user gives only a course name, first search existing browser tabs and local project jobs.
   - If login is required, ask the user to log in in the browser. Do not request credentials.

2. Create or reuse the project workspace.
   - Use the user's existing project if one already exists.
   - Otherwise, a good default is `Projects/XiaoetongLiveTranscriptWorkflow`.
   - Create one job folder under `jobs/YYYY-MM-DD-short-title/`.
   - Store public metadata in `job.json`, transcript outputs in `transcript/`, summaries in `summary/`, and verification notes in `qa/`.
   - For finished jobs, create a user-facing `00-open-this-first.md` in the job folder and keep `jobs/00-index.md` updated.
   - Also maintain `reading/`: one combined user-facing Markdown per finished replay, plus `reading/00-index.md`.

3. Acquire the lightest usable source.
   - Try subtitle or platform transcript first.
   - Then try audio export, audio-only HLS, or HLS-to-audio extraction.
   - If project-local ffmpeg is available, prefer `download_hls_ffmpeg_to_wav.py` for HLS-to-WAV extraction before slower routes.
   - If audio-only extraction is much slower than parallel HLS video download, use the faster route only after estimating the size/time tradeoff, then delete the video after verification if the user wants cleanup.
   - If using HLS, inspect for encryption markers and stop if protected; do not bypass protection.

4. Transcribe or normalize the raw text.
   - Preserve timestamps when available.
   - Keep a raw version before cleaning.
   - Mark unclear words as `[unclear]`, likely terms as `[likely: ...]`, and missing context as `[needs confirmation]`.
   - If interrupted, do not restart blindly. Read progress, transcribe only the missing tail, then merge with the existing partial transcript.

5. Produce the cleaned transcript.
   - Remove filler words only when they do not change meaning.
   - Repair punctuation, paragraph breaks, and obvious speech disfluency.
   - Keep speaker labels if speakers can be identified with reasonable confidence.
   - Do not invent names, numbers, URLs, prices, or claims.

6. Create useful derivatives by default.
   - Chapter outline with timestamps.
   - Executive summary.
   - Key points and definitions.
   - Action items.
   - Quote candidates for reuse.
   - Questions or follow-up research list.
   - For strategic or workflow-heavy content, create a separate lessons file such as `summary/lessons-for-agent-workflow.md`.

7. Validate before delivery.
   - Spot-check beginning, middle, and end against the source when media is available.
   - Check that timestamps are monotonic and chapter titles match the transcript.
   - List uncertain segments and any parts that were not verified.
   - Confirm no signed URLs, cookies, tokens, passwords, or private headers were saved.

8. Clean up large temporary media.
   - Keep text outputs, summaries, QA logs, reusable scripts, and small metadata.
   - Delete full video files, partial video files, WAV/audio intermediates, and segment caches only when the user has explicitly authorized cleanup.
   - Before deletion, verify resolved paths are inside the intended job folder.
   - After cleanup, write or update `qa/cleanup-log.md` with deleted paths, kept paths, estimated freed space, and any media-dependent QA that can no longer be repeated locally.

9. Report the result.
   - Tell the user exactly which files were produced, what was deleted, what was kept, and how to open the clean transcript.
   - Point the user to the job's `00-open-this-first.md` as the default reading entry.
   - If a combined reading edition exists, point the user to `reading/00-index.md` as the simplest everyday entry.

Read `references/workflow-checklist.md` for the detailed execution checklist. Use `assets/transcript-template.md` as the default deliverable template.
