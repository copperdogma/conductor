# Scout 129 — DeepSeek V4.1 Flash 1214

2026-12-14 · Cam selected all five owners. US$39 maximum across independent
owner budgets including probes, controls, reviewers and recovery. No shared
activation or deployment. Cam authorized commits and pushes after the parity audit.

[Final qualification and accounting](#qualification-verdict) supersede the [five-owner screen](#authorized-temporary-training-setting) for Dossier.

## Selected plan

The [release](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
improves agent benchmarks. Investigate whether reasoning and visual
interpretation improve enough for actual owner tasks. The
[October attempt](scout-097-deepseek-v41-flash-1017-evaluation-routing.md)
had usage anomalies. Check hidden plus visible output against completion
counts and quarantine inconsistent usage separately from source-quality errors.

[OpenRouter catalog](https://openrouter.ai/api/v1/models) lists
`deepseek/deepseek-v4.1-flash-1214` as
`deepseek/deepseek-v4.1-flash-20261214`. Pin Cloudflare Chat Completions,
ZDR, no fallback. Text and image inputs, text output, tools and advertised
structured output. Verify each required contract. The four listed efforts
are none, low, high (default) and max. Include reasoning in output and cost.
No direct moving alias or undated router model. Only owner-cleared synthetic
and public material, including all controls and reviewers.

**Price uncertainty.** Two public clients disagreed on the
[endpoint tariff](https://openrouter.ai/api/v1/models/deepseek/deepseek-v4.1-flash-1214/endpoints).
Stage 1 and a repeat curl lookup returned $0.075/$0.30 per million cold input/output.
Python urllib returned $0.15/$0.60 on the same URL and [ZDR registry](https://openrouter.ai/api/v1/endpoints/zdr).
Cause unknown. Use [provider price limits](https://openrouter.ai/docs/guides/routing/provider-selection)
and conservative serial reservations, settle from receipts and keep unresolved
exposure charged against the owner limit. Never extrapolate savings from the cheaper listing.

| # and owner cap | Task and comparison | Starting effort and progression |
|---|---|---|
| 1 Dossier $10 | Standalone graph versus Sol 6.2 namesakes and Sol 6.1 continuation | High. Low if reasoning drives latency at parity, max for one recoverable attribution/correction miss with headroom. Preserve all meanings and uncertainty. Seek better quality or 20% savings without slowdown. Screen only. |
| 2 Doc Web $8 | Handwriting against Hydrogen and Gemini 3.8 Flash | High. Require .99 literal fidelity, independent pages and real image/PDF export. |
| 2 | Literal tables against Sol 6.2 | Low. Exact 26K admission, all cells and holds, high only on a recoverable ambiguity miss. Independent table and export before replacement. |
| 2 | Assisted crop against Gemini 3 Flash Preview | High. Preserve original pixels, lettering, signature and seals through cleanup. Screen only. |
| 3 Board Game Ingester $4 | Reviewed orientation against Gemini Decision 1 and Sol | Low. High only on recoverable hard rotation with hold control. Require every hold and correct rotations, improvement or 30% faster at parity. Expand to 18 plus independent confirmation and exports. |
| 3 | Contours against Sol | High. Zero lost material and background leakage, preserve topology, six scenes plus confirmation and real export for promotion. |
| 4 Storybook $7 | C1/C2 extraction against Opus 4.7 | High. LC026 then LC001. Require .90 structure, semantics and linkage with no invented connections. Screen only. |
| 4 | Persona against Luna | None. All rubric gates, 5 s and $.01 per turn. Friday continuity, independent group and streaming proof. |
| 4 | Photo against Gemini 2.5 Flash-Lite | None. FS001 all nine fields, 5 s and $.001 per image. FS006, independent image and upload consumer. Low only on recoverable grounded photo or persona miss with headroom. |
| 5 CineForge $10 | Ordered frames against Sol 6.1 and Luna | High. Growth then six-case panel and independent confirmation if useful. Structure .70, rubric and combined .80, 15 s and $.02. Low only after slow quality pass. Benchmark only. |
| 5 | ScriptBible against Gemini 3.5 Flash-Lite | Low. Open Frequency, correct partition and .90 overall within 30 s and $.01. High only for recoverable structure. Screen only. |

Keep production incumbents unless qualified through the actual consumer.
Prepare replacement and retirement for review only when fully proven.
Defer Echo Forge (cheap qualified outline and intent), Ultima IV Web
(no matched player cohort) and ai-finance (no eligible decision corpus).
Exclude Robo Rally and VLC Thumbs, whose maintained paths are deterministic.

## Owner worktrees

All five use branch `codex/deepseek1214` in their own repositories under
`/Users/cam/.codex/worktrees/deepseek1214/`. Base commits matched remote main
before isolation. Retain for uncommitted evidence and review.

| Owner directory | Base |
|---|---|
| boardgame-ingester | `e594fb458db9bcf2423079bbe453a09f835a549c` |
| cine-forge | `f1a5b5a1752d85ce216221be1d75253876017c41` |
| doc-web | `e14d1178da661f14235d2af6621630e591ffb936` |
| dossier | `ba6cc2f5670ba70b61f45dd6d15a8ad08de93bd0` |
| storybook | `09aed6586a97431d79ad0eba36112749f83e6637` |

## Owner outcomes

Each row uses the original frozen opening case when a comparison was possible.
Efforts below are requested. Provider receipts do not attest the level itself.
The [failed-attempt tariff](https://openrouter.ai/pricing) releases confirmed
upstream 429s with no ancillary work. Preserve their delays and cooldowns
in reliability evidence. Successful generation times below exclude those delays.
A [reasoning breakdown](https://openrouter.ai/docs/guides/best-practices/reasoning-tokens)
cannot legitimately exceed completion tokens. Preserve such results only as diagnostics.

| Owner and evidence | Decision on the selected scope |
|---|---|
| [Doc Web 104](https://github.com/copperdogma/doc-web/blob/9ec6a677bb78f566d998bb8f6e3563da6ca9014e/docs/evals/attempts/104-deepseek1214-source-fidelity.md) | Retain Hydrogen/Flash for handwriting and Gemini 3 Flash Preview for assisted crops. Barney and Image011 high each had two upstream 429s including recovery after ≥95 s. No answers. Retain Sol 6.2 on tables. No exact original multimodal pre-count against 26K, hence zero dispatches. No review or export qualification. $0/$8. |
| [CineForge 067](https://github.com/copperdogma/cine-forge/blob/d81c50a67146bfab08ae74cd3778af62a506a6dc/docs/evals/attempts/067-deepseek1214-cineforge.md) | Retain Sol/Luna ordered-frame references and Gemini 3.5 Flash-Lite for ScriptBible. High growth and low Open Frequency each had two upstream 429s including recovery after >75 s. Quality, actual inference time, costs per success and schema compliance unmeasured. $0/$10. |
| [Board Game Ingester](https://github.com/copperdogma/boardgame-ingester/blob/eb1f296f7c8230f4be62bcf2b6edef3c98abf92d/docs/evals/attempts/20261214-scout129-deepseek.md) | Reject high contour replacement. On source-001 DeepSeek lost 6,446 material pixels and leaked 1,255 background pixels vs Sol low 1,527 and 713. $0.00142275 / 35.903 s vs $0.0094935 / 10.199 s. Neither meets the zero-error gate. Keep reviewed Sol. Low orientation gave a correct hold on img-014 ($0.00007455 / 4.304 s) but 170 reasoning exceeded 163 completion tokens, confirmed independently in generation metadata. Keep Gemini Decision 1 (correct hold, $0.0001401 / 0.927 s). Two 429s across the two lanes, one before valid contours and one on orientation recovery. $0.0111309/$4. |
| [Storybook 211](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/attempts/211-ds1214-scout129.md) | Keep Luna. Warmth passed on both arms, but none took 5.070 s at $0.000198825 vs 1.744 s at $0.000326175. One observation exceeded 5 s. No Friday, confirmation or streaming comparison. Photo none and extraction high each had two shared-pool 429s and no answers. Retain Flash-Lite and Dossier-backed extraction with Opus reference. Five total 429s including initial persona. $0.012253/$7 including $0.011728 blind review. |
| [Dossier](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/attempts/scout129-deepseek1214.md) | Retain Sol. Namesake high had three upstream 429s, including a spaced retry after the long request succeeded. The two-family high graph compiled and blind Opus accepted 5/5 meanings and 19/19 rows. Generation took 143.502 s (159.628 s including receipt), reported $0.010377525. Native 15,655 completion less 15,282 reasoning implies 373 visible tokens vs 2,414 by the [published tokenizer](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/artifacts/scout129-deepseek1214/token-audit.json). Diagnostic only. Fresh Sol 6.1 failed twice with HTTP 500. The [Dec 11 comparison](scout-128-gpt63-astra-thinking-levels.md) on the matching request gave 5/5, 19/19, $0.179738 and 45.484 s, historical only. $0.585922525/$10 including $0.575545 review, plus $0.762470 held. |

## Decision and reconciliation

**Retain all five owners' current choices.** Cloudflare delivered 4 of 22
candidate requests across different contracts. Eighteen upstream rejections
and two inconsistent accounting records leave only two decision-grade
answers. This describes a bounded launch-day sample with retries, not a
population success rate. No within-task effort comparisons ran. No valid
recoverable semantic miss qualified for a higher effort. The slow persona
was already at none. The long graph's invalid breakdown prevents establishing
the reasoning-share trigger. Other levels, pipeline deletion, independent
promotion and consumer changes remain unmeasured.

| US dollars | Candidate | Controls | Blind review | Known | Additional held |
|---|---:|---:|---:|---:|---:|
| Five owners | 0.012073650 | 0.009959775 | 0.587273 | 0.609306425 | 0.762470 |

Maximum current exposure $1.371776425 of $39. The hold covers two unresolved
Sol attempts without usage. It is not confirmed spend. Candidate charges
include the successful persona and contour recoveries and both quarantined
answers. No separate fee for the upstream errors. Supporting records are
[Dossier](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/artifacts/scout129-deepseek1214/summary.json),
[Storybook](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/artifacts/ds1214-20261214/settlement.json),
[BGI](https://github.com/copperdogma/boardgame-ingester/blob/eb1f296f7c8230f4be62bcf2b6edef3c98abf92d/benchmarks/results/scout129-deepseek/replay.json),
[Doc Web](https://github.com/copperdogma/doc-web/tree/9ec6a677bb78f566d998bb8f6e3563da6ca9014e/docs/evals/evidence/104-ds1214/)
and [CineForge](https://github.com/copperdogma/cine-forge/blob/d81c50a67146bfab08ae74cd3778af62a506a6dc/docs/evals/evidence/scout-129-deepseek1214/manifest.json).
Owner reports contain the commands, configuration and focused checks.

Temporary OpenRouter OPENROUTER_API_KEY entries in four ignored environments
were removed and verified absent. Dossier and Doc Web used existing owner
resolvers after early removal. CineForge used owner-managed access throughout.
BGI setup briefly changed shared Conda Pillow to 12.3.0. Restored and verified
10.4.0 before evaluation. No default, commit or deployment changes.

Reopen blocked tasks with demonstrated capacity and sound usage receipts,
or separately authorize DeepSeek upstream through OpenRouter on this exact
checkpoint. The latter lacks verified ZDR. Allow only independently eligible
synthetic/public inputs with possible retention or training disclosed and
the same cumulative caps. Keep table admission blocked until an exact
multimodal counter is available. Do not rerun the valid contour and persona
losses under a capacity exception.

## DeepSeek upstream follow-through

On 2026-12-14 Cam selected the blocked and accounting-quarantined tasks
on DeepSeek's own endpoint via OpenRouter. Keep the dated checkpoint and
the original owner contracts. Only explicitly eligible synthetic and public
fixtures may use this route, which lacks verified ZDR and may retain or
train on submissions. No changes to account preferences. Require
[provider-only routing](https://openrouter.ai/docs/guides/routing/provider-selection)
to `deepseek` with no fallback. The public [endpoint list](https://openrouter.ai/api/v1/models/deepseek/deepseek-v4.1-flash-1214/endpoints)
advertises the provider at up to $0.30/$1.20 per million input/output.
[Account-level data preferences](https://openrouter.ai/docs/guides/privacy/provider-logging)
can restrict actual availability. Verify via the owner's pinned request.

Reuse the same five worktrees and original evidence. Remaining individual
limits after reserving all previous costs and uncertainty are $8.651607475
Dossier, $8 Doc Web, $3.9888691 Board Game Ingester, $6.987747 Storybook
and $10 CineForge. Total additional limit $37.628223575. The valid contour
and persona decisions stand. Tables still require exact counting.

**Retain the existing models and account protections.** Seven requests across
five owners returned HTTP 404 before inference. OpenRouter excluded the one
allowed endpoint under its paid-model training policy
(`paid-model-training-violation-by-account`). No inference, fallback,
calibration, or new quality comparison occurred. Repeating the same request
or relaxing the output contract cannot resolve account eligibility.

| Owner | Pinned requests | Result and recommendation |
|---|---|---|
| [Dossier](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/attempts/scout129-upstream.md) | 1 namesake high | Shared restriction also prevents long continuation. Keep Sol. |
| [Doc Web](https://github.com/copperdogma/doc-web/blob/9ec6a677bb78f566d998bb8f6e3563da6ca9014e/docs/evals/attempts/105-deepseek1214-upstream.md) | 1 Barney high | Same endpoint blocks crop. Table pre-count still missing. Retain Gemini readers and Sol tables. |
| [Board Game Ingester](https://github.com/copperdogma/boardgame-ingester/blob/eb1f296f7c8230f4be62bcf2b6edef3c98abf92d/benchmarks/results/scout129-deepseek-upstream/ledger.json) | 1 low orientation | Retain reviewed Gemini Decision 1 and reviewed Sol contours. |
| [Storybook](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/attempts/212-ds1214-upstream.md) | 2 photo none and linking high | Keep Gemini Flash-Lite, Dossier extraction and Luna persona. |
| [CineForge](https://github.com/copperdogma/cine-forge/blob/d81c50a67146bfab08ae74cd3778af62a506a6dc/docs/evals/attempts/068-upstream1214-cineforge.md) | 2 frames high and ScriptBible low | Keep Sol and Luna references and Gemini 3.5 Flash-Lite. |

Additional expense and unresolved exposure $0. Cumulative known $0.609306425,
unresolved $0.762470, maximum $1.371776425. Original charges and decisions
stand. Temporary OpenRouter OPENROUTER_API_KEY entries removed and verified
absent again in Board Game Ingester and Storybook. The other three used
owner access. Retain all five original isolated worktrees for uncommitted
evidence. No account, shared runtime or deployment changes.

Close this attempt. Only reopen the DeepSeek upstream route with a newly
authorized owner-eligible path under the applicable privacy policy. Prioritize
Dossier's matched long-history comparison if sound accounting becomes available.

## Authorized temporary training setting

2026-12-14. Cam specifically authorized temporarily enabling paid endpoints
that train on request data, running the DeepSeek upstream evaluation, then
restoring and verifying the original off state. This affects the entire
OpenRouter account during that period, including concurrent traffic.
[Workspace policies cannot loosen account restrictions](https://learn.openrouter.ai/courses/guardrails/control-model-access).
The live personal account page showed paid training off. No other setting
to change. Prepare owner runners first and minimize the enabled period.
Same selection, eligible fixtures, effort triggers, independent owner caps
and exact DeepSeek upstream pin as the preceding attempt. Preserve all
prior ledgers. Do not repeat valid contour or persona losses.

Cloudflare recheck preparation stopped before inference. All five owners
prepared the originally blocked DeepSeek-only requests before the account
change. During approximately 14:45–14:49 UTC the paid-training switch was
enabled for collection, then saved off and confirmed off after reload.
Unrelated traffic during that period could have been affected. No other
setting changed. BGI and Storybook temporary OPENROUTER_API_KEY entries
were removed and verified absent. Other owners used existing access.
Provider-specific generation receipts established access even where an
authenticated catalog still omitted the newly enabled endpoint.

| Task | Fresh evidence on the DeepSeek endpoint | Decision |
|---|---|---|
| [BGI orientation](https://github.com/copperdogma/boardgame-ingester/blob/eb1f296f7c8230f4be62bcf2b6edef3c98abf92d/benchmarks/results/scout129-deepseek-approved/replay.json) | Low $0.00041370 / 3.643 s and high $0.00055650 / 4.410 s vs Gemini Decision 1 $0.00028020 / 2.113 s for two cases each. All held img-014 correctly and kept f24-04 sideways instead of rotating 90°. All four DeepSeek receipts reconciled. | Reject both efforts. Retain Gemini with human inspection. No 18-case or export expansion. |
| [Storybook photo](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/attempts/214-ds1214-reopen.md) | FS001 none 8/9 $0.0004506 / 3.512 s, low 9/9 $0.0008031 / 5.085 s, Flash-Lite 7/9 $0.0001854 / 1.776 s. All read the caption correctly. | Low improved field placement on one calibration case but exceeded 5 s by 85 ms. Retain Flash-Lite pending independent timely accuracy. |
| [Storybook complete extraction](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/artifacts/ds1214-reopen-20261214/settlement.json) | LC026 high structure .911, meaning .92, links .844 vs Opus 4.7 .972/.92/.94. $0.00583635 / 23.198 s vs $0.199075 / 63.995 s. LC001 structure .624 vs .622 with .92 meaning both. $0.00333915 / 14.665 s vs $0.10812 / 37.101 s. | Retain Dossier. LC026 below .90 linkage and LC001 below .90 structure. Unsupported relationships preclude replacement despite lower cost. |
| [CineForge frames](https://github.com/copperdogma/cine-forge/blob/d81c50a67146bfab08ae74cd3778af62a506a6dc/docs/evals/attempts/069-admitted1214-cineforge.md) | One ordered five-frame case. High .55515 combined, $0.0011484 / 5.956 s vs Sol .76110, $0.0099635 / 8.563 s and Luna .64625, $0.000559175 / 3.323 s. Invented camera movement and missed teal. | Reject high. Retain Sol and Luna references. All below .80. No slow quality pass to trigger low. |
| [CineForge ScriptBible](https://github.com/copperdogma/cine-forge/blob/d81c50a67146bfab08ae74cd3778af62a506a6dc/docs/evals/evidence/scout-129-admitted1214/opening/source-review.json) | One screenplay. Low .80995 combined vs Gemini .75995. $0.0029544 / 19.031 s vs $0.0028401 / 4.032 s. Correct scene partition vs a duplicate morning scene. Two false lexical flags depress the candidate. Removing them gives estimated .93665, outside official scoring. | Retain Gemini 3.5 Flash-Lite. Useful quality signal with 4.72× the time. Neither met .90 on the frozen test. No source-backed partition error to trigger high. Independent screenplay and real ingest still required. |
| [Doc Web handwriting](https://github.com/copperdogma/doc-web/blob/9ec6a677bb78f566d998bb8f6e3563da6ca9014e/docs/evals/evidence/107-ds1214-upstream/ocr-barney-ds.score.json) | Barney high .914901 / $0.00691995 / 39.113 s vs Hydrogen .987396 / $0.03138450 / 18.698 s and Flash 3.8 .981322 / $0.01022925 / 17.753 s. | Reject high. All below .99, retain reviewed Gemini workflow. Tables remain unmeasured without the exact 26K admission counter. |
| [Doc Web assisted crop](https://github.com/copperdogma/doc-web/blob/9ec6a677bb78f566d998bb8f6e3563da6ca9014e/docs/evals/evidence/107-ds1214-upstream/scout129-ds1214-crop-p12-candidate-pixels.json) | Image011 high 4 boxes vs 2 expected, .4865 geometry, lost 5,399 logo, 139 seal and 740 signature endpoint pixels. DeepSeek detector $0.00598185 / 38.901 s plus shared caption $0.014142 / 20.291 s. Both Flash Preview detector responses ($0.02412050 each, 34.954 and 31.387 s) failed the downstream parser. | Reject high on absolute loss. No fresh final control pixels or comparative win. Keep reviewed Gemini path and flag the ambiguous-array handling separately. |
| [Dossier namesakes](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/attempts/scout129-window.md) | Two synthetic chapters, 6/6 required meanings each. High 21/21 rows, $0.007277934 / 44.940 s for completed calls plus $0.005090196 / 39.293 s for the truncated chapter. Low 21/21, $0.006147246 / 36.523 s vs fresh Sol 6.2 medium 22/22, $0.049744 / 33.474 s. | Retain Sol for the role. Low is cheaper but slower across the two chapters. Neither level justified a max correction arm. |
| [Dossier long history](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/artifacts/scout129-deepseek1214-window/summary.json) | One matched continuation, each arm met 5/5 obligations. High 19/19 rows $0.017665746 / ~43.849 s. Low 18/18 $0.015822546 / 34.820 s. Sol 6.1 medium 19/19 $0.177438 / 42.221 s. One low attribution graded reasonable. | Low leads the screen at 91.1% lower cost and 17.5% faster generation. With receipt collection 42.610 vs 42.474 s, essentially tied. Retain production Sol pending independent histories, eligible routing and Storybook consumer proof. |

The three low calibration requests used a second short paid-training window
approximately 14:54–14:56 UTC. The switch was saved off again and verified
off after reload before final review. Both windows were account-wide.
Dossier high used 8,192 tokens for chapter one and 32,768 for long history.
Chapter two ran out at 8,192 reasoning tokens with no visible answer and
recovered with 32,768. Low used the matching completed limits and the same
three fresh controls. Source review accepted 11/11 obligations on each arm.
The 39, 40 and 41 accepted rows on low, high and Sol respectively describe
their own emitted facts. These counts alone do not measure completeness.
Effort values are requested, with usage observed. No independent test set
or mixed-model production routing has been qualified.

For perspective, at the observed 78,127 input and 8,219 total output tokens
the long low case without cache discounts would cost $0.01665045 at the
observed base tariff and $0.03330090 at peak. The latter is still 81.2%
below the measured Sol generation. These are task estimates, not savings
for the whole consumer. Only synthetic material was approved for this role.

### Final accounting and recommendation

| US dollars | DeepSeek | Controls and caption | Review | Known | Unsettled |
|---|---:|---:|---:|---:|---:|
| Dossier windows | .052003668 | .227182 | 2.106015 | 2.385200668 | 0 |
| [Doc Web 107](https://github.com/copperdogma/doc-web/blob/9ec6a677bb78f566d998bb8f6e3563da6ca9014e/docs/evals/attempts/107-deepseek1214-result.md) | .0129018 | .10399675 | 0 | .11689855 | 0 |
| BGI | .0009702 | .0002802 | 0 | .0012504 | 0 |
| Storybook | .0104292 | .3073804 | .111681 | .4294906 | 0 |
| CineForge | .0041028 | .013362775 | .116425 | .133890575 | 0 |
| Added | .080407668 | .652202125 | 2.334121 | 3.066730793 | 0 |
| All attempts | .092481318 | .662161900 | 2.921394 | 3.676037218 | .762470 |

Amounts include receipt-priced and usage-rated costs. Count the Dossier
truncation and both Doc Web control attempts once each. Exclude Doc Web's
uncharged $0.001032144 credit provision. Maximum exposure $4.438507218
of $39 including prior failed Sol reservations. No owner exceeded its cap.
All five original worktrees remain uncommitted for evidence review. Owner
reports contain reproduction commands and focused verification. No default,
deployment, commit or persistent account change.

**Keep current production models.** Qualify Dossier low first if a durable
eligible route becomes available. Test independent long histories against
Sol, retain short-history coverage and validate the real Storybook consumer
before adoption. The second lead is CineForge scene partitioning. Correct
the source checks independently and test a new screenplay before any
replacement decision. No other result supports expansion.

## Dossier qualification proposal

2026-12-14 · Preparation requested. Execution and a new temporary routing
window await selection. The screen ledgers remain closed. No new provider
calls or owner changes during preparation.

**Decision.** Can low-effort DeepSeek replace Dossier's shared primary
SemanticGraph call while preserving Storybook outcomes? The one long
continuation was 91.1% cheaper, but audit time tied and the paired namesake
chapters were 9.1% slower. Avoid selecting chapters after seeing results.
Exclude scalar identity decisions and extended capacity profiles. Retain
the normal escalation, failure, provenance and review safeguards.

### Frozen comparison

Reuse isolated Scout 129 owners at the exact listed bases if still current.
Dossier owns all provider calls and spend. Storybook uses a separate isolated
PostgreSQL database and no paid calls. The production
[capacity selection](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/src/dossier/identity_provider_wire.py)
uses GPT-6.1 Sol medium foreground with 16,384 output and a 329,907-byte
primary envelope. Use fresh matched Sol 6.1 on every eligible case, including
the short ones previously screened against Sol 6.2. Reject an out-of-profile
case from a primary-role claim and report the capacity boundary.

Pin OpenRouter DeepSeek upstream only, dated 1214 as above, no fallback,
strict schema, low only. Use 8,192 total output on short openers and 32,768
on continuations and full transcripts, including reasoning. The original
second namesake consumed 8,192 on thinking alone at high. No further level
search on confirmation data. Recheck tariff, identity, output counters and
proof of the actual endpoint. One delayed generation receipt may be recovered
without repeating the subject. No private family content, real photographs,
production databases or runtime deliveries.

| Panel | Paired snapshots | Evidence and progression |
|---|---:|---|
| [Maintained corpus](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/evals/semantic_benchmark/corpus.json) | 16 | All 11 non-scale synthetic cases. Start with namesakes, correction/withdrawal and source attribution. Preserve both long transcript foundations. Growing-journal scale is separate. |
| Story 184 | 2 | Follow-1 and life-follow-1, each built on the same arm's own accepted immigration-family and life-history graphs. Carry the accepted first continuation into the second. Treat these as regression evidence. |
| [Sealed independent histories](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/evals/semantic_benchmark/ember11_qualification_prospective_20261208.seal.json) | 4 | Clock-stall namesakes and hall-ramp record, two chapters each. Both source and oracle file hashes rechecked. Earlier Ember subjects stopped before these cases. Authored reference graphs have been used in offline worker testing. Keep these independent of tuning. |
| New long confirmation | 1 | Before any subject calls, independently author and review a synthetic alternative follow-up to the two accepted transcript foundations. Branch before follow-1. Include competing identities, attributable correction and a deliberately unresolved claim. Freeze source, expected effects and negative assertions. Only this new chapter is unseen, the foundations are shared. |

**23 paired snapshots, at most 46 primary subjects.** Preserve independent
lineage and hash actual prior graphs and rendered requests. Advance only
after accepting each predecessor. Blind native Opus 4.6 to model, effort,
timing and price. Use whole-effect, obligation and row review including the
owner's lossless sharding, up to 104 primary review requests. Reserve complete
review before each subject. No unreviewed success. Stop the shared replacement
claim for any confirmed material defect or missing required meaning. Finish
the matched control needed to interpret that failure. A failed control alone
cannot establish a candidate win. Do not tune on the independent panel.

### Consumer and decision gates

Before spending, verify the original graph hashes, compiler, provider
contract and full case matrix. Adapt the prior Scout 126 consumer preflight
to the Scout 129 low and Sol results with their exact histories. Prove the
[chapter worker](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/packages/backend/src/ai/dossier-semantic-execution.ts)
accepts the actual typed results and rejects stale or mismatched results.
Require idempotent retries, correct cost and failure handling and no provider
calls from Storybook. Use a real isolated worker lifecycle for both fresh arms,
with fresh database state, inspect identities, claims, quotes, questions and
corrections. Close only the supported same-person question, leave legal-name
uncertainty open, and correct the original ramp year without a duplicate event.
Measure the connected path from preparation to persistence, including required
provider work, receipts and retries. Separate evaluation-only review time.
If only replay timing is available, report it separately and leave the live
latency gate open.

Require all source and consumer gates, at least 30% lower aggregate subject
cost at ordinary cold rates including recovery, and no slower aggregate
worker-to-persist time. Report per-family and paired deltas, peak pricing,
actual cache economics, reliability and all overhead. No tail latency claim
from this sample. A tiny timing edge is inconclusive. If all gates pass,
recommend technical qualification for synthetic use. A permanent eligible
production route for actual family data remains mandatory. The temporary
training permission does not qualify one. Keep Sol if this boundary remains.
No activation, deployment, commits, production privacy changes or new runtime
selector. A production switch needs a separately qualified route and a
reviewable replacement that retires the superseded primary path.

### Budget and privacy decision

Propose **US$34.50 additional maximum**, Dossier $34.50 and Storybook $0.
Including $3.676037218 known and $0.762470 unresolved, maximum total exposure
is $38.938507218 within the original $39 limit. Separate new ledger with
serial reservations, preserving the prior holds. Planning pools are $17.50
for ordinary subjects and review, $12 for the three long pairs, and $5
for bounded recovery. Release settled reservations and reallocate only when
remaining required review and recovery are covered. The cap is hard.

At 200K inputs each [DeepSeek](https://openrouter.ai/api/v1/models/deepseek/deepseek-v4.1-flash-1214/endpoints)
request with 32,768 output at peak plus 10% headroom reserves $0.109254,
and [Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol)
at $2.50/$10 per million with 16,384 output reserves $0.66384.
[Opus 4.6](https://platform.claude.com/docs/en/about-claude/pricing)
at $5/$25 with 150K input and 32,768 output reserves $1.56920.
Three such paired long cases with one review per answer reserve $11.735
rounded up. Two Sol recoveries and two review repairs reserve $4.46608.
Limit repairs to two subject retries and two saved-answer review repairs.
The owner must reprice actual shards, including full chapters, before
dispatch. A large unreviewable graph stops the affected comparison.
The [precedent](scout-103-dossier-qualification-plan.md#inclusive-budget-and-admission)
measured $5.05 on 15 Sol subjects and 34 reviews. The current screen's
nine complete reviews cost $2.106015. These are feasibility anchors,
not worst-case guarantees. No extra spend or weakened gates.

Selection also explicitly authorizes temporarily enabling the account-wide
paid-provider training switch only while necessary for the prepared synthetic
DeepSeek calls. Other simultaneous OpenRouter traffic could be affected.
Check initial off state, batch independent ready cases, restore off between
batches during reviews and after any failure, and verify each restoration
after reload. Do not change other settings. Without this permission, perform
only the provider-free consumer preflight. No other Scout 129 owner is reopened.

## Dossier qualification execution

2026-12-14. Cam selected the $34.50 qualification above including temporary
paid training windows. Reused the existing Dossier and Storybook worktrees
after verifying both against remote main. No new credentials or worktrees.
The personal account started with paid training off. Only the five previously
selected owners' original evidence and the two selected qualification owners
are in scope. Storybook runs locally without provider spend.

The [new synthetic branch](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/evals/semantic_benchmark/scout129-alternative-follow.json)
was frozen before any paid calls, SHA-256
`a7cfe330003fa3023b41943235874207ca06c2e812bea208637371e7d19d1091`.
Storybook independently checked the five expectations against the prior
synthetic transcript. Correct the same trip's year on reported boarding-pass
evidence, preserve the two Miriams and the unresolved note. No use of the
unrelated later chapters to resolve this branch.

### First strategy checkpoint

At 15:47 UTC, ~19 minutes including provider waits, continue the selected
comparison through the first material failure or matrix end. The first
six paired subjects cost $0.013535358 vs $0.130294. Inference totaled
86.255 vs 111.179 s. With required receipt retrieval and the uncharged
routing rejection, the DeepSeek total was 143.269 s before any intervening
recovery downtime. The [worker replay](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/artifacts/scout129-qualification/README.md)
checks real persisted effects with synthetic provider receipts. It cannot
measure live transport. The strategic reviewer requested as GPT-6.3 Astra
persistent (served configuration unverified) agreed. Compare an eventual
[single connected trace](https://opentelemetry.io/docs/concepts/signals/traces/)
across the measured worker lifecycle with [user-visible latency](https://sre.google/sre-book/monitoring-distributed-systems/).
Do not add unrelated timings or repeat paid calls to simulate that trace.
Additional source and worker checks can still settle rejection. Reconsider
after three further substantive rounds or 30 active minutes, unless decided
earlier. Retain original budget and stops.

### Qualification verdict

**Keep Sol 6.1 for Dossier and Storybook’s shared extraction path.** Stop
after 12 of 23 matched synthetic snapshots. The blind reviewer credited all
29 meanings in both arms. I initially treated that as a pass. The separate
[source requirement](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/evals/semantic_benchmark/corpus.json#L2134)
requires both sides of a split sentence. DeepSeek low attached only the
second passage, beginning “Émile, not Zoë”, to both the affirmative and
negative recipient claims. The first passage supplies “The person who
accepted the parcel was”. Sol attached both passages to each claim.

The [Storybook worker records](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/artifacts/scout129-qualification/fresh-worker-result.json)
show both source units survived in the chapter. The saved Knowledge details
for those claims still lack the evidence of acceptance in the DeepSeek arm.
This rules out a storage loss and shows why a reader checking the claim
would lack its supporting verb. Count one failed provenance obligation
affecting two claims. Preserve the original reviewer grades for audit.
See [Dossier adjudication](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/attempts/scout129-qualification.md)
and [worker verification](https://github.com/copperdogma/storybook/blob/b03dd11ebe9adcd12ffbe7edb93261b513641888/docs/evals/artifacts/scout129-qualification/verification.json).
The matched control is complete. The remaining 11 pairs including long
histories and independent cases are unmeasured in this qualification.

| Measured across 12 pairs | DeepSeek low | Sol 6.1 |
|---|---:|---:|
| Subject US dollars at observed usage | 0.026171484 | 0.292132 |
| Ordinary cold / peak cold US dollars | 0.0355983 / 0.0711966 | 0.292132 / 0.292132 |
| Inference seconds | 162.516 | 287.875 |
| With receipts and rejected attempt, seconds | 276.699 | 287.875 |
| Offline replay only, milliseconds | 721.00 | 664.07 |
| Blind fully supported rows | 134/136 | 129/133 |

Cold savings of 87.81% cleared the cost threshold on the measured subset.
Receipt retrieval reduced the apparent inference advantage to 3.88%,
excluding downtime between attempts. Live worker-to-persistence timing is
unknown. Offline replay used saved responses and an isolated database.
Neither timing establishes a production speed advantage.

Paired differences below subtract Sol from DeepSeek. The elapsed difference
includes receipts on successful calls. The separate routing rejection added
0.069 seconds and no charge.

| Family and snapshot | Cold USD difference | Elapsed seconds difference |
|---|---:|---:|
| correction-withdrawal/first | -0.0161531 | +3.67 |
| correction-withdrawal/second | -0.0160515 | +10.43 |
| cross-unit-evidence/log | -0.0243534 | -8.98 |
| document-disagreement/documents | -0.0209363 | -5.04 |
| dramatic-scene/scene | -0.0290209 | -6.40 |
| namesakes/first | -0.0190417 | +2.19 |
| namesakes/second | -0.0231872 | +5.36 |
| photo-alternatives/first | -0.0232797 | -9.40 |
| plans-negation/notice | -0.0196596 | -0.17 |
| rescue-report/report | -0.0269845 | -13.28 |
| source-attribution/first | -0.0186816 | +10.89 |
| source-attribution/second | -0.0191842 | -0.52 |

The first batch delivered three candidates. OpenRouter rejected the next
batch’s first request with HTTP 404 despite the saved setting. Restored off
immediately, then used one permitted recovery after a new window and
propagation check. Nine more candidates returned. Verified paid training off
after reload at each closure and again at the stop. No third batch opened.

Qualification added $2.018153484 including $1.699850 for 24 blind reviews,
zero new holds and zero Storybook provider spend. The [screen](#final-accounting-and-recommendation)
plus qualification totals **US$5.694190702 known** plus $0.762470 held
for two earlier Sol errors, at most **$6.456660702 of $39**. The five
[owner worktrees](#owner-worktrees) remain on their original branches for
evidence review. No production changes, commits or pushes.

Retain all five incumbents. Before another paid qualification, require
evidence that split claims carry every necessary passage and a durable
eligible route. The [offline source check](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/artifacts/scout129-deepseek1214-qualification/source_check.py)
reproduces the exact missing passage on both assertions. Promote this
check into Dossier’s maintained benchmark with a model-independent verdict
before relying on automated acceptance. Keep the frozen source unchanged.

Storybook passed 96 owner tests. All 24 fresh results persisted with
idempotent retries. Checked all replay hashes against the verification file.
The temporary database clusters are closed. In a separate ferry conflict,
Sol asked a clarifying question while DeepSeek retained both accounts
without asking. The source contract allowed both outcomes.

[Dossier closure](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/artifacts/scout129-deepseek1214-qualification/closure.json)
records 11/12 accepted for DeepSeek vs 12/12 for Sol after source review.
Dossier verified 718 artifact hashes, offline reconstruction and 85 targeted
tests. Conductor lint and scoped whitespace checks passed.

### Incumbent parity audit

2026-12-14. Cam authorized the offline regression and asked whether the
incumbents pass the same standard. The original source obligation and the
adjacent-unit instruction already applied to all nine saved responses.
The new [qualification check](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/evals/semantic_benchmark/qualify.py)
automates the citation requirement separately from the historical blind
grades. Use it for both arms. It requires supporting text on the claim
itself. Escalate ambiguous mappings and partial phrases for source review.

[Archived response audit](https://github.com/copperdogma/dossier/blob/32a3aabdcd5c613564612e44a6a16543fd2c1322/docs/evals/artifacts/scout129-incumbent-parity/README.md)
verified distinct provider responses and excluded authored replays.
Sol 6.1 medium passed 5/5, including two different responses to identical
16,384-token-limit requests. Sol low, GPT-6 Astra medium and Terra high
each passed once. DeepSeek low missed the predicate in its only response.
Only the latest Sol control was paired with DeepSeek. These are repeats
of a single source. The short Astra output does not qualify the extended
input or output profiles. No broader frequency estimate follows.

Sol included an extra passage for the separate return of the keys. The
necessary passage was still present. Score that as a precision concern
for either arm. Missing the sole evidence of an action is material for
either arm. Both received two minor-gap blind verdicts, which prevent
automatic value eligibility pending adjudication. Retain Sol on the
owner comparison. Neither a universal incumbent pass nor a general
DeepSeek failure rate has been established. No extra spend or account
changes. All other recommendations and retention decisions stand.

### Check-in and validation

Cam requested the scoped landing after the parity audit. Earlier worktree
and authorization notes describe their respective evaluation stages.
The five owner branches and the Conductor integration checkout under
`/Users/cam/.codex/worktrees/deepseek1214/conductor` use `codex/deepseek1214`.
Retain them for review and local access to protected evidence. The
Conductor integration started at `440d92e` on remote main.

| Owner | Reviewed commit | Offline validation |
|---|---|---|
| dossier | [32a3aabd](https://github.com/copperdogma/dossier/commit/32a3aabdcd5c613564612e44a6a16543fd2c1322) | Benchmark tests and nine-response replay, with 231 focused tests from implementation |
| storybook | [b03dd11e](https://github.com/copperdogma/storybook/commit/b03dd11ebe9adcd12ffbe7edb93261b513641888) | Worker verification and methodology check, with 96 owner tests from implementation |
| doc-web | [9ec6a677](https://github.com/copperdogma/doc-web/commit/9ec6a677bb78f566d998bb8f6e3563da6ca9014e) | Five focused tests, scoring replay, Ruff and methodology check |
| boardgame-ingester | [eb1f296f](https://github.com/copperdogma/boardgame-ingester/commit/eb1f296f7c8230f4be62bcf2b6edef3c98abf92d) | Three evidence replays, Ruff and methodology check |
| cine-forge | [d81c50a6](https://github.com/copperdogma/cine-forge/commit/d81c50a67146bfab08ae74cd3778af62a506a6dc) | Three offline verifiers, Ruff and methodology check |

Dossier's initial screen verifier regenerated its manifest after trimming
trailing whitespace from a helper. Qualification inputs stayed frozen.
No paid calls, production switches or deployment actions during close-out.
