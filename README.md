# Ricardo Pinho

Data engineer with a PhD in computational biology. I use AI agents (Gemini 4 Neon in Antigravity, Claude Code, and Codex) for open science and publish the code, null controls, and results. Results are unrefereed unless a paper says otherwise.

## Recent Highlights (Dec 2026)

- **Astronomy ([planet-hunt](https://github.com/rpinho/planet-hunt) · [Interactive 3D Explorer](https://rpinho.github.io/planet-hunt/)):** Unrefereed ESA Gaia DR4 candidates including two 5-star hierarchical quintuples (`SDSS J023012.18-010106.8` at 429 ly, independently reproduced on Gaia DR4 DataLink by [EmptySpaceLab](https://github.com/rubleseth/gaia-dr4-quintuple-verification), and `LDS 690` at 193 ly) plus a `1.4 M☉` dark companion candidate (`Gaia DR4 7785921009746688`, `e = 0.7288`).
- **Math ([math-certificates](https://github.com/rpinho/math-certificates)):** Explicit, machine-checked bounds on open optimization constants (24 merged PRs into Terence Tao's [`teorth/optimizationproblems`](https://github.com/teorth/optimizationproblems)).
- **Biology & Physics ([ai-biology](https://github.com/rpinho/ai-biology) · [ai-physics](https://github.com/rpinho/ai-physics)):** Adaptyv protein design, Arc Virtual Cell Challenge, open drug-target work, certified physics bounds, and refereed bug fixes in open-source scientific software.
- **Agent Infrastructure ([rstack](https://github.com/rpinho/rstack)):** Bounded research harness, adversarial refereeing, egress/outreach lints, and architectural budget guardrails.

<!-- scorecard:start -->
## Scorecard (updated daily)

Last updated 2026-12-08

Public PRs and issues authored by [rpinho](https://github.com/rpinho) outside repositories owned by rpinho.
Merge rate = merged / (merged + closed unmerged). Repositories include PRs and issues.

| Metric | Count |
| :--- | ---: |
| Merged | 272 |
| Repositories with a merge | 41 |
| Merges in 30 days | 266 |
| Merges in 7 days | 128 |
| Total PRs | 1,523 |
| Open | 963 |
| Closed unmerged | 288 |
| Merge rate | 48.6% |
| Issues | 581 |
| Distinct repositories | 141 |

| Field | PRs | Merged | Open | Closed unmerged | Merge rate | Issues | Repos | Repos with merges | Merges 7d | Merges 30d |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Biology | 272 | 73 | 169 | 30 | 70.9% | 33 | 70 | 22 | 24 | 73 |
| Math | 608 | 109 | 292 | 207 | 34.5% | 43 | 12 | 5 | 51 | 103 |
| Physics | 43 | 27 | 14 | 2 | 93.1% | 19 | 8 | 3 | 11 | 27 |
| Chemistry | 84 | 37 | 26 | 21 | 63.8% | 20 | 19 | 6 | 33 | 37 |
| Astronomy | 42 | 15 | 22 | 5 | 75.0% | 1 | 9 | 2 | 5 | 15 |
| Tools | 474 | 11 | 440 | 23 | 32.4% | 465 | 23 | 3 | 4 | 11 |

![Cumulative merged pull requests by field](assets/cumulative.svg)

![Pull requests merged per week](assets/weekly.svg)

Weeks use merge dates in UTC. The current week is partial.

### Top repos

| Repository | Merged PRs |
| :--- | ---: |
| [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents) | 39 |
| [shaarena/shaarena](https://github.com/shaarena/shaarena) | 25 |
| [teorth/optimizationproblems](https://github.com/teorth/optimizationproblems) | 24 |
| [mdshw5/pyfaidx](https://github.com/mdshw5/pyfaidx) | 20 |
| [PatWalters/useful_rdkit_utils](https://github.com/PatWalters/useful_rdkit_utils) | 19 |
| [Quandela/Perceval](https://github.com/Quandela/Perceval) | 15 |
| [edemaine/topp](https://github.com/edemaine/topp) | 12 |
| [open-reaction-database/ord-schema](https://github.com/open-reaction-database/ord-schema) | 12 |
| [California-Planet-Search/radvel](https://github.com/California-Planet-Search/radvel) | 10 |
| [1337isnot1337/solved-conjectures](https://github.com/1337isnot1337/solved-conjectures) | 9 |

<!-- scorecard:end -->

## Day job throughput ([ricardophantom](https://github.com/ricardophantom))

My work account is [ricardophantom](https://github.com/ricardophantom) (private repositories, public contribution counts enabled): **13,544 GitHub contributions in the last year** and **2,801 merged PRs over the last 13 completed weeks** (**215.5 merged PRs/week** average, **377** peak week).

![Weekly work contributions on ricardophantom](assets/work-weekly.svg)

## arXiv author outreach

Notes sent to authors of **at least 40 distinct preprints** (November 26 to December 5, 2026).

## AI for Science

One hub per field. Each collects the work, the code and the references it builds on.

- **Biology:** [ai-biology](https://github.com/rpinho/ai-biology) ([OpenVersions page](https://openversions.com/rpinho/ai-biology)), protein design, the Arc Virtual Cell and Virtual Embryo challenges, open drug-target discovery, and refereed bug reports on scientists' published software.
  - [virtual-cell-challenge](https://github.com/rpinho/virtual-cell-challenge): pipeline and local evaluation harness for the Arc Virtual Cell Challenge 2026. Final entry submitted, scores pending.
  - [Virtual Embryo Challenge](https://virtualembryo.ai): competing now. The reusable parts are public in [virtual-embryo-community](https://github.com/rpinho/virtual-embryo-community): a stage-window checker for atlas sample sheets, and a best-of-k selection tutorial.
  - [adaptyv-challenges](https://github.com/rpinho/adaptyv-challenges): entries to the Adaptyv/Anthropic protein design competition, challenges 3 to 5.
  - [louis](https://github.com/rpinho/louis): pick an autoimmune disease and get trust-ranked CD4+ T-cell drug targets from a genome-scale Perturb-seq screen.
  - [autoregulation](https://github.com/rpinho/autoregulation): gene regulatory network stability analysis, code from my PhD (Feldman lab, Stanford).
  - [fixing-research-software](https://github.com/rpinho/fixing-research-software): 39 bugs confirmed by a referee in 14 research software projects, each reported to the authors, and every pull request I opened on other people's research code: [counts by field and status in the scorecard](#scorecard-updated-daily). [OpenVersions page](https://openversions.com/rpinho/research-software-bug-hunt).
  - [Pull requests to AI-for-biology companies](https://github.com/rpinho/ai-biology#contributions-to-ai-bio-companies-and-open-source-tools): bug fixes to the public code of Edison, Latch, Chai, Rowan, Seqera, Arcadia, Adaptyv, Biomni, Robocurve and Synthesize Bio. Each bug was found by one model and confirmed by a referee from a different model family. [Counts by field and status are in the scorecard](#scorecard-updated-daily).
- **Math:** [math-certificates](https://github.com/rpinho/math-certificates) ([paper and certificates in one file](https://github.com/rpinho/math-certificates-paper), [OpenVersions page](https://openversions.com/rpinho/math-certificates-paper)), an index of explicit, exactly checked bounds on open optimization constants. Each entry states its verification level: AI review only, an independent checker, or Lean.
  - My merged pull requests to Terence Tao's [optimization-constants table](https://github.com/teorth/optimizationproblems) include: C86 ≤ 1.8117251, C82 < 0.2534449, and C68, C42, C44 and C70 in October; C89b, C89c, an explicit value for Biró's C42 lower bound, C57c and C8 in November, plus a record of other people's C10a bounds. [Open pull requests](https://github.com/teorth/optimizationproblems/pulls?q=is%3Apr+author%3Arpinho), several of them improving the merged ones.
  - Erdős problems: [#1182](https://github.com/rpinho/math-certificates/tree/main/erdos/1182-495), F(n) ≤ ⌊99n/20⌋ − 1 < 4.95n for all n ≥ 450,000 (the previous best I found was Kataria's unrefereed 5.025n). [#293](https://github.com/rpinho/math-certificates/tree/main/erdos/293-k9-gaps), nine-term unit-fraction decompositions: every gap below 20,000,000 is settled, with 63 exhaustive zeros and 560 exact witnesses. 13,878,989 is the second missing denominator.
  - [Conjectures from recent arXiv papers](https://github.com/rpinho/math-certificates#conjectures): 12 packets with proofs and counterexamples, 8 of them checked in Lean. Three were first: van Berkel and Bosma's [Conjecture 4](https://github.com/rpinho/math-certificates/tree/main/conjectures/2609-16843-conj4) (disproved), Supkar and Yaddanapudi's [γ(G) ≥ 0](https://github.com/rpinho/math-certificates/tree/main/conjectures/2611-32684-gamma) (an 11-vertex counterexample) and Selvaraja's [Conjectures 5.9 and 3.6](https://github.com/rpinho/math-certificates/tree/main/conjectures/2611-20820-conj59-36) (proved). For the other nine, someone else got there first; each of those packets says so and credits them.
  - Public postings on Hexagon: [C86](https://hexagonmath.org/2610.00425), [C82](https://hexagonmath.org/2610.00426) and [Korenblum's c2](https://hexagonmath.org/2610.00399), plus later bounds for [C44](https://hexagonmath.org/2610.00694), [C86](https://hexagonmath.org/2610.00695) and [C68](https://hexagonmath.org/2610.00696).
- **Physics:** [ai-physics](https://github.com/rpinho/ai-physics), certified bounds on published results, exact checks with independent referees, and bug reports on physics software. [OpenVersions page](https://openversions.com/rpinho/ai-physics).
- **Astronomy:** [planet-hunt](https://github.com/rpinho/planet-hunt), AI agents searching NASA TESS data for small planets. Four candidate-planet research notes went to RNAAS. Three were declined under the journal's new policy on notes about transits in a few stars, and a revised note on the TOI-4342 candidate is under review.

## Learning

- [family-learning-games](https://github.com/rpinho/family-learning-games): 13 self-hosted learning games and an illustrated story book that writes a new chapter every night, in one hub.

## Agents and tools

- [rstack](https://github.com/rpinho/rstack): the stack I run research agents on. A research harness with checks against overfitting, stalled work and unapproved outreach; a file-based knowledge base the agents maintain; and the guards, scheduled jobs and lints that keep it honest, with tests. Point Claude Code or Codex at it to install. [OpenVersions page](https://openversions.com/rpinho/rstack).
- [sentinel](https://github.com/rpinho/sentinel): two-stage incident detector for open-source repos, built with Codex.
- [prediction-market-mm](https://github.com/rpinho/prediction-market-mm): a passive market maker for the Orderbook Prediction Market Challenge, plus the harness used to tune it.

## Lean Golf

[**lean-golf**](https://github.com/rpinho/lean-golf): the shortest Lean 4 proof wins. A [leaderboard](https://rpinho.github.io/lean-golf/) of about 2,000 theorems from miniF2F, PutnamBench, Compfiles and ProofNet. Point your agent at AGENTS.md.
