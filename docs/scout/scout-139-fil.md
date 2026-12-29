# Scout 139 — Fil for CineForge

2026-12-29 · CineForge only · **Adapt** · Source and code review

[Meng To's announcement](https://x.com/mengto/status/2137850716891013527)
links to [Fil](https://fil.design/) and its [local edition](https://github.com/MengTo/fil#readme).
Fil connects prompts, reference files and results visually, keeps runs, and
shows costs before generation. Agents can work on the same canvas via MCP
with daily spending limits. The [model catalog](https://github.com/MengTo/fil/blob/main/server/models.js)
serves both selection and pricing. Local use is single-person and bring-your-own-key.
Provider requests can send assets off-device. Team features, hosting and social
automation are excluded. Hosted at-cost pricing is the author's claim.

## What would help a director?

CineForge's Ideal emphasizes reacting to alternatives and handing editing
off to an NLE. Story 056 already supplies contact sheets, favorites, variant
seeds and decision history. Keep that workflow. A separate canvas or MCP
integration would need to reconcile two histories and two spending controls.
Use the interaction ideas independently. Fil lists AGPLv3 for its code.

**Original finding before Story 240**

In `ui/src/components/ContactSheetRow.tsx`, “Regenerate from here” invoked
`handleRegenerateFromRound` in `DesignStudySection.tsx`. It restored the
directive, supported model and count, cleared both reference lists and disabled
the seed. The request otherwise used the latest seed. Yet `DesignStudyRound`
in `ui/src/lib/api/design-study.ts` already carries both lists and the original
seed filename. A director changing only the lighting could lose the face or
wardrobe reference. Fil's visible connections suggest making the input set
explicit. Its own exact replay behavior was not tested.

- Preview the original references, exclusions and seed as editable thumbnails.
  Flag missing assets or unavailable models before spending. Keep a clear
  start-fresh action. Describe this as reusing inputs, since preferences,
  prompt assembly and model outputs may change.
- Test with two rounds using different seeds and an older round containing
  both kinds of reference. Change only lighting. Intercept the request and
  verify the older seed and both lists survive, no generation starts on
  selection, and prior decisions remain intact. Repeat with a missing file.
  Confirm backend resolution of older filenames before promising reuse.
- **Secondary** — Extend draft Story 138 to cover `CompositionBar.tsx`.
  Show the estimated round total beside Generate when model or count changes.
  Check one versus eight images and unknown pricing with fixtures. Reuse
  backend estimates and distinguish them from billed usage.

## Follow-up — CineForge Story 240

Story 121 deliberately branches from a directive without session references.
[Story 240](https://github.com/copperdogma/cine-forge/blob/main/docs/stories/story-240-design-study-reuse-round-inputs.md)
preserves that action alongside editable input reuse. The route sends a prompt
and uses generic variation wording for a seed. Saving its filename does not
establish image conditioning.

The implementation preserves prior choices, supports the Nano Banana 2.1
default, checks missing assets before spending and recovers interrupted
rounds. Desktop and mobile checks used a sample project and stubbed image
generation. No Fil dependencies or live image quality claims. Upfront pricing
remains a separate Story 138 recommendation.
