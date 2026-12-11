# Scout 128 — GPT-6.3 Astra thinking-level evaluation

2026-12-11, America/Edmonton. Stage 1 complete, selection pending. Cam asked
to test the new Astra release at several thinking levels. The five proposals
are matched comparative screens. Production replacement requires independent
confirmation and the actual consumer for the winning role.

## API and eligibility

OpenAI [announced the release](https://openai.com/index/introducing-gpt-6-3-astra/)
and [lists](https://developers.openai.com/api/docs/models/gpt-6.3-astra) native
`gpt-6.3-astra` (canonical evaluation identity `openai/gpt-6.3-astra`).
Access: unverified. No exact prior attempt in the evaluated-model ledger.
The closest control evidence is [Scout 116 Astra 6.2](scout-116-gpt62-astra-evaluation-routing.md#selected-execution--2026-11-17).
Doc Web subsequently replaced its normal literal-table reader with [Sol 6.2](scout-117-gpt62-sol-evaluation-routing.md#full-replacement-landed--2026-11-17).

Use native Standard `/v1/responses`, foreground, `store:false`, with explicit
`reasoning.effort`: low, medium, high, xhigh, max. OpenAI documents standard
reasoning mode. A model-specific omitted-effort default is unnecessary for
these explicit arms. The API supports text, image and audio input, text output,
function calls, strict structured outputs and a separate video-understanding
tool. Persistent reasoning is a separate workflow without a fixed-effort
parameter. Budget comparisons use fixed effort and no hosted tools.
[Migration and capabilities](https://developers.openai.com/api/docs/guides/latest-model).

Standard short-context prices per million tokens are $8 input, $0.40 cached
input, $10 for a 30-minute cache write and $40 output. Above 272K input the
entire request changes tier. [Reasoning tokens](https://developers.openai.com/api/docs/guides/reasoning)
consume the total output allowance and are billed as output. Count prompt
and image tokens before admitting calls. Favor unchanged source bytes and
identical candidate total output allowances across effort arms.

Use maintained owner-authored synthetic, CC0 or explicitly approved public
fixtures only. Independently verify control/judge provider eligibility. API
inputs are excluded from training by default, and standard abuse-monitoring
logs may contain inputs and outputs for up to 30 days, subject to exceptions.
ZDR is available for eligible account configurations and features. Owner
ZDR status is unverified. If an owner requires ZDR, verify before dispatch.
[OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data).

## Numbered selection

1. **Dossier · standalone-semantic-value · US$16.** Start high, then run
   medium on the same two authored namesake snapshots and the synthetic
   Story 184 v4 `long-history-two-families/follow-1` while informative.
   Pair with the frozen Astra namesake reference and Sol 6.1 continuation
   reference. High tests corrected facts, similarly named people and uncertainty
   because Astra 6.2 reached parity there. Medium tests avoidable extra time and
   cost. Strict compiled graph and blind owner source review are required.
   Stop an arm on a material unsupported fact, lost correction or attributable
   identity error. Require a real source-quality gain or parity with at least
   20% lower cost and no latency regression. A screen can prioritize the
   shared direct graph profile, including its longer histories. Full cohort,
   independent synthetic histories and Storybook consumer parity are needed
   for adoption. Ember's independent capacity-blocked qualification remains
   separate.

2. **Storybook · C1/C2 complete interview extraction and linking · US$24.**
   Start high on LC026 and LC001, compare medium on those same owner-authored
   cases and include fresh Opus 4.7 research-reference controls. The earlier
   Astra kept useful detail but missed structure/linkage. Run one xhigh arm on
   LC026 only if high comes close, valid answers expose a specific recoverable
   linkage defect, and the measured economics leave headroom. Require
   structure and semantics at least .90, LC026 linkage F1 at least .90, and
   grounded attribution and uncertainty without a material source error.
   Stop an arm on a decisive quality failure. A win scopes a possible
   single-call replacement for extraction/linking. Production currently uses
   Dossier. Independent entity truth and connected C2-only consumer proof
   are required for a whole-path replacement.

3. **Doc Web · literal-table-fidelity and handwritten-notes-transcription ·
   US$26 in independent pools ($14 tables, $12 handwriting).** Tables:
   medium vs low on the authored Bakery and ambiguity cases, then the winning
   setting on native digital13 if useful. Compare fresh Sol 6.2 on the
   normal source-reader role; resolve the landed main recipe even if the
   local checkout differs. The cheap arm tests whether precise reading still
   preserves required holds. Require every clear character and cell structure,
   justified holds and zero harmful changes. Require a tangible cost or time
   benefit at parity to continue. Handwriting: high vs medium on difficult
   public LOC Barney against Hydrogen and the maintained Gemini rescue;
   advance the informative setting to Alverson only with a useful fidelity
   result. Require .99 literal fidelity and operational value. Distinct
   replacement boundaries are the source-only table reader and handwriting
   OCR. Independent exact PDF/HTML export and negative hold or handwriting
   consumer proof are required to promote either. Original assisted detector
   crop stays deferred until the original input can be admitted to the native
   route unchanged: 6.2 rejected Image011 before answering and 6.3 docs do
   not establish original-payload admission. Genuine OCR caption and final
   pixel-preservation tests are required for that role.

4. **Board Game Ingester · asset orientation and scanner contours · US$28
   in independent pools ($8 orientation, $20 contours).** Start low on the
   frozen CC0/authored sideways-lettering and mandatory-hold cases against
   the maintained Gemini Decision 1 and Sol references. Compare medium on
   those same cases to test whether the hard anchor needs extra reasoning.
   Stop each arm on its first wrong automatic rotation. Seek a hard-case
   gain or 30% lower paired latency at parity. For contours start high vs
   medium on the fragile authored scanner scene, with matched Sol. The
   previous Astra came within 16 missing material pixels. Require zero
   material loss and zero definite-background leakage, including correct
   holes/contact/topology. Advance the promising setting to one more authored
   scene. Any win scopes only its own operation. Independent copied-consumer
   materialization, inverse/native-pixel and export checks are required for
   adoption.

5. **CineForge · video-understanding ordered frames · US$16.** Start high and
   compare medium on the same authored positive growth and negative stillness
   five-JPEG cases with fresh Sol 6.1 and Luna controls and blind fixed source
   review. High tests the visible change missed in earlier screens. Medium
   tests throughput. Run xhigh on the growth discriminator only if high is
   close, misses a specific corroborated motion detail and has economic
   headroom. Stop a failing arm for a material unsupported source claim or
   decisive gate miss. Require strict 13-key shape, structure at least .70,
   rubric and combined score at least .80, and report 15 s and $0.02
   operational targets. Advance one useful setting through the remaining four
   cases. This can change the benchmark reference. A shipped analyzer and
   native audio/video tool qualification are separate decisions.

Predeclare prompts, case order, schemas, reviewers and fixed settings before
calls. Both planned settings are informative on the same first cases even if
one arm fails. Higher settings beyond the stated xhigh triggers have no
specific evidence-backed decision. Max and Persistent are outside the scope.
Use fresh matched controls and account separately for subject usage and all
judging/retry overhead. No new worktree or provider call was made in Stage 1.

## Reservation limits

Reserve conservatively at $10/M input and $40/M total output on candidate
calls, independently across owner pools. Slots include bounded recovery.
Admit controls and fixed reviews only below the residual amount. Confirm
actual rendered counts, control and judge reservation, and exact tariff in
the owner preflight. Reuse saved responses for recoverable judge/adapter
issues. Stop a pool before exceeding its cap, including uncertain charges.

| Pool | Maximum candidate slots and token bounds | Candidate reserve | Residual for control/review |
|---|---|---:|---:|
| Dossier | 5 at 16K/8,192 and 3 at 110K/32,768 | $9.68 | $6.32 |
| Storybook | 6 at 26K/65,536 | $17.29 | $6.71 |
| Doc Web tables | 7 at 26K/32,768 | $11.00 | $3.00 |
| Doc Web handwriting | 4 at 106K/32,768 | $9.49 | $2.51 |
| BGI orientation | 8 at 26K/8,192 | $4.71 | $3.29 |
| BGI contours | 4 at 106K/65,536 | $14.73 | $5.27 |
| CineForge | 10 at 20K/16,384 | $8.56 | $7.44 |

Campaign maximum **US$110**. Priority subset **1, 2, and 5** is US$56
and compares the value of extra thinking on graph construction, entity
linking and temporal interpretation.

## Other dispositions

| Registered owner | Disposition |
|---|---|
| Echo Forge | Defer. The maintained text outline has a cheap consumer-qualified path. Applying Astra's rates to earlier matched outline token counts is about $0.065 before reasoning against the $0.01 target. Operative intent already has a qualified low-cost classifier. There is no maintained matched audio-understanding benchmark and connected candidate consumer. |
| Robo Rally | Do not evaluate. The deterministic engine owns game truth and executes in milliseconds. The historical frontier contract probe supplies no viable runtime economics or current decision for another paid screen. |
| Ultima IV Web | Defer. Static frame interpretation does not measure earned gameplay. An eligible current player-policy cohort and outcome-based evaluation are missing. |
| ai-finance | Defer. Synthetic access/security coverage exists. Private reconciliation and household records have no eligible maintained decision-quality benchmark on this route. |
| VLC Thumbs | Do not evaluate. Resolved the stale nested registry path to the standalone checkout. Native decoding and preview caching have no model-owned stage. |

Conductor's catalog collector has no maintained labeled runtime replacement
benchmark. Within the selected owners, Storybook persona/photo pricing and
latency gates leave little headroom on current evidence. Its batch ASR
consumer requires verbatim word timings and speaker labels, which the new
general audio understanding listing does not establish. Doc Web page safety
and consistency are separate decisions with unresolved consumer qualification.
BGI complete Builder-package fixtures remain private or uncleared. Dossier's
scalar identity policy is a separate low-cost decision. CineForge full text
workspace and native video need a separately eligible end-to-end oracle
and consumer.

## Selected execution — 2026-12-11

Cam replied `yes`, selecting 1–5 under the US$110 inclusive cap. This is a
screening campaign. Each owner runs with independent per-lane reservations
and counts unresolved exposure against its own ceiling. All five isolated
worktrees were attached to the chat. Their branch is
`codex/gpt63-astra-20261211`; the primary checkouts were left in place.

| Owner | Worktree beneath `/Users/cam/.codex/worktrees/gpt63-astra-20261211/` | Verified origin base |
|---|---|---|
| Dossier | `dossier` | `3c7ea0e08c765e1c44bc4552e87e65f05ac86422` |
| Storybook | `storybook` | `e3df22eed6b8facaff1cae6e3aa1a0bac214619e` |
| Doc Web | `doc-web` | `ddb8ea4f380d45a4318439c69217a3f0ef317f12` |
| Board Game Ingester | `boardgame-ingester` | `436587458fd3c1d4edd2a8becdcf56f8ada936dd` |
| CineForge | `cine-forge` | `85dc873c53c0bc247d46ad00b47cfb85eaf1ca4b` |

### Matched owner results

| Owner and replacement boundary | Effort comparison and practical result | Decision |
|---|---|---|
| Dossier shared direct SemanticGraph, namesake snapshots | On two paired snapshots, high, medium and fresh GPT-6 Astra each preserved 6/6 meanings and all emitted rows were accepted. High/medium cost $0.167376/$0.150016 and took 25.807/20.711 s, versus $0.257820 and 36.677 s. | Medium is the best tested Astra setting for these snapshots. Preserve the bounded win over the historical control and keep the current shared role. Namesakes do not have a distinct runtime slot and the recent GLM research lead was not a matched control. |
| Dossier shared direct SemanticGraph, two-family history | Each arm preserved 5/5 meanings, with all high/medium/Sol rows accepted (21/21, 19/19, 19/19). High/medium cost $0.692712/$0.676912 and took 36.002/22.963 s, versus Sol 6.1 at $0.179738 and 45.484 s. | Retain Sol 6.1. Medium is about twice as fast as Sol on this history and costs 3.77 times as much. Full-cohort and live consumer qualification were unselected. |
| Storybook complete extraction/linking | Fresh LC026 Astra high/medium structure .745/.779, semantics .920/.950, linkage F1 .592/.667 vs Opus .950/.850/.887. High/medium cost $0.473354/$0.413634 and elapsed 124.244/107.664 s, vs Opus $0.175400/55.334 s. On LC001 structure .590/.496 vs Opus .652, with .920 semantics each. | Keep Dossier as the production path and Opus as the research reference. Astra retained some reference content and correct surname uncertainty, but neither setting met the quality gates. xhigh did not trigger. |
| Doc Web source-only literal table reader | On two fresh cases, Astra medium and low and Sol 6.2 medium each matched 29/29 clear cells and both required holds. Astra medium/low each cost $0.117468 vs Sol $0.030487. Paired client elapsed was 8.237/10.085 s vs 8.575 s. Both Astra efforts reported zero reasoning tokens on this panel. | Retain Sol 6.2. The two tested Astra settings offer insufficient operational gain. Native13, independent export and the original assisted crop are unmeasured. |
| Doc Web reviewed handwriting | On Barney, Astra high .978693 and medium .967207 vs Hydrogen .988481 and Flash .986705. Astra high/medium $0.064974/$0.031374, 18.218/9.474 s, 920/90 reasoning tokens. Both Astra efforts miss the .99 owner gate. | Retain reviewed Hydrogen and the Flash reference. Alverson remains unmeasured. |
| Board Game Ingester rotation | On the fresh required hold, Astra low and medium accepted the source at 0° automatically. Sol and the exact dated routed Gemini Decision 1 held. Astra low/medium $0.004672/$0.005312, 3.174/5.201 s, 0/14 reasoning tokens. | Keep the reviewed orientation workflow. Both tested settings failed abstention. Other lettering cases remain unmeasured. |
| Board Game Ingester contours | On one fresh authored scan, Astra high lost 64 material pixels and leaked 0. Medium lost 32 and leaked 8. Sol lost 1,768 and leaked 713. Astra high/medium $0.0478/$0.0394, 11.317/7.848 s, 241/27 reasoning tokens. | Retain the reviewed contour workflow. High and medium both improve source retention on this case and both miss the exact-pixel gate. Edge/contact follow-up remains unmeasured. |
| CineForge ordered-frame reference | On the one matched growth case, Astra high/medium combined .56950/.67065 vs Sol .73785 and Luna .73500. Astra high/medium $0.042914/$0.040274, 7.326/5.088 s, 35/0 reasoning tokens. The source review confirms high's unsupported camera movement. A judge inconsistency on Luna limits fine ranking. | Retain Sol and Luna references. Both Astra arms missed the quality and $0.02 cost gates. The xhigh trigger did not fire. Stillness and four reserve cases remain unmeasured. |

[Dossier attempt and commands](https://github.com/copperdogma/dossier/blob/ba6cc2f5670ba70b61f45dd6d15a8ad08de93bd0/docs/evals/attempts/scout128-gpt63-astra-20261211.md) ·
[Storybook attempt and commands](https://github.com/copperdogma/storybook/blob/09aed6586a97431d79ad0eba36112749f83e6637/docs/evals/attempts/210-gpt63-astra-thinking-level-extraction.md) ·
[Doc Web attempt and commands](https://github.com/copperdogma/doc-web/blob/e14d1178da661f14235d2af6621630e591ffb936/docs/evals/attempts/103-gpt63-astra-source-fidelity.md) ·
[Board Game Ingester attempt and commands](https://github.com/copperdogma/boardgame-ingester/blob/e594fb458db9bcf2423079bbe453a09f835a549c/docs/evals/attempts/20261211-scout128-astra.md) ·
[CineForge attempt and commands](https://github.com/copperdogma/cine-forge/blob/f1a5b5a1752d85ce216221be1d75253876017c41/docs/evals/attempts/066-astra63-ordered-frame-screen.md).


### Accounting and custody

| Owner | Generations | Usage-rated spend | Cap |
|---|---:|---:|---:|
| Dossier | 18 | $4.219814 | $16 |
| Storybook | 24 | $2.324835 | $24 |
| Doc Web | 10 | $0.422359750 | $26 |
| Board Game Ingester | 7 | $0.108965600 | $28 |
| CineForge | 8 | $0.170726925 | $16 |
| **Total** | **67** | **$7.246701275** | **$110** |

Astra subjects $4.005128, comparators $0.829464275 and blind reviews
$2.412109. Zero unresolved charge exposure and zero additional inference
retries. Exact Astra native terminal responses established initial
callability for all five owners, with matched low/medium or high/medium per
task. Broad reliability, xhigh, max, Persistent, and product adoption remain
unqualified. Doc Web reconciled a schema echo parser discrepancy from saved
complete responses offline. BGI used its existing exact Google control
through a pinned previously used route after native Google auth was rejected.
Its temporary OpenRouter key was removed and absence verified. The other
owners used their existing credentials. All five owner worktrees are retained for reproduction and protected raw
receipts. The owner links point to the checked-in evidence revisions.

Keep all current production choices. The Dossier namesake result is worth
retaining as a medium-effort comparison reference. A replacement for its
shared graph role needs independent histories and a benchmark against the
strongest eligible economical control, with a concrete reason to pay the
long-history premium. BGI's contour gain warrants attention when a candidate
can meet the existing source preservation gate. The other evaluated roles
have no current promotion lead. Use the existing owner evidence before
proposing further paid calls.
