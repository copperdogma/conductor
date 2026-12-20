# Scout 133 — Gemini Live 1

2026-12-20 · [Google model](https://ai.google.dev/gemini-api/docs/models/gemini-live-1)
· [Pricing](https://ai.google.dev/gemini-api/docs/pricing#gemini-live-1)
· [Storybook Attempt 220](/Users/cam/.codex/worktrees/live12/storybook/docs/evals/attempts/220-gemini-live1.md)

**Selected for adoption in Storybook Conversation mode.** Cam assigned the
implementation to a separate Storybook story. See the [owner handoff](/Users/cam/.codex/worktrees/live12/storybook/docs/stories/story-211-gemini-live1.md#adoption-handoff)
and [inbox entry](/Users/cam/.codex/worktrees/live12/storybook/docs/inbox.md#untriaged) in Storybook commit `b22cf548baf9844300751459e3b1534d39fa9f5c`.
The existing providers remain active pending integration and qualification.

## Initial screen

**Advance to confirmation. Keep Nova-3, Luna and ElevenLabs in production.**
No prior exact native Gemini Live 1 evaluation was found. The earlier Gemini
Transcribe 1 route concerns speech recognition. Gemini Live Duplex 1 is separate.
Cam requested immediate evaluation in the context of Storybook's prior voice
test. This comparison covers only that selected owner.

The owner catalog returned models/gemini-live-1, version gemini-live-1.
Developer API BidiGenerateContent accepted the model with Kore and default
minimal thinking. The Chrome client cleared queued audio on native interruption.
No custom detector, private inputs, paid tools, resumption or runtime switch.
In six new synthetic pairs Gemini spoke first in 1.16s median vs 3.69s.
It yielded in 310–360ms across all six and never resumed over the speaker.
Storybook yielded within 500ms on 1/4 active starts. Two more fell in pauses.
Overlap medians were 330ms vs 420ms. These are controlled browser observations.

One Gemini follow-up ended mid-question despite a normal completion signal.
Raising the ceiling from 512 to 2048 completed one diagnostic. Keep the miss.
Next qualify the higher ceiling with fresh full replies, listener acknowledgments,
unfinished thoughts and delayed or changed lookups. Private eligibility,
device acoustics, longer costs and listener preference remain open. No effort
sweep. Estimated $0.198313 including the diagnostic, conservative accounting
$0.236182 of $1.50. All sessions closed. No credential transfer or settings
change. The existing isolated live12 worktrees hold both codex/gemini-live1
branches and Storybook's ignored synthetic audio. No rollout.

## Qualification follow-up · 2026-12-20

[Storybook Attempt 221](/Users/cam/.codex/worktrees/live12/storybook/docs/evals/attempts/221-gemini-qualify.md)
completed six additional matched pairs at 2048. The initial recommendation was to retain the current
stack. Both corrected questions finished. Gemini yielded in 300/320 ms
vs 750/480 ms. It answered during the cabin lookup and changed the topic
to the fair correctly. The host suppressed the superseded result. Gemini
spoke over the storyteller after a pause and both systems dropped the
camping list after “uh-huh”. Reopen on improved native handling of pauses
and acknowledgments. Avoid a custom detector.

Gemini $0.061856 vs control $0.099327 estimated. An invalid Chrome
recording adds $0.011694 outside scoring. The identical replacement
passed. Total estimate $0.371190 across both rounds, conservative ledger
$0.432315 of $1.50. No holds or activation. Both isolated
worktrees remain for review and local audio.

## Decision after review

Cam chose Gemini Live 1 for its speed, handling of corrections and ability
to continue a conversation during retrieval. The incumbent also abandoned
its answer after an acknowledgment and spoke over resumed speech. Preserve
both failures and use matched acceptance criteria for the integrated path.
The selection supersedes the recommendation to wait for a model update.

Storybook owns the new story, architecture, private-data review, real-device
tests, recovery proof and rollout. Conductor has no implementation task.
Keep both `codex/gemini-live1` worktrees under
`/Users/cam/.codex/worktrees/live12/` for review. Storybook retains the
ignored synthetic audio and listening pages locally.
