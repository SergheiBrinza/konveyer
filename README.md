<h1 align="center">Konveyer</h1>
<p align="center"><i>Give it a paper, a post, a draft or a one-line topic. Get back every claim checked against the published literature.</i></p>

<p align="center"><img src="figures/pipeline.png" width="100%" alt="Pipeline"></p>

| | |
|:--|:--|
| Judge accuracy, fresh held-out set | **74 / 100** (95% interval about 65 to 82) |
| Judge accuracy, 400-claim control set | **287 / 400** (v4) · 284 / 400 (v5) |
| Planted-error detection | **10 / 10**, 0 false alarms on a clean review |
| One full run | about $3.21 and 71 min for a post · $13.73 to $14.85 and 89 to 97 min for a paper |

*Source code is kept private and is available on request.*

## Five routes

| Input | Output |
|---|---|
| someone else's paper | analysis and gaps in the field |
| someone else's post | claims extracted, checked against published research, answered with a reply post |
| an own draft | statements without support |
| a one-sentence topic | a map of the field |
| empty input | what is new on the user's topic today |

Each claim gets one of six verdicts: **confirmed · simplification · disputed in science · refuted · no data · not a scientific question**. The four evidence-based verdicts carry a quote that a script has matched letter for letter against the source. A "they lied here" feedback button logs corrections to a file with zero model calls.

## Under the hood

- One Python server (8,183 lines), one HTML page (8,468 lines), a bash runner (591 lines) and 38 prompt files.
- 66 Python modules (17,497 lines): Semantic Scholar and OpenAlex clients, PDF-to-text, claim verdicts, review and post writers, and optional sources (OpenReview, DBLP, ACL Anthology, INSPIRE, medRxiv, chemRxiv, DOAJ, Zenodo and others).
- Writer and checker models are chosen separately in the settings.
- The Semantic Scholar client retries 429 and 5xx errors with pauses of 2, 4, 8, 16 and 32 s and pages up to 2,000 references and citations per run.
- Thirteen written working rules govern the pipeline.

**Checks that run without a model:** verbatim quote matching · claim freezing in a read-only file keyed by a text fingerprint · output checks for unsupported facts, tautologies, leaked verdict labels, stock phrases and repeats · a build guard that fingerprints four project folders · a language guard for on-screen wording · a layout check at 1200 px and 390 px.

## Measured

<p align="center"><img src="figures/judge_radar.png" width="55%" alt="Judge accuracy by domain"></p>

| Set | Correct | AI | Medicine | Climate | Politics |
|---|---|---|---|---|---|
| fresh held-out, 100 claims | 74/100 | 32/40 | 21/25 | 7/15 | 14/20 |
| control set, 400 claims (v4) | 287/400 | 124/160 | 69/90 | 38/75 | 56/75 |

The 400-claim set combines SciVer (100), SciClaimEval (60), SciFact (90), Climate-FEVER (75) and AVeriTeC (75); each set is stored with a sha256 file. The first version scored 251/400. An unchanged re-run changed 7 of 199 verdicts (3.5%).

| Judge setup (same 18 claims) | Errors | Cost | Time |
|---|---|---|---|
| two judges, mid and strong model | 12 | $2.66 | 529 s |
| two strong judges | 11 | $9.94 | 626 s |
| **one strong judge, one call** | **11** | **$2.19** | **348 s** |

- Literature recall against the reference lists of 19 published reviews: 448 of 2,272 references (19.7%) by default, 614 (27.0%) with the extra sources; the top 20 per concept did not change in any of 198 concepts.
- Research corpus on LLM personas, digital twins and agent memory: 21 queries plus a citation snowball, 7,472 papers kept, 5,741 of them found only through the snowball.

## Data sources and their terms

Literature metadata comes from Semantic Scholar and OpenAlex under their own terms; work that uses Semantic Scholar data cites the Semantic Scholar Open Data Platform. The evaluation benchmarks are third-party datasets used for evaluation only.

<p align="right"><sub>Copyright © 2026 Serghei Brinza. All rights reserved.</sub></p>
