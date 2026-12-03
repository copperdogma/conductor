# Scout 123 — Amazon Ergo Base evaluation routing

December 1, 2026, America/Edmonton. Stage 1 complete. Campaign maximum US$0.

## Checkpoint and access

Interpret “Ergo Base” as the pretraining checkpoint in Amazon's code and
document loss comparisons. Amazon describes pretraining and post-training
separately. Its release and model collection identify the post-trained
Ergo, variants at different precisions, and a speculative decoding draft.
No public weights or hosted selector explicitly identifying the pretraining
checkpoint were verified. Access, API contract, effort, price and retention
for that exact checkpoint are unverified. The evaluated-model ledger has no
matching prior attempt.
[Amazon release](https://www.aboutamazon.com/amazon-ergo),
[published weights](https://huggingface.co/Amazon-FMR),
[evaluated-model ledger](../model-watch/evaluated-models.md).

If “Base” means standard hosted Ergo rather than the Turbo preview, the
post-trained `amazon.ergo-1.0` is publicly listed on Bedrock Runtime through
`global.amazon.ergo-1.0` or `us.amazon.ergo-1.0`. Bedrock Converse supports
text input and output, structured outputs and client tools. Amazon describes
always-on fixed reasoning effort. Standard global input and output are
US$1 and US$3 per million tokens. US Geo is US$1.10 and US$3.30.
Amazon documents zero data retention and zero operator access on Bedrock.
OpenRouter also lists `amazon/ergo-1.0`; any router route needs its own
policy check. Owner-account callability has no verified evidence.
[Bedrock card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html),
[Amazon model card](https://huggingface.co/Amazon-FMR/Ergo),
[OpenRouter listing](https://openrouter.ai/amazon/ergo-1.0).

## Portfolio disposition for the requested checkpoint

| Registered owner | Disposition |
| --- | --- |
| Dossier | **Defer.** Standalone semantic value on synthetic text is a potential candidate for a separately scoped post-trained comparison. The pretraining checkpoint has no verified route. |
| Storybook | **Defer.** Synthetic Luna persona and complete extraction/linking are separable text lanes. Photo grounding needs source-image support. |
| Doc Web | **Defer.** Literal tables, handwriting and detector lanes need source pixels. Text-only consistency sidecars still need a reachable consumer decision. |
| CineForge | **Defer.** The ordered-frame benchmark needs image inputs. ScriptBible text work needs eligible full sources and complete outcome scoring. |
| Board Game Ingester | **Defer.** Orientation and contours need image inputs. The rulebook-to-Builder path needs rights-cleared source material and end-to-end consumer evidence. |
| Echo Forge | **Defer.** Reviewed text outlines are a possible lane after access and a concrete quality or economics hypothesis. Playback intent already has a cheap deployed classifier with a strict false-control gate. |
| RoboRally | **Do not evaluate.** Deterministic game execution is authoritative and the private manual is outside the ordinary payload boundary. |
| Ultima IV Web | **Defer.** A new player-model comparison needs an eligible, outcome-scored gameplay cohort and runner. |
| Financial Hub | **Defer.** Current owner is Financial Reporting. Household sources are private and an eligible synthetic decision-quality corpus was not found. |
| Financial Monthly Analysis | **Defer.** Current owner is Financial Data. Synthetic publication/security checks do not score private source reconciliation. |
| VLC Thumbs | **Do not evaluate.** The current top-level VLC Thumbs repo uses native decoding, caching and bookmarks. |

The three stale registry paths were resolved read-only. Text and vision
fit observations refer to documented hosted Ergo when relevant. Public
API evidence identifying the exact pretraining checkpoint reopens access
routing. A clarification that the standard hosted model is intended
reopens Stage 1 for that model. No authenticated probe or inference ran.

## Standard Ergo 1.0 — December 3, 2026

Cam confirmed the standard hosted candidate. Stage 1 is complete and owner
selection is pending. No matching prior attempt appears in the evaluated-model
ledger. Use native Bedrock Runtime with `global.amazon.ergo-1.0` via Converse
or ConverseStream. The route is API-listed and owner-account access is
unverified. Bedrock documents text input/output, JSON Schema constrained
outputs and client tools, plus zero retention and operator access. Limit the
campaign to owner-verified synthetic text. OpenRouter's `amazon/ergo-1.0`
is also listed. The proposed caps and privacy scope apply to direct global
Bedrock at US$1/M input and US$3/M output, without explicit cache writes.
[Bedrock model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html),
[structured output subset](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html),
[OpenRouter listing](https://openrouter.ai/amazon/ergo-1.0).

Ergo always reasons. Use the model's native fixed effort for all arms.
Reasoning consumes the output allowance. Start with 8,192 total output
tokens for short tasks following AWS guidance, and reserve larger allowances
for full structured artifacts. Reconcile usage including reasoning. No
effort sweep is proposed. Output-cap recovery is allowed within the reserved
requests and owner cost gates. Before paid dispatch, verify owner access
infrastructure, compile the exact required schema against Bedrock's subset,
freeze fixture provenance and preflight the rendered case matrix. Enforce
per-request worst-case admission against each pool and reconcile outstanding
requests before spending the same budget again. Bedrock CountTokens is
unavailable for Ergo. Use conservative measured request-size bounds and stop
before dispatch if the reservation cannot be substantiated.
[Amazon model card](https://huggingface.co/Amazon-FMR/Ergo),
[AWS output-limit guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html).

### Evaluate now

| # | Owner and maintained lane | Decision | Maximum |
| --- | --- | --- | ---: |
| 1 | Dossier, `standalone-semantic-value` | Screen direct SemanticGraph jobs against GPT-6.2 Sol for namesakes and GPT-6.1 Sol for history. | US$7.00 |
| 2 | Storybook, `luna-persona` and `c2-single-pass-linking-baseline` | Qualify the persona generation call against Luna if warranted. Independently screen full extraction/linking against Opus 4.7. | US$7.00 |
| 3 | CineForge, `script-bible` exact runtime | Screen the screenplay-to-ScriptBible call against Gemini 3.5 Flash-Lite. | US$1.25 |

**1 — Dossier.** Start with the two authored namesake snapshots and fresh
GPT-6.2 Sol controls using maintained settings. If fidelity holds, compare
synthetic Story 184 v4 `long-history-two-families/follow-1` against fresh
GPT-6.1 Sol. Apply the exact graph schema, canonical compilation and blind
Opus 4.6 review of each obligation, graph row and whole-source effect. Stop
on a material unsupported assertion, attribution error, lost correction or
collapsed identity uncertainty. Advance a boundary only for a material
source-quality gain or at least 20% lower subject cost at parity with no
latency regression. Prior Sol 6.2 matched namesake quality at US$0.048384 for
two snapshots. The full history was slower than Sol 6.1 at a similar cost
of about US$0.18. Ergo can test that cost/quality tradeoff directly.
This is screening only. A win prioritizes qualification on the full
owner cohort, independent histories and actual semantic consumer before
switching a job or retiring staged extraction.

Use up to 8,192 output for namesakes and 32,768 for history. Two candidate
slots at 16,000/8,192 plus two at 110,000/32,768 reserve US$0.497760, including
one recovery or short preflight in the last slot. Three controls reserve up to
US$3.00. Six blind reviews and saved-output judge recovery reserve up to
US$3.50. No private histories. The four-slot design uses the first exact
namesake request as the contract probe and scores it only if valid.
[Prior paired results](scout-117-gpt62-sol-evaluation-routing.md#task-level-decision-table).

**2 — Storybook.** Persona pool US$1.50. Start with a warmth/control case and
the full Friday continuity group. Run the maintained 12 turns in seven reset
groups through the render of `buildPrompt` against fresh Luna. Keep native
8,192 output allowance for Ergo and blind Sonnet 5.5 judging. Stop on invented
memories, an Inference Firewall failure, or a decisive loss of interactivity.
Require all 12 source/rubric requirements, at most US$0.01 per turn and 5 s
under the owner's cold/warm reporting. Prior Luna missed Friday continuity.
Ergo would need to fix a meaningful source-grounded weakness or deliver a
material operating gain at parity. If it does, confirm once on an independent
synthetic continuity/warmth group of up to three turns, exercise the real
streaming chat path, and prepare a persona-only replacement patch preserving
memory, retrieval and question selection. Budget 19 calls per arm, including
qualification and recovery, plus 18 judge requests. At 8,000 input per call,
8,192 Ergo output and 512 Luna output, reserve US$0.642808 combined using
Luna US$0.125/M input and US$0.50/M output. Allow US$0.612 for judges at
8,000/1,400 and US$2.50/M and US$10/M.

Extraction/linking pool US$5.50. Start with synthetic LC026 two-Sarahs and
LC001 under the complete single-call contract. Continue to LC016 and LC027
if useful and eligible, with matched Opus 4.7 controls, frozen deterministic
checks and blind Haiku 4.5 reviews. Require structural and semantic scores
of at least 0.90 and LC026 linkage at least 0.90, with zero material
unsupported attribution, inflated certainty or collective false people.
Prior Sol 6.2 gave up linkage and structure despite cheaper calls. Ergo
can test whether a cheaper single call can actually preserve those outputs.
Use 65,536 output tokens for complete extraction. Five candidate calls at
26,000/65,536 reserve US$1.11304, including one recovery. Four controls
reserve up to US$2.00 and 24 three-dimension scalar reviews plus judge repair
up to US$2.30. This lane is screening only. The independent LC041 oracle and
connected C2 consumer remain prerequisites for replacing the Dossier-backed
product pipeline. The two Storybook pools are independent. No family sources
or images. [Prior paired results](scout-117-gpt62-sol-evaluation-routing.md#task-level-decision-table),
[Luna pricing](https://developers.openai.com/api/docs/models/gpt-6-luna),
[Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing).

**3 — CineForge.** Start with owner-authored synthetic Open Frequency under
the production `ScriptBible` schema and prompt. Score using the maintained
deterministic scorer and source rubric, reconciling known paraphrase scoring
ambiguity without changing frozen gates. Use 8,192 Ergo output allowance
initially, tracking the actual billed total. Require overall at least 0.90,
at most 30 seconds and at most US$0.01 subject cost. At 3,000 billed input
tokens only about 2,333 output tokens fit that cost gate. A prior Grok arm
passed quality and latency and missed price at US$0.011548. Ergo's pricing
makes this a bounded test without assuming its fixed reasoning will fit.
Stop on a valid hard-gate miss. If it clears, run one fresh Gemini 3.5
Flash-Lite comparator under the same prompt and schema to check the gain.
Reserve three candidate slots at up to 8,000/16,384 (US$0.171456 total),
up to US$0.10 for control and up to US$0.80 for the owner rubric and
saved-output repair. Screening only. A win reopens the rights-cleared second
screenplay and actual ingest validation, with a reviewable sole-call patch
after that evidence. No The Mariner source is admitted to this selection.
[Owner progressive stop](https://github.com/copperdogma/cine-forge/blob/fd0cabc6007a583ae12758116e35ac41c5df65a2/docs/evals/attempts/038-grok47-video-and-script-bible.md).

### Not recommended now

| Registered owner | Disposition |
| --- | --- |
| Doc Web | **Defer.** Literal tables, handwriting, crop detection and image safety require source pixels. Text consistency sidecars lack a reachable replacement decision. |
| Board Game Ingester | **Defer.** Orientation and contours require image inputs. The rules/inventory text lane needs rights-cleared source and a Builder package decision whose outcome it can change. |
| Echo Forge | **Defer.** Reviewed Ember outline averaged US$0.00126 and passed independent actual-matcher cases. At prior Mini usage, Ergo projects US$0.00579 before reasoning. A new representative outline defect could justify testing a pricier model. Playback intent needs single-attempt responsiveness and zero false controls. Retain the inexpensive deployed Liquid classifier. Audio generation and transcription require other modalities. |
| Ultima IV Web | **Defer.** The live player comparison still needs an eligible outcome-scored gameplay cohort and runner. |
| Financial Hub | **Defer.** Financial Reporting uses private household sources and lacks an eligible synthetic decision-quality benchmark. |
| Financial Monthly Analysis | **Defer.** Financial Data's synthetic publication/security fixtures cannot score private reconciliation quality. |
| RoboRally | **Do not evaluate.** The deterministic engine is authoritative. No current model replacement decision warrants sending rules sources. |
| VLC Thumbs | **Do not evaluate.** Native decoding, caching and bookmark behavior have no model-owned replacement lane. |

Within recommended repos, retain Luna for Dossier identity decisions. Its
~US$0.000045/case in recent comparisons and subsecond latency would be hard
to match with the generative tariff, and direct graph extraction is a
separate role. Leave unconnected decision sidecars in Dossier and Storybook
deferred. Storybook photo grounding and CineForge ordered frames need image
inputs. CineForge character, entity, scene and other text extraction refs
depend on The Mariner or an owner-confirmed independent runtime decision.
Prioritize the eligible ScriptBible case with the known near-miss on cost.

Campaign maximum **US$15.25**, including controls, judging and bounded
recovery. No authenticated probes, target-repo edits or benchmark calls
occurred in Stage 1.

## Selected campaign — direct Bedrock access stop

December 3, 2026. Cam selected all three numbered owners. The only
approved candidate route is direct Bedrock Runtime
`global.amazon.ergo-1.0`. Each owner independently checked for an
authorized access path before making a request. The process has no Bedrock
bearer token or selected AWS profile. Conductor's eval credential helper
has no Bedrock provider mapping. The local Storybook AWS profiles and
variables are documented for S3/KMS storage and backups. No evaluated
owner documented an AWS identity authorized for this Bedrock inference
campaign. AWS documents the required invocation permission for the
global profile. [AWS access setup](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html).

| Owner | Owner preflight and latest locally cached remote base | Disposition |
| --- | --- | --- |
| Dossier | `e128a882edd7b4aeb3c57cc3a0764af81f6ed54b`. No Bedrock evaluation access in current owner instructions or operational surfaces. | Retain GPT-6.2 Sol namesake reference and GPT-6.1 Sol long-history reference. Defer Ergo graph comparison. |
| Storybook | `94cc23ae1bfefeb7644f721dbb8eef31a14154ae`. Owner AWS setup is for S3/KMS, with no Bedrock evaluation authorization. | Retain Luna persona, Opus 4.7 research reference, and the Dossier-backed production extraction path. Defer both Ergo lanes. |
| CineForge | `fd0cabc6007a583ae12758116e35ac41c5df65a2`. No designated Bedrock access. Static contract review found numerical constraints in the runtime schema that Bedrock excludes. | Retain Gemini 3.5 Flash-Lite for ScriptBible. The exact-schema arm needs a route that enforces those constraints or a separately approved adapter study. |

The reported refs are local inspection points. There were no owner worktrees,
branches, credential transfers, authenticated probes, or calls. Spend and
unresolved exposure were both US$0. The selected fixed reasoning arm, native
contract, reliability, quality, latency and task economics are unmeasured for
all four lanes. This is an access prerequisite, with no provider rejection
observed.

Dossier needs a narrow Converse adapter and exact-schema preflight.
CineForge's `ActStructure.act_number` and `ScriptBible.confidence`
have numeric bounds that Bedrock cannot enforce through structured output.
An adapter study could enforce supported JSON constraints remotely and
the original numeric bounds with the unchanged local Pydantic parser.
It would measure a different enforcement boundary from the selected
provider-strict arm. [AWS schema constraints](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html#structured-output-schema).

Resume under the existing selection when Cam identifies an AWS identity
authorized for direct evaluation on the global profile or designates a
securely configured Bedrock evaluation credential. Then refresh each remote
base, isolate owner worktrees and verify request admission and exact contracts.
OpenRouter lists the exact model with a Bedrock global endpoint at the
same published inference rates. That alternative introduces router data
handling, potentially different billed usage, latency and contract support.
It needs separate route approval and current exact-endpoint qualification.
[OpenRouter model listing](https://openrouter.ai/amazon/ergo-1.0),
[OpenRouter provider controls](https://learn.openrouter.ai/courses/control-routing/provider-selection).

### OpenRouter route proposal — December 3, 2026

OpenRouter's public endpoint catalog confirms `amazon/ergo-1.0` on
`amazon-bedrock/global` at US$1/M input and US$3/M output, with structured
outputs listed. The central OpenRouter eval credential is configured.
Propose resuming Dossier (1) and Storybook (2) through that exact endpoint,
requiring the existing output contracts and disabling endpoint fallback.
Keep the original per-owner caps, for a revised maximum of US$14.00.
Use the existing funded key and no credit purchase or account setting
change. Admit only the selected owner-verified synthetic inputs. OpenRouter
processes requests and records usage metadata, and reports that prompt and
completion logging is off by default. The exact endpoint's authenticated
access, payload policy and schema support still need to be qualified.

CineForge (3) remains deferred on this endpoint. Routing through OpenRouter
does not establish provider enforcement for Bedrock's unsupported numeric
bounds. Other listed hosts advertise structured outputs, but none has been
verified against the full ScriptBible schema. No authenticated call or
change of route has occurred.
[Exact public endpoints](https://openrouter.ai/api/v1/models/amazon/ergo-1.0/endpoints),
[OpenRouter billing and logging](https://openrouter.ai/support/),
[AWS schema subset](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html#supported-json-schema-features).

### OpenRouter route selection — December 3, 2026

Cam approved the revised route for Dossier and Storybook. Dossier has a
US$7.00 cap. Storybook has US$1.50 for persona and US$5.50 for extraction,
with no cross-pool borrowing. The selected route is OpenRouter
`amazon/ergo-1.0` pinned to `amazon-bedrock/global` for both owners.
CineForge's exact-schema arm remains deferred.

**Dossier owner result.** Exact-schema offline preflight assembled all three
selected synthetic requests. Their common schema requires `minimum`,
`minLength`, and `minItems: 2`, which Bedrock's supported subset excludes.
OpenRouter has no documented translation preserving those constraints on the
pinned endpoint. US$0 spent and US$0 unresolved against US$7.00. No key
injected and no authenticated calls. Retain GPT-6.2 Sol for namesakes
qualification and GPT-6.1 Sol for the tested long continuation. Reopen
only when an authorized route can enforce the actual graph schema.
Owner worktree retained uncommitted at
`~/.codex/worktrees/ergo-openrouter-20261203/dossier`, branch
`codex/ergo-openrouter-20261203-dossier`, verified remote base
`e128a882edd7b4aeb3c57cc3a0764af81f6ed54b`.
[Owner attempt](https://github.com/copperdogma/dossier/blob/982ca59e4ec9102b2ec89ee77ea16f30d6dc4f0a/docs/evals/attempts/050-scout123-ergo-openrouter-20261203.md),
[AWS schema constraints](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html#supported-json-schema-features).

### OpenRouter campaign result — December 3, 2026

| Owner and lane | Evidence and economics | Recommendation |
| --- | --- | --- |
| Dossier, direct SemanticGraph | Three synthetic requests rendered. Pinned Bedrock's documented schema subset excludes constraints in all three. US$0, zero requests. | Retain GPT-6.2 Sol for namesakes qualification and GPT-6.1 Sol for long continuation. Reopen only with an authorized route whose exact constraint support can be established. |
| Storybook, persona | Fresh matched warmth and three-turn Friday group: Ergo 3/4 versus Luna 4/4. Ergo turned a tentative interpretation into a childhood observation. Mean 3.320 s versus 1.744 s, US$0.01206181 versus US$0.000213935 subject cost. Ergo met per-turn cost and time limits. | Reject the tested arm and retain Luna. Remaining turns, independent panel, consumer and patch did not advance. Reopen on a change plausibly addressing source uncertainty. |
| Storybook, complete extraction/linking | Fresh LC-026 pair: Ergo/Opus structure .83045/.96356, linkage .83046/.87121, and blind semantic score .92 each. Both miss the linkage gate. Ergo assigned a birth year in an undated transcript and upgraded a tentative attribution. 54.795 s and US$0.0745285 billed versus 61.464 s and US$0.1932 usage-estimated. | Reject this single-call arm. Retain Opus 4.7 as research comparator and Dossier for production. Reopen on a change plausibly improving source-grounded dates, uncertainty and linking. |
| CineForge, ScriptBible | Deferred from revised selection. Strict native schema includes unsupported numerical bounds. | Retain Gemini 3.5 Flash-Lite. Reopen with a compatible route or separately selected adapter study. |

Storybook access qualified and returned responses reporting Amazon Bedrock
and the exact model alias. The full global endpoint was selected with
fallback disabled. Extractor strict structured output returned a conforming
response on the exact schema. An immediate generation-detail read returned
404. The owner recovered billing and provider evidence from saved original
HTTP 200 responses without repeating inference. Reservation included the
observed implicit cache writes. Tested fixed reasoning used up to 8,192
output tokens for persona and 65,536 for extraction. There was no effort
comparison. Case count supports the stated stop gates, with wider reliability
and production integration unmeasured.

US$0.41241991 accounted of US$14.00 and US$0 unresolved. The total comprises
US$0.09196579 OpenRouter billed and US$0.32045412 direct-provider usage
estimates. Persona US$0.07999341 and extraction US$0.33242650 include
comparators, judges and applicable probes. Both owner worktrees are
retained uncommitted with reproducible evidence. Storybook's worktree is
`~/.codex/worktrees/ergo-openrouter-20261203/storybook`, branch
`codex/ergo-openrouter-20261203-storybook`, verified remote base
`66aa5352eddaad867e71df904444db1b0f0da0c4`. Temporary OpenRouter credential
and dependency links were removed and absence verified. Dossier custody
and base appear in the preceding owner record. Owner validation included
six focused Storybook tests, registry parsing, 25 protected generation
receipt hash and size checks, and diff checks on both worktrees.
[Storybook persona](https://github.com/copperdogma/storybook/blob/4428612a67c28291ac6297b1eb7cb5573c3d0fea/docs/evals/attempts/206-ergo-1-0-openrouter-persona.md),
[Storybook extraction](https://github.com/copperdogma/storybook/blob/4428612a67c28291ac6297b1eb7cb5573c3d0fea/docs/evals/attempts/207-ergo-1-0-openrouter-complete-extraction.md),
[Dossier preflight](https://github.com/copperdogma/dossier/blob/982ca59e4ec9102b2ec89ee77ea16f30d6dc4f0a/docs/evals/attempts/050-scout123-ergo-openrouter-20261203.md).
