# Konveyer

Konveyer is a personal research pipeline that takes a scientific paper, a social-media post, a draft or a one-line topic, searches the published literature and gives every claim one of six verdicts; the four evidence-based verdicts carry a quote that a script has matched letter for letter against the source. Its LLM judge scores 74 of 100 on a frozen held-out claim set (95% interval about 65 to 82), and the project records its known error rates next to the tool.

## In short

- Judge accuracy: 74/100 on a fresh held-out set, 287/400 (v4) and 284/400 (v5) on a 400-claim control set built from five public fact-checking benchmarks.
- One strong judge matches two strong judges at 11 errors each on 18 claims, for $2.19 instead of $9.94.
- The output checker catches 10 of 10 planted errors, with 0 false alarms on a clean review (down from 12).
- One run costs about $3.21 and 71 min for a post, and $13.73 to $14.85 and 89 to 97 min for a paper.

<p align="center"><img src="figures/judge_accuracy_by_domain.png" width="85%" alt="Judge accuracy by domain on the fresh held-out set and the 400-claim control set (v4). Climate is the weakest domain."></p>
<p align="center"><em>Judge accuracy by domain on the fresh held-out set and the 400-claim control set (v4). Climate is the weakest domain.</em></p>

## What it does

A local web window runs the whole job. It follows one of five routes:

- someone else's paper: analysis and gaps in the field;
- someone else's post: claims are extracted, checked against published research and answered with a reply post;
- an own draft: statements without support are listed;
- a one-sentence topic: a map of the field;
- empty input: what is new on the user's topic today.

Each claim gets one of six verdicts: confirmed, simplification, disputed in science, refuted, no data, not a scientific question. The first four always carry a verbatim quote checked by a script. A "they lied here" feedback button logs corrections to a file with zero model calls.

## Architecture

- One Python server (8,183 lines) and one HTML page (8,468 lines).
- A bash runner (591 lines) drives the steps; prompts live in 38 separate text files.
- 66 Python modules (17,497 lines) do the work: Semantic Scholar and OpenAlex clients, PDF-to-text, claim verdicts, review and post writers, and optional extra literature sources (OpenReview, DBLP, ACL Anthology, INSPIRE, medRxiv, chemRxiv, DOAJ, Zenodo and others), which are switched off by default.
- Hosted large language models do the writing and the judging; the writer and the checker are chosen separately in the settings.

Checks that run without a model:

- verbatim quote matching;
- claim freezing: claims are written to a read-only file keyed by a text fingerprint;
- output checks for unsupported facts, tautologies, leaked verdict labels, stock phrases and repeats;
- a build guard that fingerprints four project folders before and after each model call;
- a language guard for on-screen wording and a layout check at 1200 px and 390 px.

The Semantic Scholar client retries on 429 and 5xx errors with pauses of 2, 4, 8, 16 and 32 s, and pages references and citations up to 2,000 records per run. Thirteen written working rules govern the pipeline, for example: whatever must not change is stored in its own file and never passes through the model a second time.

## Results

Judge accuracy (each set stored with a sha256 file):

| set | correct | AI | medicine | climate | politics |
|---|---|---|---|---|---|
| fresh held-out, 100 claims | 74/100 | 32/40 | 21/25 | 7/15 | 14/20 |
| control set, 400 claims (v4) | 287/400 | 124/160 | 69/90 | 38/75 | 56/75 |

The 400-claim set combines SciVer (100), SciClaimEval (60), SciFact (90), Climate-FEVER (75) and AVeriTeC (75). The first version scored 251/400. An unchanged re-run changed 7 of 199 verdicts (3.5%).

Judge setups on the same 18 claims:

| setup | errors | cost | time |
|---|---|---|---|
| two judges, mid and strong model | 12 | $2.66 | 529 s |
| two strong judges | 11 | $9.94 | 626 s |
| one strong judge, one call | 11 | $2.19 | 348 s |

The tie rule picked the single judge.

Other measurements:

- A "second look" pass fired 182 of 400 times, changed 1 verdict and added $36.33 (+43%); it failed its gate and stays switched off.
- Literature recall against the reference lists of 19 published reviews: 448 of 2,272 references (19.7%) by default, 614 (27.0%) with the extra sources. The top 20 per concept did not change in any of 198 concepts. The extra sources are off by default.
- Research corpus: a Semantic Scholar harvest on LLM personas, digital twins and agent memory from 21 queries plus a citation snowball; 7,472 papers kept, 5,741 of them found only through the snowball, 185 matching two or more topic buckets.

## Status and limitations

The project is closed: no new features, only fixes for reader-marked errors and broken mechanics.

- The judge is too lenient: on 18 claims, 11 verdicts were too soft (8) or wrong (3).
- Climate claims score lowest (7/15 on the fresh set).
- A review found 41 mechanical defects on the page across three new inputs, 21 of them unclear lines.
- On one political input 12 of 252 literature queries went unanswered (rate limits).
- 17 of 2,214 judge calls went to an unexpected model.
- There is no unit-test suite; quality is measured by 16 evaluation scripts.
- The interface is Russian-only.

## Licence

Literature metadata comes from Semantic Scholar and OpenAlex under their own terms; work that uses Semantic Scholar data must cite the Semantic Scholar Open Data Platform. The evaluation benchmarks (SciVer, SciClaimEval, SciFact, Climate-FEVER, AVeriTeC) are third-party datasets under their own licences, used for evaluation only and not included.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
