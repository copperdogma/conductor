# Scout 127 — Gemini Transcribe 1 and Live 1

On 2026-12-10 Cam selected item 1 only, a US$0.50 public short-recording
screen. No other project or live inference selected.

| Owner and job | Candidate and incumbent | Decision |
|---|---|---|
| Storybook saved speech | Native gemini-transcribe-1 verbatim, word timing and speaker labels vs direct scribe_v2 | Keep Scribe. Failed per-clip ordinary WER gate. Closed. |
| Storybook live capture | gemini-transcribe-live-1 vs Nova-3 | Deferred. No matched live benchmark. Requires 48 to 16 kHz conversion and 10-minute rollover. No live speaker labels. |
| Echo Forge and CineForge | Live narration or media transcription | Deferred pending a maintained audio benchmark and consumer. |

Dossier consumes text, Doc Web and Boardgame Ingester use document/image
input, RoboRally and Ultima IV Web have no ASR job, AI Finance has none,
and VLC Thumbs targets timeline previews. No evaluation recommended there.
[Batch](https://aistudio.google.com/docs/transcribe) speaker attribution stops
at 15 minutes. [Live](https://aistudio.google.com/docs/live-api/live-transcribe)
is a distinct untested endpoint. [Pricing](https://aistudio.google.com/docs/pricing)
estimates $0.19 and $0.38 per hour respectively.

## Selected follow-through

[Storybook evidence](https://github.com/copperdogma/storybook/blob/e3df22eed6b8facaff1cae6e3aa1a0bac214619e/docs/reports/story201-gemini-20261210.md)
and [ledger](https://github.com/copperdogma/storybook/blob/e3df22eed6b8facaff1cae6e3aa1a0bac214619e/docs/reports/artifacts/story201-gemini-20261210/ledger.jsonl).
Owner Storybook retained /Users/cam/.codex/worktrees/gemini-transcribe-1/storybook on
codex/gemini-transcribe-1 at 8dae30e4e4ab9e9465aaeca8de8f92cc6197f813
for ignored public receipts and offline replay. Owner evidence commit `e3df22eed6b8facaff1cae6e3aa1a0bac214619e`.
Existing owner credentials, no injection or cleanup required.

Six successful calls including introductions and silence. Fresh short-es
362 words, Gemini vs Scribe cpWER 55 vs 34 errors, ordinary WER 50 vs 35
(+4.14pp exceeds +2pp), 4.289 vs 3.672 s, $0.0110 vs $0.0133 estimated.
Stop before short-is. No pooled score or general speed claim. Total estimated
$0.0319825 including controls, $0.140 reserved, no judge/retry. No runtime
change, private dispatch, deployment or additional spend. Owner replay, hashes,
methodology and dispatch inventory checks passed.
