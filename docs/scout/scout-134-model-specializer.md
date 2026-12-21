# Scout 134 — Google Research Model Specializer

2026-12-21 · **Keep reviewed Sol. Close the pilot without fine-tuning. Adopt two evaluation safeguards.**

The [announcement](https://x.com/GoogleResearch/status/2133971515557458158)
links to Google's [research preview](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/).
The system profiles labeled data, chooses a metric, measures a baseline and
selects a strategy such as prompt optimization or supervised fine-tuning.
An independent auditor checks claims against execution output. Google offers
experimental early access for research with non-clinical or de-identified data.

## What improved

The [paper, abstract and Table 2](https://arxiv.org/pdf/2612.25603#page=18)
reports 38 improvements in 50 runs across five tasks, two model tracks and
five repeats per condition with a simulated novice. The reported averages
(+11.65 points open, +7.53 API) compare against each model's untuned baseline.
Table 2 floors negative gains at zero to reflect fallback. Those averages
cannot tell us the downside of deploying every candidate. API gains varied
from +21.65 on Civil Comments to zero reported on Cochrane and TrialGPT.
The separate 150 simulated interactions tested workflow reliability.
None establishes a win over a maintained project configuration.

## What Doc Web measured

[Story 282 and attempt 109](https://github.com/copperdogma/doc-web/blob/11e61bbb52132abc483d34930179bd0f90067d3e/docs/evals/attempts/109-table-specialization.md)
compared untuned Gemini 3.5 Flash-Lite with GPT-6.2 Sol medium on literal
table transcription. The second prompt used worked examples 005 and 077
from training. It reused the validation pages and the saved Sol control.

| Metric | Sol | Flash-Lite | Flash-Lite with examples |
|---|---:|---:|---:|
| Complete pages | 13/20 | 0/20 | 0/20 |
| Difference vs Sol, percentage points | 0 | −65 | −65 |
| Exact text | 15/20 | 12/20 | 13/20 |
| Correct table structure | 20/20 | 18/20 | 20/20 |
| Correct pixel bounds | 20/20 | 0/20 | 0/20 |
| Covered cells located | 4/4 | 0/4 | 2/4 |
| Mean seconds | 6.840 | 1.850 | 1.683 |
| Rated USD | 0.151800 | 0.023324 | 0.037676 |

All 60 input counts reconciled. Total rated spend was US$0.2128.
The examples helped Flash-Lite notice all four obstructions, but it put
two on the wrong row. Even ignoring coordinates it passed only 8/20.
Sol generated 25 extra flags. Keep human review and the current reader.
No runtime change, Google Cloud configuration, training or deployment.

The 100 training, 20 validation and 30 test pages have disjoint layout
tuples and pixel hashes but share a renderer. The second prompt was informed
by validation errors. Those 20 pages provide development evidence only.
No model saw the reserved test pages. The effect of tuning remains unknown.
Cam stopped the experiment here. No implementation or owner follow-up is open.

## Canonical evaluation changes

[Create-eval](../../.agents/skills/create-eval/SKILL.md),
[improve-eval](../../.agents/skills/improve-eval/SKILL.md) and the
[attempt template](../../.agents/skills/setup-methodology/assets/evidence/attempt-template.md)
now ask owners to check overlap by original source before claiming
independence and preserve signed candidate differences separately from
fallback outcomes. The −65 point result above survives even though retaining
Sol left the deployed reader unchanged. No cross-project rollout.

## Portfolio assessment

Counts use local Git origin/main snapshots where available. They describe
specific sets, not totals of unique trainable examples across projects.

| Project | Evidence and decision |
|---|---|
| Board Game Ingester (72a4c58) | No training planned. Orientation golden assets number 14 synthetic, 14 public, 24 fresh public and 8 confirmation. Repeated art styles and rotations limit independence. Keep as tests. Reconsider if diverse new original artwork and a separate real-world test become available. |
| Echo Forge (bc76536) | 817 QA rows in data/registry/qa.jsonl give 796 latest variant decisions. Joining variant_path to data/registry/files.json by path yields 679 distinct asset IDs, 640 approvals, 31 maybes and only 8 of 111 rejections. Missing rejected clips and unverified training rights limit this use. No training recommendation. |
| Dossier (cbb30bc) | 12 semantic benchmark cases and 15 assertion-review cases in separate evals/*/corpus.json files have different targets. Preserve both. No verified pool of independently labeled histories. |
| Storybook (b22cf54) | Golden coverage matrix lists 81 fixtures across multiple tasks. No verified independent, permitted memory-extraction training split. Exclude family data. |
| CineForge (a11022d) | Scene goldens contain 15 and 4 scenes across two scripts. The whole-story workspace has three scripts including a repeat title. Too little script diversity for held-out film claims. |
| AI Finance | No approved corpus for hosted training identified. Keep private statements out. |
| RoboRally, Ultima IV Web, VLC Thumbs | No recurring model decision worth training identified in rules, gameplay fidelity or timeline behavior. VLC inspected at the standalone checkout because the registry path is stale. |


[Google Cloud supervised tuning](https://docs.cloud.google.com/gemini/platform/models/capabilities/tuning/supervised-tuning)
is a separate hosted option from the preview. Doc Web had the clearest
path to synthetic labels. The other inspected benchmarks did not establish
a cleared, independent training and test corpus. High confidence in the
measured comparison, limited evidence for new layouts or real scans.
