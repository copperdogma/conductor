# Scout 135 — Claude Opus 5.6 and Sonnet 5.6

Cam selected items 1–5 on December 21, 2026. US$108 maximum including controls,
judges and recovery. Independent caps, no borrowing. Use native Anthropic
Messages with exact returned IDs. Public, CC0 or synthetic fixtures only.
[Opus](https://platform.claude.com/docs/en/models/opus-5-6/overview)
`claude-opus-5-6` costs $4/$20 per million input/output tokens and
[Sonnet](https://platform.claude.com/docs/en/models/sonnet-5-6/overview)
`claude-sonnet-5-6` costs $2/$10. Include adaptive thinking in output.
Both accept text and images. Use explicit output_config.effort.
[Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
defaults to medium. No max sweep on bounded tasks.
[Commercial training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training)
off by default. Allow 30-day retention, no ZDR assumption.
[Prior controls and failure examples](scout-131-gemini-helium.md#owner-outcomes).

## Approved comparisons

Both models independently face fresh controls on identical cases. Stop each
arm on decisive failure. Preserve failed requests and rejudge saved answers
when possible. Advance eligible wins to independent validation and prepare
isolated replacement patches only after consumer proof. No shared activation.

| Owner and cap | Call or pipeline | Required result and limit |
|---|---|---|
| 1 Doc Web $23 | Handwriting high vs Hydrogen and Flash | ≥.99 per page, one conditional xhigh near miss, independent page and export |
| | Assisted crop high vs Gemini 3 Flash Preview | Preserve protected pixels and exclude captions through cleanup, screen only |
| | Table low vs Sol 6.2 | Exact cells and holds, ≥20% cheaper without slowdown, independent table and export |
| 2 Board Game Ingester $35 | Orientation low vs Decision 1 | Correct rotate and hold, one medium ambiguity check, 26 cases and export |
| | Physical outline high vs Sol 6.1 | No lost material or definite leakage across seven scenes and export |
| 3 Storybook $20 | Combined extraction/linking high vs Opus 4.7 | ≥.90 structure, semantics and linkage without invented certainty, one conditional xhigh, screen only pending independent truth and Dossier consumer |
| | Persona low vs Luna | Continuity and safety, ≤5s and $.01, independent group and streaming |
| | Photo low vs Flash-Lite | Count first, 9/9 and ≤$.001, independent photo and upload |
| 4 Dossier $17 | Namesakes and long history high vs Sol 6.2 and 6.1 respectively | Complete supported graphs plus quality gain or ≥20% cheaper without slowdown, screen only |
| 5 CineForge $13 | Ordered frames medium vs Luna and Sol 6.1 | ≥.80 combined without invention, ≤15s and $.02, low only if reasoning blocks economics after quality pass, reference only |
| | Script Bible low vs Flash-Lite | Correct partition, ≥.90 overall, ≤30s and $.01, screen only |

Echo Forge scene costs, Ultima IV player eligibility and AI Finance privacy defer
those comparisons. RoboRally simulation and VLC Thumbs native decoding have no
suitable replacement. No voice or native video claims.

## Worktrees

All on `codex/claude56` under `/Users/cam/.codex/worktrees/claude56/`.
Each owner kept its evidence isolated during evaluation. Remote HEAD matched
origin/main before creation. No Conductor credential injection.

| Owner directory | Base |
|---|---|
| boardgame-ingester | 72a4c589c61a40665db65da8c0fc0991e0084ba9 |
| cine-forge | a11022d54866c64dcdb8092e7061faf863c3ba02 |
| doc-web | 11e61bbb52132abc483d34930179bd0f90067d3e |
| dossier | cbb30bcd9a0a191a6cd3ede30a35d26952f0cacd |
| storybook | f8c571d91642812e3ca7788ec8c8b224bf1f75b0 |

## Execution

The inherited BGI Google catalog request returned HTTP 400. Cam separately
authorized Storybook Google access for the fresh Decision 1 control only,
inside the $35 cap. Conductor's literal parser and atomic writer installed
only GEMINI_API_KEY in BGI's previously absent ignored .env, mode 0600.
No vault import.
Decision 1 catalog access succeeded. After the last control, the helper removed
GEMINI_API_KEY and the file verified empty. No owner credential was overwritten.

[Anthropic's schema helpers](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/sdk-helpers)
move some constraints to client validation. An HTTP 400 on the owner schema
is a transport result. Bounding the output after generation can test ability
but cannot demonstrate server enforcement.

### CineForge

[Attempt 071](https://github.com/copperdogma/cine-forge/blob/35428f2f62fbde7a399cdfe46032fef92940733d/docs/evals/attempts/071-claude56.md).
One matched five-frame case. Medium Opus .62155, 4.236s/$0.028324,
Sonnet .70010, 6.535s/$0.017852 vs Sol .69910, 7.452s/$0.009994
and Luna .735, 3.790s/$0.000573. All missed .80. Opus invented a push-in.
No low trigger. Keep Luna and Sol. Revisit on improved motion grounding.
Both low ScriptBible calls failed native integer bounds. Host-checked
diagnostics .81495/.80995 at 22.015s/$0.06834 and 18.041s/$0.03353.
Theme scoring uncertain but both exceed $.01. Keep Flash-Lite without
a fresh comparison until schema and cost gates are viable.

### Doc Web

[Attempt 110](https://github.com/copperdogma/doc-web/blob/d828cedecd5b9f2b24804a58f26bd19405f353f2/docs/evals/attempts/110-claude56.md).
One fresh Barney page. Opus high .987406 (4.09s/$0.017324), xhigh
.988117 (7.422s/$0.027604) led Hydrogen .986321 (44.255s/$0.075717)
and Flash .977907 (103.957s/$0.061949). Sonnet .982380 and .980956.
Retain reviewed Hydrogen and Flash until literal accuracy clears .99.
Strict image coordinates and table array bounds rejected on both.
Low table diagnostics each 23/23 at $0.0314/$0.0157, no matched Sol.
High crop diagnostics lost signature pixels (175/740 vs Flash Preview
740) and included captions before cleanup. Keep Sol and reviewed Flash
Preview. Revisit on native constraint support and better protected boundaries.
No export claim. The first uv setup affected Miniconda. Six versions
restored, four additions removed, imports verified. Cache and metadata
identity unverified. Later work targeted the isolated environment.

### Dossier

[Owner report](https://github.com/copperdogma/dossier/blob/90121cab024793af96b6b09aaded405909edadee/docs/evals/attempts/scout135-claude56.md).
Two matched namesake snapshots and one two-family continuation. All compiled
and preserved 6/6 and 5/5 meanings. High Opus 33.225s/$0.181964 and
25.462s/$0.547724, high Sonnet 39.892s/$0.120752 and 39.675s/$0.308522,
medium Sol 6.2 and 6.1 respectively 36.826s/$0.051424 and 46.001s/$0.178508.
Retain Sol. Reopen if faster long jobs warrant 3.07× cost or prices fall.
Blind Codex reviewers judged Claude and Opus 4.6 judged Sol. Different
reviewers limit comparability. Excluded first same-provider review.

### Storybook

[Attempt 224](https://github.com/copperdogma/storybook/blob/be832262adc680f9fbd87c1f36af3048fd4831b8/docs/evals/attempts/224-claude56.md).
Separate fresh Opus 4.7 controls per comparison. Keep Dossier. Opus high
.866 structure/.920 semantics/.845 linkage on LC026. Sonnet high
.956/.920/.923 vs .936/.820/.852 at 44.295s/$0.101146 vs 59.657s/$0.186450
but dropped a tentative interpretation. Xhigh restored it at .875/.920/.836.
LC001 high structure .755 vs .638, both below .90. Reopen with consistent
source uncertainty, structure and independent linked truth.

Low Sonnet persona 5/6 vs Luna 3/6, mean 1.676s vs 1.408s,
total $0.05606 vs $0.000316245. Unprompted counselor advice and a
$0.0102 turn fail. Low Opus 1/1 vs Luna 1/1 but $0.017144 vs $0.000327175.
Keep Luna until safety and per-turn cost clear. FS001 original input
2,325 tokens alone exceeds $.001 at $0.00930/$0.00465. Keep Flash-Lite.
No photo generations or effort measurements.

### Board Game Ingester

[Owner report](https://github.com/copperdogma/boardgame-ingester/blob/f7c02624cde4971c5ce034d9dff41de286d7a768/docs/evals/attempts/20261222-scout135-claude56.md).
Both low settings and Sonnet medium kept the download icon sideways.
Opus medium corrected it. Across 26 fresh pairs including that calibration
case, 26/26 vs 22/26. Eight reserved but historically exposed anchors
8/8 vs 7/8. Mean 1.592s vs .843s, p95 3.296s vs 1.277s, total
$0.110064 vs $0.0036302. About 2.66 cents extra per additional correct
decision on this set. Human time savings unmeasured. Recommend
[Opus medium](https://github.com/copperdogma/boardgame-ingester/blob/f7c02624cde4971c5ce034d9dff41de286d7a768/benchmarks/subjects/reviewed_orientation_job.py)
for reviewed public or authored synthetic isolated orientation only.
Keep manual review and joint intake unchanged. No private scan approval.
High outlines on one scene lost 416/1,259 material pixels vs 1,816
for Sol. All damaged the rim. Keep reviewed Sol until zero loss and leakage.

## Reconciliation

UTC December 22. All owner inference ledgers independently summed. USD
based on receipts and token prices, no invoice verification. No unsettled
exposure. No model fallback, deployment, commit or push.

| Owner | Subjects and controls including retries | Reviews including excluded | Total | Ceiling |
|---|---:|---:|---:|---:|
| Doc Web | .41194625 | 0 | .41194625 | 23 |
| Board Game Ingester | .1809697 | 0 | .1809697 | 35 |
| Storybook | 1.15964142 | .293453 | 1.45309442 | 20 |
| Dossier | 1.388894 | .766780 | 2.155674 | 17 |
| CineForge | .158612675 | .129295 | .287907675 | 13 |
| Total | 3.300064045 | 1.189528 | 4.489592045 | 108 |

Includes $.0254615 truncated Flash Preview and $.06711 excluded Dossier
review. No incremental provider bill attributed to Codex review.

## Review and rollback

Coordinator replayed all 26 saved responses through the reviewed job with
mocked HTTP, exact request hashes, decisions, costs and exported pixel checks.
Three focused job tests passed. Three wrong automatic decisions and one
unnecessary hold were avoided. The live Decision 1 job is retired in the
patch, with historical replay preserved. The [owner runbook](https://github.com/copperdogma/boardgame-ingester/blob/f7c02624cde4971c5ce034d9dff41de286d7a768/docs/runbooks/gemini-decisions-isolated-orientation.md)
covers explicit paid invocation and rollback by reverting the replacement
commit after landing. No automatic fallback. Conductor lint, campaign links
and owner tracked whitespace passed. All five worktrees were retained until landing approval.


## Authorized landing

Cam approved landing all five owner records, the reviewed orientation
replacement and this report, then cleanup. The Conductor integration
checkout uses the same branch and worktree root under conductor.
Keep the remote execution branches as recovery refs. Remove local
worktrees only after verifying main, protected evidence and inactivity.

| Repository | Candidate | Validation |
|---|---|---|
| boardgame-ingester | [f7c02624c](https://github.com/copperdogma/boardgame-ingester/commit/f7c02624cde4971c5ce034d9dff41de286d7a768) | 58 saved calls, 26 consumer checks, ten tests, lint and methodology |
| cine-forge | [35428f2f6](https://github.com/copperdogma/cine-forge/commit/35428f2f62fbde7a399cdfe46032fef92940733d) | Nine provider tests, Ruff, receipts and methodology |
| doc-web | [d828cedec](https://github.com/copperdogma/doc-web/commit/d828cedecd5b9f2b24804a58f26bd19405f353f2) | Story 283 closed, 73 tests, 74 hashes, offline replay and Ruff |
| dossier | [90121cab0](https://github.com/copperdogma/dossier/commit/90121cab024793af96b6b09aaded405909edadee) | 152 tests, offline receipts and methodology |
| storybook | [be832262a](https://github.com/copperdogma/storybook/commit/be832262adc680f9fbd87c1f36af3048fd4831b8) | Six persona tests, lint, protected receipts and regenerated graph on da27be08 |

Doc Web preserves the original [producer snapshot](https://github.com/copperdogma/doc-web/commit/2b3def87d2268a27a4a8b503bbfb2bbb01468271)
before the offline audit changes. The coordinator reused the remaining
unchanged checks and verified changed JSON, Python syntax, links and Git
whitespace. No paid rerun. Protected recovery on Cam's machine under
`~/.codex/archives/claude56-20261222/` contains the verified receipt archive
for BGI, CineForge and Doc Web. Storybook's receipts remain in
`~/.codex/archives/claude56/storybook/`. Dossier committed the synthetic evidence.
