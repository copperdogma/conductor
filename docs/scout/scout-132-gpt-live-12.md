# Scout 132 — GPT-Live-1.2

2026-12-20 · [Model](https://developers.openai.com/api/docs/models/gpt-live-1.2)
· [Client delegation](https://developers.openai.com/api/docs/guides/live-delegation)
· [Pricing](https://developers.openai.com/api/docs/pricing#live-session-duration)
· [Data controls](https://developers.openai.com/api/docs/guides/your-data)

**Decision** — Reject GPT-Live-1.2 as a close miss. Keep Storybook’s
current voice providers. Live responded sooner in the component screen,
but [six matched interruption pairs](https://github.com/copperdogma/storybook/blob/51f8207d97ac8c7dae953bff24a01da1f916d996/docs/evals/attempts/219-live12-interrupt.md) all favored Storybook on
total speech overlap. Cam chose to wait for better native turn-taking.
No additional infrastructure or scheduled rerun is planned. The recovery
fix and initial evidence are in
[Storybook 87ca7a55](https://github.com/copperdogma/storybook/commit/87ca7a55356064c9ce0b359dce1bf25bde85845e).

## Original proposal

OpenAI lists `gpt-live-1.2` on Live sessions with audio, text and camera input,
audio and text output. Active audio $0.05/min, with video $0.07, standby $0.02.
Backend models and tools billed separately. Speech eagerness adjusts turn timing.
No Live reasoning level established. Standard abuse monitoring up to 30 days,
conditional ZDR eligibility. Owner access initially unverified. No matching prior attempt.

Cam selected item 1 only, Storybook conversational voice, US$3 total. Eight paired
synthetic sessions, low eagerness, medium on four cases only after excessive lag.
No private payloads, browser qualification, activation or default replacement.
Test whether full duplex plus client delegation can improve conversational timing
by 25% or enable useful exchanges during retrieval while preserving source fidelity.

Defer Echo Forge until an approved hands-free trust test exists, CineForge until
a live direction task exists (ordered JPEGs require a different interface), and
Storybook batch diarization until a timestamped archival contract exists.
No evaluation for Dossier structured extraction, Doc Web OCR, Boardgame Ingester
static scans, RoboRally scenarios, Ultima IV Web fidelity, AI Finance sensitive
processing or VLC Thumbs timeline previews. None needs a live voice session.

## Owner follow-through

[Story 209](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/stories/story-209-live12-voice-screen.md) · [Attempt 216](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/evals/attempts/216-live12.md)
· [Evidence](https://github.com/copperdogma/storybook/tree/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/evals/attempts/live12)

Storybook owns `/Users/cam/.codex/worktrees/live12/storybook`, branch
`codex/live12-screen`, remote main base `b44fcb0ba67279e7e8b387275fba260e71b22a5c`.
The worktree retains protected audio for review. Used existing owner credentials
through run-with-env. No temporary secret, central key injection or cleanup needed.

| Boundary | Screen evidence | Decision |
|---|---|---|
| Deepgram Nova-3 → Luna none → ElevenLabs vs GPT-Live-1.2 low with client delegation | Eight matched synthetic scripts. Median speech arrival proxy 3.284s → 1.238s. $0.11014 → $0.12833. | Live leads. Retain incumbent pending separately authorized browser qualification. |
| Lookup, archive and source authority | Live continued conversation during an eight-second lookup. Client suppressed superseded work. No real archive exercised. | Keep Storybook in control. No deletion of Record mode. |

All Live sessions confirmed usage before abnormal socket closure. Medium
never triggered. One missing empty-search callback repaired with a fresh
matched pair. $0.029607 probes + $0.021262 discarded pair + $0.238476
panel, $0 judge. Total estimated $0.28934446 of $3, no unknown calls.
Browser qualification needs independent scripts, equal backend timing,
audio playback and interruption measurement, recovery, private-policy review
and voice preference. No change to other project dispositions.

## Original browser plan — 2026-12-20

Cam requested planning only. New item 1, Storybook Conversation mode only,
new US$3 hard cap. Previous ledger closed. No paid dispatch, private prompts,
microphone, camera, production database, activation or deployment. Recheck
remote base and owner gates before execution. Use a fresh isolated branch under
the approved worktree root if the retained Story 209 checkout cannot be reused
without disturbing its evidence. Preserve all prior traces.

### Decide whether to replace the conversational voice path

Compare the shipped Deepgram Nova-3 → Luna none → ElevenLabs multilingual v2
path with native gpt-live-1.2 via WebRTC, Marin, speech eagerness low,
store false, client delegation. Keep low fixed because it handled pauses
and beat all eight timing proxies. No effort sweep, other voice or model.
Keep Record mode, batch attribution, archive, retrieval, permissions and stale
result suppression in Storybook. No inference about private eligibility from
successful synthetic traffic. No production switch in this phase.

1. **Offline gate.** Extend the existing Playwright harnesses
   [player](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/scripts/test-voice-playback-browser.mjs)
   and [first reply](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/scripts/test-archived-voice-first-reply-browser.mjs).
   Both currently intercept traffic. Mount the actual chat, recorder, composer
   and player with isolated browser storage and disposable archive backend.
   Exercise [delivery and pending turns](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/packages/frontend/src/hooks/useVoiceComposer.ts).
   Feed only seeded synthetic audio via browser media tracks. Verify captured
   samples, segment digests, order and linkage across IndexedDB, upload and
   durable acknowledgement. Interrupt upload, reload, reconnect, switch
   account and replay duplicate receipts. Require no missing, duplicated,
   cross-owner or stale audio, replies or writes. Respect capture and archive
   ordering before publication. Test injected failure before allowing real calls.
   Verify a calibrated audio loopback marker against a common browser clock.
   If instrumentation cannot see decoded playout on both arms, do not substitute
   network arrival. Prove server-side cutoff, independent hangup, reconciliation
   and aggregate reservation with a simulated dropped connection first.
2. **Transport gate.** Server holds keys. Verify exact model, resolved settings,
   client delegation, interruption, no paid tools, final session usage and
   normal shutdown in one short paired smoke. Check WebRTC connection state and
   session.closed separately. Prior socket 1006 is not a WebRTC diagnosis.
   If usage cannot be confirmed, hold the reservation and freeze paid dispatch.
3. **Independent panel.** Freeze new scripts, recordings, expected facts,
   prompt hashes, turn boundaries, timing rules, scorer and randomized balanced
   arm order before inference. One fresh session per arm per script, serial.
   Eight pairs up to 60s each covering direct recall, uncertain names, a long
   unfinished clause, correction during speech, delayed recall with a follow-up,
   empty retrieval, changed lookup and natural storytelling with emoji risk.
   Two additional pairs up to 180s each cover sustained multi-turn conversation
   and recovery after a dropped connection. Use two distinct synthesized voices,
   no reused screen cases. Match lookup results and delays on both paths,
   including an eight-second wait and stale-result race. No real personal memory.
   Prevent unrelated paid jobs. Inspect the smoke and first pair before scaling.
4. **Decision gates.** Preselect one final completed turn per script. Measure
   from input speech end to decoded speech at the browser output graph, using
   the same detector for both arms. Time the first substantive answer separately.
   Require ≥25% lower median first-speech latency, faster in ≥8/10 pairs,
   no median substantive-answer regression and no unanswered turns. Report all
   paired differences and worst delay. Require interruption to silence within
   500ms on scripted barge-ins, no substantive interruption of unfinished
   speech and successful continued exchange during lookup. Zero lost originals,
   material transcript errors, stale disclosures, fabricated results or false
   completions. Require confirmed usage and no leaked sessions. Stop for a
   clear valid hard failure. Repair only demonstrated harness faults and rerun
   the affected pair once within reserve. Keep all failed evidence.
5. **Handoff.** Give Cam three blinded matched audio pairs covering warmth,
   an interruption and a retrieval. Report costs per session and minute,
   tail delays, quality failures, reliability, consent and retention gaps.
   Browser output excludes physical speaker, echo and phone behavior.
   A pass advances to Cam's listening decision, device and private-use review.
   A failure retains the current path. No rollout or private use implied.

### New provider budget

Planned panel maximum 14 minutes per arm, plus a one-minute smoke.
Reserve up to 20 billed minutes per arm for initial dispatch, including
initialization, reconnects and close time. Reserve before each call and stop
before any ceiling. Maximum 24 Luna/TTS turns including smoke, 32k input
tokens and 512 output tokens per Luna call, 500 characters per TTS call.
Use real validated lengths, never truncate an answer to meet a budget.
No other paid models, hosted tools, extraction or judge. If an owner rate
differs, recompute and admit only if covered by the cap.

| Component | Reservation USD |
|---|---:|
| Live audio, 20 min × $0.05 | 1.00 |
| Nova-3, 20 min at $0.009 reserved vs $0.0048 list | 0.18 |
| Luna, 24 × (32k at $0.125/M + 512 at $0.50/M), rounded up | 0.11 |
| ElevenLabs, 12k characters × $0.08/1k | 0.96 |
| Operational repair and rate headroom | 0.75 |
| Total | 3.00 |

Verify [OpenAI rates](https://developers.openai.com/api/docs/pricing),
[WebRTC initialization credit](https://developers.openai.com/api/docs/guides/voice-webrtc?api=live),
[usage](https://developers.openai.com/api/docs/guides/live-conversations#usage-and-graceful-close),
[privacy](https://developers.openai.com/api/docs/guides/your-data),
[Deepgram](https://deepgram.com/pricing) and [ElevenLabs](https://elevenlabs.io/pricing/api)
again at launch. Standard OpenAI abuse logs may retain content for 30 days.
Use existing owner privacy settings. No claim of ZDR on any service.

## Browser follow-through — 2026-12-20

Cam selected item 1 under the new $3 ceiling. [Story 210](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/stories/story-210-live12-browser.md)
and [Attempt 217](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/evals/attempts/217-live12-browser.md)
reuse Storybook's retained codex/live12-screen worktree and base above.
No additional checkout or injected credentials. Keep this worktree for the
regression test, original panel and ignored evidence. This was the initial offline stop.

The shared offline prerequisite failed twice during the 3.5-second grace
period. The completed upload synced without duplication. The next turn's
committed PCM survived owner export but its displayed final transcript,
playable WAV and review draft were unavailable after reload. Local marker
and simulated shutdown checks passed. No live transport, ten-pair comparison
or blind listening set, no model failure, $0 new spend. Retain providers.
Repair unfinished-turn recovery before seeking a fresh browser run.

## Recovery and WebRTC decision — 2026-12-20

Cam approved the Storybook recovery fix and resumption inside the same $3.
[Attempt 218](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/evals/attempts/218-live12-qualification.md)
restored exact owner audio and finalized text after interruption both before
and during turn grace. The incomplete draft survived another reload and sent
once on explicit review. Frontend tests 508/508. Web Locks and a matching
editor are required. Retain the isolated Storybook worktree
`/Users/cam/.codex/worktrees/live12/storybook` on `codex/live12-screen` for owner
review and ignored original evidence. No provider activation or deployment.

**Retain Nova-3, Luna none and ElevenLabs.** The first Chrome WebRTC smoke
exceeded the 500ms interruption gate. “Wait” began at 6.020s. Decoded speech
continued to 6.620s. Independent PCM replay measured 580–600ms across thresholds.
[Decoded timing evidence](https://github.com/copperdogma/storybook/blob/87ca7a55356064c9ce0b359dce1bf25bde85845e/docs/evals/attempts/live12-qualification/timing.json).
Two delegations for one café fact exposed a later adapter error. It suppressed
the only answer, so retrieval is unscored. The earlier overlap stands.
The server confirmed low, Marin, client, store false and 27 active seconds
before the sideband closed abnormally. No outstanding reservation. Estimate
$0.0225 of $3 for browser work, separate from $0.28934446 for the original
screen. The stop preceded the incumbent, ten-pair panel and listening comparisons.
No inference about incumbent interruption, private suitability or comparative
browser speed. Require improved playout control or provider behavior and offline
repeated-lookup handling before further paid qualification.

## Matched interruption follow-up — 2026-12-20

[Storybook Attempt 219](https://github.com/copperdogma/storybook/blob/51f8207d97ac8c7dae953bff24a01da1f916d996/docs/evals/attempts/219-live12-interrupt.md)
used three scripts twice in reversed order. Keep the incumbent. It had less
total simultaneous speech in all six pairs, median 420ms vs 1030ms. Both
miss the absolute 500ms gate. First stop passed 2/4 incumbent and 1/6 Live
active starts. Two incumbent pauses led to resumed speech. Live's only
pass also resumed. A causal local mute brought all ten active stops within
160ms and preserved the next replies, but cut off speech during acknowledgments,
other voices and tones. Reject hard muting. A custom workaround could outlive the model
limitation it addresses. Revisit only after a material provider or model
improvement in native interruption handling. The original
same-fact fixture issue passed offline regressions. No retrieval rerun, human
preference, private audio, adoption or rollout. New spend estimate $0.240136,
browser cumulative $0.262636 of $3. No unresolved usage.
