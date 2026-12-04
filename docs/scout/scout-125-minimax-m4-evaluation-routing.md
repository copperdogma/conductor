# Scout 125 — MiniMax M4 evaluation proposal

December 4, 2026 · Stage 1 · Selection pending · US$0 spent

Start with Doc Web's reviewed handwriting reader. CineForge has a specific
motion-understanding question and Storybook has an image-token cost question.
The proposed maximum is **US$12.85**, inclusive of controls, review and
bounded recovery. Each owner has an independent cap.

## API and fixture eligibility

MiniMax announced M4 and lists `MiniMax-M4` on its OpenAI-compatible
`https://api.minimax.io/v1/chat/completions` and Anthropic-compatible
`https://api.minimax.io/anthropic/v1/messages`. It accepts text, images and
video and returns text. It has a 1M-token context, function tools and adaptive
thinking on every request. Native Chat Completions uses `reasoning_effort`
with low, medium, high, xhigh and max. The native default is max. Thinking
counts against generated output and its bill. Native temperature and top-p
are fixed. MiniMax lists $0.80 cold input, $3.10 output and $0.05 cache read
per million tokens. The evaluated ledger covers M3.1 Flash GA and has no M4
attempt. [Announcement](https://www.minimax.io/blog/m4),
[native Chat API](https://platform.minimax.io/docs/api-reference/text-openai-api),
[native Messages API](https://platform.minimax.io/docs/api-reference/text-anthropic-api),
[pricing](https://platform.minimax.io/docs/pricing/overview),
[prior M3.1 results](scout-099-minimax-m31-flash-ga-evaluation-routing.md#completed-owner-decisions--2026-10-20).

Use OpenRouter Chat Completions with `minimax/minimax-m4-20261203`, public alias
`minimax/minimax-m4`, pinned to Minimax. The dated endpoint catalog currently
resolves to one matching row at the native rates with 524,288 maximum completion
tokens. The route accepts images and video and advertises reasoning, tools and
JSON output. The provider lists JSON output without JSON Schema enforcement,
and the endpoint supports automatic tool choice rather than forced functions.
Vercel lists the M4 alias with a structured-output flag, text and image input,
and a 262,144-token output limit. That flag leaves exact served identity,
upstream schema enforcement and owner access to qualify. This proposal uses
the existing OpenRouter credential path. **Access: unverified.** No
authenticated probe or owner credential was used for this recommendation.
[Dated router endpoint](https://openrouter.ai/api/v1/models/minimax/minimax-m4-20261203/endpoints),
[OpenRouter model contract](https://openrouter.ai/minimax/minimax-m4),
[Vercel catalog](https://ai-gateway.vercel.sh/v1/models).

The proposed M4 endpoint is absent from OpenRouter's public ZDR registry.
MiniMax's general API privacy terms allow processing of inputs and outputs,
and retention and model-improvement use may apply. Admit only the specific
rights-verified public and authored synthetic fixtures below. Controls and
reviewers use their owners' established eligible routes. For each selected
lane, qualify the original payload, terminal output, usage, dated served ID
and provider receipt. Record requested effort and actual usage separately.
Recheck rates, limit provider and model fallbacks, use cold prices for
reservations and preserve raw receipts before parsing. Reserve unsettled
exposure and fees before dispatch. [ZDR registry](https://openrouter.ai/api/v1/endpoints/zdr),
[MiniMax API privacy policy](https://platform.minimax.io/protocol/privacy-policy),
[OpenRouter reasoning](https://openrouter.ai/docs/guides/best-practices/reasoning-tokens).

## Evaluate now

| # | Owning task | Incumbent or reference | Decision | US$ cap |
|---|---|---|---|---:|
| 1 | Doc Web · reviewed handwriting, LOC Barney | Gemini 4 Hydrogen HIGH; Gemini 3.8 Flash runtime reference | Qualify a public-source handwriting replacement through the image and PDF recipes. | 7.50 |
| 2 | CineForge · ordered-frame `video-understanding` v4, `vfp_active_001` | GPT-6.1 Sol low and GPT-6 Luna low | Decide whether a strict M4 route is worth qualifying for the headless benchmark. | 3.50 |
| 3 | Storybook · Story 056 photo/OCR, FS001 | Gemini 2.5 Flash-Lite | Decide whether a production photo-challenger qualification is justified. | 1.85 |

### 1. Doc Web

Start high with 32,768 total output tokens for difficult literal handwriting.
Use the original public LOC Barney image, frozen prompt, first-line metadata
and HTML contract. Require ≥.99 literal fidelity and direct review for
omitted, normalized or invented wording. Hydrogen scored .988481 and Flash
.982418 on their latest fresh Barney reads. M3.1 Flash scored .757773 on
its earlier screen. A valid source miss stops M4's handwriting arm.

On a pass, advance to Alverson and the owner-frozen, rights-verified Wills
page, then run the real image and PDF recipes through exported HTML. Use
fresh matched controls, require the absolute gate on every page, and require
a material source-quality gain or ≥20% lower reader cost or latency at
parity without worsening the other operating metric. If eligible and fully
qualified, prepare a reviewed public-source reader replacement and retire
the superseded implementation for that role. If the consumer cannot isolate
eligible traffic, retain the incumbent pending a route eligible for its actual
payloads. Preserve disagreement detection, first OCR, source provenance and
operator review. The evidence does not address whole-book consolidation.

Four M4 slots including operational recovery at $0.901581 each, four
Hydrogen slots at $0.54 and four Flash slots at $0.27 reserve about $6.85
before applicable fees. Source review requires no paid judge. High is the
single planned setting because fidelity is the likely constraint; a meaningfully
different effort hypothesis would need its own evidence.
[Doc Web Attempt 101](https://github.com/copperdogma/doc-web/blob/bbdc7901e39ec9efc97a5c6b49c4e271eca69dca/docs/evals/attempts/101-glm54-source-fidelity.md).

### 2. CineForge

One capability screen on five authored original ordered JPEGs. Start high
with 8,192 total output tokens to give M4 headroom for subtle temporal and
color evidence while preserving the decision's latency threshold. Use the
frozen source task, its complete 13-field schema and local validation, fresh
Sol/Luna controls, and fixed blind Opus 4.6 reviewing the original frames.
OpenRouter's known schema limitation makes the candidate arm a diagnostic:
use JSON-object mode with the full schema supplied as instructions. Require
structure ≥.70, rubric and combined ≥.80, grounded figure growth and teal
detail, zero invented events, ≤15 s and ≤$0.02 subject cost. M3.1 Flash saw
the growth but missed the combined floor. GLM-5.4 described the figures as
still and the latest Sol reference scored .76110 combined.

Stop on the first valid failure. A pass justifies checking a route with
provider-enforced schemas and then a fresh independent frame cohort. It
supplies no production replacement on this one-case scope. Two M4 slots
including one operational recovery reserve about $1.65. Four review slots
including a saved-output repair reserve $1.22. Up to $0.25 covers fresh
controls, with remaining headroom for fees. Lower effort would answer an
economics question after a capability pass. Higher settings are outside
this short latency-bounded screen. Native MP4 sampling is a separate
task. Defer ScriptBible because its ingest contract requires strict
schema and numeric bounds. Keep the complete workspace and commercial
screenplay material outside this campaign.
[CineForge Attempt 064](https://github.com/copperdogma/cine-forge/blob/56b4fcb9c0cb3ca80f8b07712eeff86f87ab275c/docs/evals/attempts/064-glm54-ordered-frames-and-script-bible.md).

### 3. Storybook

Start low with 8,192 total output tokens on the original authored FS001 PNG,
the production prompt and local validator. A fresh Gemini 2.5 Flash-Lite
arm controls the original photo comparison. The opening fixture requires
all nine field checks, exact caption and grounded visible facts, ≤5 s and
≤$0.001 per image. Flash-Lite recently scored 7/9 and cost $0.0001854.
Vercel reports that M4 uses fewer visual tokens than earlier MiniMax models.
At M4's price, 1,250 cold input tokens consume the whole per-image allowance
before the first output or thinking token. Use exact counts if available;
otherwise admit one serial opening generation with the original image and
settle actual cold cost before advancing. Hold image settings fixed.

Only a complete opening pass advances to authored FS006 and one newly
frozen independent authored image, followed by the normal synthetic
upload-to-artifact flow. Stop on cost, timing or source-fidelity misses.
A pass would identify a photo-only contender. Real family photos require a
separate eligible route and production decision. Low targets the hard
cost and latency gates; there is no effort sweep. With serial reconciliation,
two full-context M4 slots reserve about $1.65, previous successful M4 cases
settle at ≤$0.001 each, and up to $0.04 covers controls. The remainder
covers fees. Use direct source adjudication. Defer persona given Luna's
recent clean warmth/Friday slice, its $0.0000556 mean turn cost, and the
new route's private-content restriction. Complete extraction/linking uses
a strict contract, and separate scanned-PDF fallback still needs a
rights-cleared example of that intake failure.
[Storybook Attempt 208](https://github.com/copperdogma/storybook/blob/118bce10a72512065c5e3760af858d46138e3496/docs/evals/attempts/208-glm54-scout124-storybook.md),
[image encoding announcement](https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway).

## Not recommended now

| Registered owner | Disposition and reason |
|---|---|
| Board Game Ingester | **Defer.** Physical contours and reviewed orientation have strong discriminators, but production-style paths require typed provider output. Same-family diagnostic contours lost material pixels, and the orientation route failed exact schema. Reopen when a route can enforce the owner contracts. Restricted rulebook scans and joint intake require eligible fixtures and separate package evidence. |
| Dossier | **Defer.** Standalone SemanticGraph, especially the two-family continuation, needs enforced full schema to judge a multi-stage replacement. M3.1 tied on meanings in one prompted-JSON long-history diagnostic. Another relaxed run leaves the same decision blocked. Keep Sol for graphs and Luna for the separately cheap identity question lane. |
| Echo Forge | **Defer.** Reviewed Ember outlines passed independent matcher cases at $0.00126 average. At 2,211 input and 1,192 visible tokens M4 projects $0.00546 before reasoning. Playback intent needs hard false-control and ambiguity evidence and has an inexpensive Liquid incumbent. Reopen on a representative maker-facing defect or a measurable operating gain. Text output supplies no audio synthesis. |
| Ultima IV Web | **Defer.** The maintained replay is script-first. A matched live model player still needs its implemented runner and an independently scored eligible gameplay cohort. |
| Financial Hub | **Defer.** The Financial Reporting checkout handles private household reports without an eligible benchmark that scores decision quality. |
| Financial Monthly Analysis | **Defer.** Financial Data has synthetic publication and access proofs, with no eligible reconciliation corpus that validates household conclusions. |
| Robo Rally | **Do not evaluate.** Deterministic game rules and scripted policies own the maintained evaluation. Rules extraction would require a separate eligible manual and scored owner lane. |
| VLC Thumbs | **Do not evaluate.** The standalone checkout uses native decoding, caching and bookmark behavior, with no inference slot. |

Within Doc Web, Image011 assisted cropping still needs exact original-image
and typed boxes support. The literal table reader also requires exact
pre-dispatch counting on the complete original image and schema against its
26,000-token guard. Public MiniMax image token estimates cannot clear that
gate. Page-safety needs new independent uncertainty coverage and an active
review consumer. Crop-only validation already has a low-cost reviewed path;
whole-book OCR and removal of trim need their own representative cohorts.
[Prior owner comparison and controls](scout-124-glm-54-evaluation-routing.md).

## Selected execution — December 4, 2026

Cam selected all three evaluations. The selected caps are $7.50 for Doc
Web public-source handwriting, $3.50 for CineForge synthetic ordered frames,
and $1.85 for Storybook synthetic photo grounding. Each owner uses a separate
worktree and hard spend ledger. The public route recheck found the dated
Minimax endpoint at the proposed price and no M4 ZDR listing. No other eval
lane or account setting is in scope.

## Results and replacement decisions

**Retain the incumbents in all three owners.** Each owner ran one fresh matched
source case. M4's exact dated route was callable on each account. All three
answers were terminal and locally valid for the scoped output. The CineForge
answer used a JSON-object diagnostic, so upstream enforcement of its schema
remains unavailable on the tested route. These cases establish first-case
transport, with limited reliability evidence. No within-task effort comparison,
additional source panel, or private production content was involved.

| Owner task | Fresh comparison and decision |
|---|---|
| Doc Web reviewed handwriting | M4 high scored .865928 on Barney versus Hydrogen HIGH .986695 and Gemini 3.8 Flash .984505. M4 took 314.085 s and US$0.099671 versus 65.727 s/$0.091572 and 26.818 s/$0.0136905. M4 dropped cloth tents and cedar brush from a clear line. All three missed .99. Keep reviewed Hydrogen and runtime Flash. Alverson, Wills and image/PDF export validation were untriggered. |
| CineForge ordered frames | M4 high scored .53770 combined versus Sol 6.1 low .73215 and Luna low .63925. M4 took 27.655 s and $0.0087571 versus 7.829 s/$0.0099335 and 4.120 s/$0.000561175. M4 saw both figures grow, missed teal and inferred a camera push-in and drift unsupported by the frames. All three missed the .80 quality floor. Keep Sol for headless quality comparison and Luna for the low-cost reference. No strict-route qualification follow-up is warranted for this result. |
| Storybook photo grounding | M4 low and Gemini 2.5 Flash-Lite each scored 7/9 and transcribed the caption exactly. M4 took 9.244 s and $0.00356410 versus 1.848 s and $0.00018540. M4's cold input alone was $0.00185120, above the entire $0.001 threshold. Keep Flash-Lite. FS006, the independent image and upload consumer were untriggered. |

Authenticated same-generation receipts bound the dated checkpoint to Minimax
on all three original payloads. Requested effort was high for Doc Web and
CineForge and low for Storybook, without independent level acknowledgment.
Billed reasoning tokens were 31,419 of 31,794 output for Doc Web, 1,784 of
2,025 for CineForge and 325 of 599 for Storybook. Other levels, native video
and private routing remain unmeasured. A provider/API delay check used the
[OpenRouter error guide](https://openrouter.ai/docs/api/reference/errors-and-debugging).
The handwriting request ultimately produced a valid, terminal response and no
recovery or extra effort arm was triggered.

## Accounting and custody

Eleven paid generations settled with no unresolved exposure. Candidate
requests accounted for $0.111992200 in provider charges, controls for
$0.115942575 using measured usage or provider charges, and the three CineForge
blind reviews for $0.060255000. The metered and usage-rated total was
**US$0.288189775**. Including $0.008959376 in conservative credit-fee
allowance, the campaign accounted **US$0.297149151 of US$12.85**.
Credit-fee allowances are separate from invoice reconciliation.

| Owner | Paid calls | Accounted / cap | Evidence |
|---|---:|---:|---|
| Doc Web | 3 | $0.212907180 / $7.50 | [Attempt 102](https://github.com/copperdogma/doc-web/blob/ddb8ea4f380d45a4318439c69217a3f0ef317f12/docs/evals/attempts/102-minimax-m4-handwriting.md) · [offline verification](https://github.com/copperdogma/doc-web/blob/ddb8ea4f380d45a4318439c69217a3f0ef317f12/docs/evals/evidence/102-minimax-m4/verification.json) |
| CineForge | 6 | $0.080207343 / $3.50 | [Attempt 065](https://github.com/copperdogma/cine-forge/blob/85dc873c53c0bc247d46ad00b47cfb85eaf1ca4b/docs/evals/attempts/065-minimax-m4-ordered-frame-diagnostic.md) · [artifact manifest](https://github.com/copperdogma/cine-forge/blob/85dc873c53c0bc247d46ad00b47cfb85eaf1ca4b/docs/evals/evidence/scout-125-minimax-m4/manifest.json) |
| Storybook | 2 | $0.004034628 / $1.85 | [Attempt 209](https://github.com/copperdogma/storybook/blob/8dae30e4e4ab9e9465aaeca8de8f92cc6197f813/docs/evals/attempts/209-minimax-m4-scout125-photo.md) · [offline verification](https://github.com/copperdogma/storybook/blob/8dae30e4e4ab9e9465aaeca8de8f92cc6197f813/docs/evals/artifacts/minimax-m4-20261204/verification.json) |

The three isolated worktrees were retained uncommitted to preserve each
owner's new records and protected evidence. Doc Web and CineForge used
existing owner credentials. Conductor removed the temporary Storybook
`OPENROUTER_API_KEY` and verified absence by variable name.

| Owner | Retained worktree | Branch | Exact remote base |
|---|---|---|---|
| Doc Web | `/Users/cam/.codex/worktrees/minimax-m4-20261204/doc-web` | `codex/minimax-m4-20261204-doc-web` | `bbdc7901e39ec9efc97a5c6b49c4e271eca69dca` |
| CineForge | `/Users/cam/.codex/worktrees/minimax-m4-20261204/cine-forge` | `codex/minimax-m4-20261204-cine-forge` | `56b4fcb9c0cb3ca80f8b07712eeff86f87ab275c` |
| Storybook | `/Users/cam/.codex/worktrees/minimax-m4-20261204/storybook` | `codex/minimax-m4-20261204-storybook` | `118bce10a72512065c5e3760af858d46138e3496` |
