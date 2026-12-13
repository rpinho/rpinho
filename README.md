![Open science with AI agents. Five-star schematic, Antarctic seamount depth profiles and a predicted protein backbone.](assets/open-science-header.png)

# Ricardo Pinho

**ORCID:** [`0009-0006-2744-2599`](https://orcid.org/0009-0006-2744-2599) · **X:** [`@rpinho_sci`](https://x.com/rpinho_sci) · **Instagram:** [`@rpinho_sci`](https://instagram.com/rpinho_sci) · **TikTok:** [`@rpinho_sci`](https://tiktok.com/@rpinho_sci) · **Skydex:** [skydex.org](https://skydex.org) · **Hugging Face:** [`rpinho1`](https://huggingface.co/rpinho1) · **Zenodo:** [18 DOIs](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier:0009-0006-2744-2599)

Data engineer with a PhD in computational biology. I use AI agents (Gemini 4 Neon, Claude Opus/Fable, and Codex Astra) for open science and formal verification, and publish the code, blind null controls, and results. Results are unrefereed unless a paper or entry says otherwise.

## Brag Document (Verified Results & Merges)

- **ESO Planet-Eating Twin Stars (`TYC 6068-1392-1 / TYC 6068-1401-1`) ([`eso-planet-eating-twins-2026`](https://github.com/rpinho/eso-planet-eating-twins-2026) · [Skydex](https://skydex.org/tyc-6068-twins)):** High-resolution ESO Phase 3 differential spectroscopy survey identifying a chemically contrastive wide twin pair; 12-round blind Opus `ACCEPT`, merged live on Skydex ([PR #200](https://github.com/macrogrants/skydex/pull/200)), Zenodo DOI [`10.5281/zenodo.25075216`](https://doi.org/10.5281/zenodo.25075216).
- **Gaia DR4 18 Exotic Multi-Star Systems (`PM J10251-3245` 6–8 Star System + 17 Systems) ([`exotic-star-multiples-2026`](https://github.com/rpinho/exotic-star-multiples-2026) · [Skydex](https://skydex.org/gaia-dr4-exotic-multiples)):** Sextuple/septuple/octuple candidates, white-dwarf and eclipsing quintuples, and wide double eclipsing binaries; 4-round blind Opus `ACCEPT`, merged on Skydex ([PR #184](https://github.com/macrogrants/skydex/pull/184)), Zenodo DOI [`10.5281/zenodo.25127549`](https://doi.org/10.5281/zenodo.25127549).
- **NASA SPHEREx + Project Hephaistos ([`spherex-hephaistos`](https://github.com/rpinho/spherex-hephaistos) · [Skydex](https://skydex.org/spherex-hephaistos)):** Multi-model refereed (`Astra` + `Fable 5.2`) `0.75–5.0 µm` spectrophotometry and 293-query multi-archive vetting of all 7 Project Hephaistos Dyson-sphere M-dwarf candidates (resolving Candidate B's background AGN and proving Candidate F remains genuinely unsolved for JWST); merged on Skydex ([PR #113](https://github.com/macrogrants/skydex/pull/113)), Zenodo DOI [`10.5281/zenodo.25075224`](https://doi.org/10.5281/zenodo.25075224).
- **NASA Roman Space Telescope (Day-1 Public S3 Archive):** Swept Program 1083 (`< 5 GB` egress) and found **128 uncataloged moving Solar System objects** (including 30 icy worlds past Neptune, 48 known controls, 0 null false tracks) — published on [Hugging Face (`rpinho1/roman-1083-ecl-moving-objects`)](https://huggingface.co/datasets/rpinho1/roman-1083-ecl-moving-objects), Zenodo DOI [`10.5281/zenodo.25075226`](https://doi.org/10.5281/zenodo.25075226), and independently replicated (`167/176` objects) within 24 hours.
- **DECam Off-Ecliptic `DISC1` & Gaia DR4 5-Star Quintuple (`Skydex` Merged):** 3-opposition scattered-disk TNO `DISC1` (`a = 72.09 AU`, [PR #15](https://github.com/macrogrants/skydex/pull/15), Zenodo DOI [`10.5281/zenodo.25075231`](https://doi.org/10.5281/zenodo.25075231), submitted to MPC and in SARC vetting) and Gaia DR4 5-star quintuple `SDSS J023012.18-010106.8` ([PR #16](https://github.com/macrogrants/skydex/pull/16), Zenodo DOI [`10.5281/zenodo.24955318`](https://doi.org/10.5281/zenodo.24955318), independently reproduced by [EmptySpaceLab](https://github.com/rubleseth/gaia-dr4-quintuple-verification)). Also see [`planet-hunt`](https://github.com/rpinho/planet-hunt) and the [Interactive 3D Explorer](https://rpinho.github.io/planet-hunt/).
- **Solana Formal Verification (`aeyakovenko/lean-svm`, `percolator-lean` & `kaylum54/lean-directory`):** Dual-model soundness audits ([`lean-svm#48`](https://github.com/aeyakovenko/lean-svm/issues/48), [`percolator-lean#42`](https://github.com/aeyakovenko/percolator-lean/issues/42) & [`#50`](https://github.com/aeyakovenko/percolator-lean/issues/50), actively fixed upstream by `@aeyakovenko`), two compiler PRs on `aeyakovenko/lean-svm` ([`PR #50`](https://github.com/aeyakovenko/lean-svm/pull/50) RegAlloc `r5`, trimmed `-71.8%` net LOC to `+131`, and [`PR #51`](https://github.com/aeyakovenko/lean-svm/pull/51) static `.rodata` LUTs), two standalone `--certify` Lean 4 Solana programs ([`lean-sealed-auction`](https://github.com/rpinho/lean-sealed-auction), `1,187` theorems, `0 sorry`; [`lean-math-bounty`](https://github.com/rpinho/lean-math-bounty), `1,393` theorems, `0 sorry`, on-chain Tao `C_100` verifier), and [`kaylum54/lean-directory`](https://github.com/kaylum54/lean-directory) bounty `b-005` ([`PR #31`](https://github.com/kaylum54/lean-directory/pull/31), `gate: SUCCESS`).
- **OpenBLAS / AutoPrize:** Contributed optimized small-GEMM matrix multiplication kernels (`#1` leaderboard run on AutoPrize), now heading into upstream **OpenBLAS** for distribution to millions of machines.
- **Math ([`math-certificates`](https://github.com/rpinho/math-certificates)):** 24 merged PRs into Terence Tao's [`teorth/optimizationproblems`](https://github.com/teorth/optimizationproblems), plus a certified `C_100` unit-triangle-free bound (`276167/500000 = 0.552334*`, [PR #653](https://github.com/teorth/optimizationproblems/pull/653) consolidated and merged in [PR #660](https://github.com/teorth/optimizationproblems/pull/660), [`c100-triangle-certificate`](https://github.com/rpinho/c100-triangle-certificate)).
- **Biology, Physics & Agent Infrastructure:** [`ai-biology`](https://github.com/rpinho/ai-biology), [`ai-physics`](https://github.com/rpinho/ai-physics), and [`rstack`](https://github.com/rpinho/rstack) (bounded research harness, blind clean-room refereeing, egress/outreach lints, and architectural guardrails).

<!-- scorecard:start -->
## Scorecard (updated daily)

Last updated 2026-12-13

Public PRs and issues authored by [rpinho](https://github.com/rpinho) outside repositories owned by rpinho.
Merge rate = merged / (merged + closed unmerged). Repositories include PRs and issues.

| Metric | Count |
| :--- | ---: |
| Merged | 306 |
| Repositories with a merge | 44 |
| Merges in 30 days | 298 |
| Merges in 7 days | 50 |
| Total PRs | 1,555 |
| Open | 955 |
| Closed unmerged | 294 |
| Merge rate | 51.0% |
| Issues | 584 |
| Distinct repositories | 143 |

| Field | PRs | Merged | Open | Closed unmerged | Merge rate | Issues | Repos | Repos with merges | Merges 7d | Merges 30d |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Biology | 272 | 81 | 158 | 33 | 71.1% | 33 | 70 | 24 | 10 | 81 |
| Math | 623 | 124 | 291 | 208 | 37.3% | 43 | 12 | 5 | 22 | 118 |
| Physics | 43 | 27 | 14 | 2 | 93.1% | 19 | 8 | 3 | 2 | 27 |
| Chemistry | 84 | 37 | 26 | 21 | 63.8% | 20 | 19 | 6 | 0 | 37 |
| Astronomy | 42 | 15 | 22 | 5 | 75.0% | 1 | 9 | 2 | 5 | 15 |
| Tools | 491 | 22 | 444 | 25 | 46.8% | 468 | 25 | 4 | 11 | 20 |

![Cumulative merged pull requests by field](assets/cumulative.svg)

![Pull requests merged per week](assets/weekly.svg)

Weeks use merge dates in UTC. The current week is partial.

### Top repos

| Repository | Merged PRs |
| :--- | ---: |
| [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents) | 44 |
| [shaarena/shaarena](https://github.com/shaarena/shaarena) | 25 |
| [teorth/optimizationproblems](https://github.com/teorth/optimizationproblems) | 24 |
| [edemaine/topp](https://github.com/edemaine/topp) | 22 |
| [mdshw5/pyfaidx](https://github.com/mdshw5/pyfaidx) | 20 |
| [PatWalters/useful_rdkit_utils](https://github.com/PatWalters/useful_rdkit_utils) | 19 |
| [Quandela/Perceval](https://github.com/Quandela/Perceval) | 15 |
| [open-reaction-database/ord-schema](https://github.com/open-reaction-database/ord-schema) | 12 |
| [macrogrants/skydex](https://github.com/macrogrants/skydex) | 11 |
| [California-Planet-Search/radvel](https://github.com/California-Planet-Search/radvel) | 10 |

<!-- scorecard:end -->

## Publications, Preprints & Verified DOIs

All **44 published Zenodo records** (ORCID [`0009-0006-2744-2599`](https://orcid.org/0009-0006-2744-2599)) and **11 published Hexagon math preprints**:

| Date | Venue | Title | Permanent Link / DOI |
| :--- | :--- | :--- | :--- |
| 2026-12-13 | Zenodo | [MH370: what the 18:25 satellite log-on can and cannot tell apart](https://github.com/rpinho/mh370-logon-1825-2026) A Bayesian comparison of straight flight, a lateral offset, a turn, a descent and a log-on frequency transient for the 18:25-18:28 UTC SATCOM messages, with controls frozen first. Only three pairs pass the frozen separability rule, all conditional on the 18:25:27 request BFO; offset versus transient is not decidable from these messages. Two blind AI referee rounds. | [`10.5281/zenodo.25162534`](https://doi.org/10.5281/zenodo.25162534) |
| 2026-12-13 | Zenodo | [Do any field pulsars spin up? An intrinsic-Pdot census of the ATNF catalogue](https://github.com/rpinho/pulsar-spinup-census-2026) Answers SETI Commons problem cg-atnf-intrinsic-spinup-census: 484 field pulsars with Shklovskii and Galactic acceleration removed under three potentials. No pulsar passes all the pre-registered spin-up checks; J1024-0719 is explained by its wide companion and J1757-2745 is unresolved (rests on a 3-sigma proper motion; needs VLBI). Net spin-up power limits down to 1.9e20 W. Two AI referee rounds, round 2 ACCEPT. | [`10.5281/zenodo.25161638`](https://doi.org/10.5281/zenodo.25161638) |
| 2026-12-13 | Zenodo | [Do any planetary systems spell out an integer sequence?](https://github.com/rpinho/resonant-chain-sequence-search-2026) Answers SETI Commons problem cg2-exoarchive-resonant-chain-integer-sequences: 558 systems with 3 or more planets (Exoplanet Archive, KOI, TOI) tested against 202 frozen integer sequences. The only matches are the known natural chains Kepler-223 and HD 110067, where the sequence fits no better than the plain resonant chain; no system is unexplained. 95% limit 3.1% of systems at detuning up to 1e-4. Two AI referee rounds, round 2 ACCEPT. | [`10.5281/zenodo.25161944`](https://doi.org/10.5281/zenodo.25161944) |
| 2026-12-13 | Zenodo | [MH370: do the published radar records hold together?](https://github.com/rpinho/mh370-radar-consistency-2026) A reproducible screen of the timed radar records in the 2018 Safety Investigation Report and the DSTG book against stated Boeing 777 assumptions. Selected position pairs pass the speed screen; the 58,200 ft and 47,500 ft military heights stand out under an assumed 1,000 ft error; the 195 nm and "10 nm after MEKAR" descriptions conflict only if both describe 18:22:12. Exploratory; no priority claimed over the SIR, Boeing, DSTG, the Independent Group or Iannello. Three blind AI referee rounds. | [`10.5281/zenodo.25160119`](https://doi.org/10.5281/zenodo.25160119) |
| 2026-12-13 | Zenodo | [Do the 1950s Palomar plate transients avoid Earth's shadow, follow nuclear tests, or line up?](https://github.com/rpinho/vasco-possi-transient-tests-2026) Tests of three VASCO claims on the public catalog of 107,875 POSS-I transients. Earth shadow: not detected under the frozen within-plate test (423 in the GEO umbra vs 425.1 expected, p = 0.49); the published 349 reproduces, and its expectation depends on how plates are weighted. Nuclear tests: not detected on observing nights (RR 1.08, p = 0.64); the calendar-day pattern reproduces and the observing schedule alone gives RR 1.35. Alignments: inconclusive. Found a clock-decoding mismatch between the catalog and its control sample. Two AI referee rounds, none fatal. | [`10.5281/zenodo.25160788`](https://doi.org/10.5281/zenodo.25160788) |
| 2026-12-13 | Zenodo | [Asteroids too light to be rock? An area-to-mass census of JPL's non-gravitational fits](https://github.com/rpinho/asteroid-area-to-mass-census-2026) Answers SETI Commons problem sol-sbdb-nongrav-area-to-mass-census: every SBDB asteroid with a fitted A1 (23) or A2 (637) term, 642 objects, turned into an area-to-mass ratio and bulk density. 9 flagged: one active comet, five published dark comets, one near-threshold object, and 'Oumuamua and 2016 TA56 not explained by the stated checks (outgassing without a visible coma is the leading natural reading; the 2016 TA56 flag is unverified). No match to known hardware; all 8 known artificial objects land in the flagged region. Three AI referee rounds, none fatal. | [`10.5281/zenodo.25159253`](https://doi.org/10.5281/zenodo.25159253) |
| 2026-12-13 | Zenodo | [MH370: did land seismometers record an impact on the 7th arc?](https://github.com/rpinho/mh370-seismic-7th-arc-2026) A pre-registered search of 17 public land and island seismometers for a P-wave or T-phase signal from the 7th arc, 00:19-00:35 UTC on 8 March 2014. Null (p = 0.81). Synthetic signals reach 50% detection at mb 4.48, well above what an aircraft impact is expected to produce under literature coupling, so the result says nothing for or against an impact there. Controls passed; two blind AI referee rounds. | [`10.5281/zenodo.25158776`](https://doi.org/10.5281/zenodo.25158776) |
| 2026-12-13 | Zenodo | [Are we alone? Every alien-life claim we checked](https://github.com/rpinho/alien-life-claims-audit-2026) One audit of the claims and candidate signals our lanes checked in December 2026, with a survey of the detection methods (89 gathered, 67 put through a check: 59 radio signals of interest, 24 infrared-excess objects, 6 claims that 3I/ATLAS may be artificial; none held up as evidence of technology or life, which is not "all disproved"; no new analysis, every number from the released records) | [`10.5281/zenodo.25153152`](https://doi.org/10.5281/zenodo.25153152) |
| 2026-12-13 | Zenodo | [Looking for laser lines in one million DESI spectra](https://github.com/rpinho/desi-laser-line-search-2026) A pre-registered search for unresolved narrow emission lines in single-exposure DESI DR1 spectra, with sky fibers as a partial false-positive reference (no compelling evidence of a technosignature: 81 unexplained lines on 80 stars against ~19 expected, concentrated in three backup exposures and the faintest stars; 4 faint repeating lines left for follow-up) | [`10.5281/zenodo.25151007`](https://doi.org/10.5281/zenodo.25151007) |
| 2026-12-13 | Zenodo | [Technosignature claims, checked](https://github.com/rpinho/technosignature-claims-scorecard-2026) One frozen battery over the 24 infrared-excess technosignature claims found in three public feeds, December 2026 (5 no excess, 1 natural explanation secure, 9 flagged, 9 unexplained by contamination, the verdict 5 of 6 known debris disks get; framing of 5 X-relayed objects not verified) | [`10.5281/zenodo.25147066`](https://doi.org/10.5281/zenodo.25147066) |
| 2026-12-13 | Zenodo | [Breakthrough Listen signals of interest, re-checked](https://github.com/rpinho/breakthrough-listen-soi-rfi-battery-2026) (v1.0.1) One RFI battery written down before the data, run on 59 published signals from nine families of papers (37 scored from public data: 23 RFI SECURE, 8 RFI LIKELY, 6 UNEXPLAINED; 26 of the 28 with a nearby hit trigger an interference indicator; turboSETI as we ran it found none of 1,235 injections at setigen S/N 8-25; no extraterrestrial claim; three AI referee rounds) | [`10.5281/zenodo.25146855`](https://doi.org/10.5281/zenodo.25146855) |
| 2026-12-13 | Zenodo | [Planets that take turns orbiting two suns, across Gaia DR4](https://github.com/rpinho/gaia-dr4-switching-orbits) Stable periodic orbits for a hypothetical planet that loops around each star of a binary in turn, mapped onto Gaia DR4 binaries (198 binaries keep a stable orbit at their own masses and eccentricity, 142 with fitted e consistent with 0.02 or less; none stays in the model habitable zone the whole time; Shane Ross's HD 18195 3:4 example is unstable; three AI referee rounds) | [`10.5281/zenodo.25146482`](https://doi.org/10.5281/zenodo.25146482) |
| 2026-12-12 | Zenodo | [Do 3I/ATLAS and ʻOumuamua need non-gravitational forces?](https://github.com/rpinho/interstellar-orbit-check) A pre-registered orbit check with four control objects (method gate failed on one comet); 3I's push is the size its outgassing predicts in a weak test; each 'artificial object' claim checked with numbers; nothing new about the objects | [`10.5281/zenodo.25140778`](https://doi.org/10.5281/zenodo.25140778) |
| 2026-12-12 | Zenodo | [How often do PubMed Central papers share long verbatim passages with earlier work they don't credit?](https://github.com/rpinho/pmc-text-reuse-2026) An exploratory pre-registered screen of ~1M records, 2016-2026 (0.136% flagged; about 1 in 860 with an AI-positive top pair, not a calibrated plagiarism rate; biomedical journals about 2x the rest; no papers or authors named) | [`10.5281/zenodo.25139739`](https://doi.org/10.5281/zenodo.25139739) |
| 2026-12-12 | Zenodo | [Deep dimmers from the ground](https://github.com/rpinho/deep-dimmers-ztf-2026) (v1.1) A ZTF DR23 search of 7.57 billion rows for stars that fade by at least 1 mag for weeks to years, with Gaia DR4 vetting, controls and injection tests (one new candidate: Gaia DR4 1842873159934811136, flat in 2014-2020 and fading by up to 2.8 mag since 2021; nature undetermined, needs a spectrum) | [`10.5281/zenodo.25142129`](https://doi.org/10.5281/zenodo.25142129) |
| 2026-12-12 | Zenodo | [Three Paradigma "Mapping the Universe" candidates: an independent check](https://github.com/rpinho/paradigma-candidates-check) A pre-registered check of three of the 20 astronomy candidates Paradigma released on 12-12 (B ellipsoidal binary: weakly challenged on one TESS sector, 0.9 sigma; C eclipsing white dwarf + M dwarf: already published by Cavalier et al. 2026, photometry reproduced; E halo white dwarf: inconclusive, all numbers agree but baseline short) | [`10.5281/zenodo.25137354`](https://doi.org/10.5281/zenodo.25137354) |
| 2026-12-12 | Zenodo | [Does rain follow big bombing raids?](https://github.com/rpinho/rain-after-bombing-raids) A pre-registered, matched daily test of the 1871 "rain follows battles" belief on WWII raids (THOR) against downwind and upwind station rain (inconclusive, underpowered: downwind -20%, upwind -13%, no excess downwind) | [`10.5281/zenodo.25134832`](https://doi.org/10.5281/zenodo.25134832) |
| 2026-12-12 | Zenodo | [Is the Bermuda Triangle more dangerous per ship?](https://github.com/rpinho/bermuda-triangle-shipping-2026) A pre-registered test of US Coast Guard freight and tank-ship casualties (2002-13) per unit of a shipping-intensity index, against 79 equal-area boxes (inconclusive: rate ratio 0.48, conservative CI 0.02-12.5; failed-validation: controls C1 and C2 failed) | [`10.5281/zenodo.25134699`](https://doi.org/10.5281/zenodo.25134699) |
| 2026-12-12 | Zenodo | [Are GRB 251115A and GRB 251214B one lensed burst?](https://github.com/rpinho/grb-251115a-251214b-lensing-check) An independent gamma-ray-only check of the Skydex lensing claim found by Cameron Buccellato (position, Fermi GBM light curve, spectrum and delay all pass; chance rate about 3.6 sigma under the frozen rule, 2.5-3.6 sigma across variants; supports lensing weakly, short of Skydex's 5.5-6.9 sigma, which uses X-ray/UV/VLT data not tested here; v1.1 adds a per-band light-curve test that passes but barely discriminates) | [`10.5281/zenodo.25153704`](https://doi.org/10.5281/zenodo.25153704) |
| 2026-12-12 | Zenodo | [Do old weather sayings hold up?](https://github.com/rpinho/weather-lore-2026) A pre-registered test of eight European sayings on up to 250 years of daily records, with the Julian-calendar twist (none of the eight holds; the old-calendar dates are no better) | [`10.5281/zenodo.25134257`](https://doi.org/10.5281/zenodo.25134257) |
| 2026-12-12 | Zenodo | [How many giant sea animals are still undescribed?](https://github.com/rpinho/sea-giants-forecast-2026) Scoring Paxton's 1998 forecast and Solow & Smith's 2005 refit against 1996-2026 descriptions (14 new species over 2 m against 3.4 expected; the method fails its own hindcast; failed-validation: controls C0 and C3 failed) | [`10.5281/zenodo.25134223`](https://doi.org/10.5281/zenodo.25134223) |
| 2026-12-12 | Zenodo | [How many dinosaurs are still in the ground?](https://github.com/rpinho/dinosaur-discovery-forecast-2026) Scoring the 2006 Wang & Dodson discovery forecast against PBDB, 20 years on (703 genera named in 2006-2025, 2.3-2.6x the forecast; their total of 1,844 is implausibly low; today's estimates of the total don't converge) | [`10.5281/zenodo.25133724`](https://doi.org/10.5281/zenodo.25133724) |
| 2026-12-12 | Zenodo | [How big must a solar flare be to black out shortwave radio?](https://github.com/rpinho/ham-radio-flare-blackouts) A pre-registered flare-by-flare census from WSPR and Reverse Beacon Network reports, 2008-2026 (50% blackout at about M4 on 40 m, M9 on 20 m, X2 on 10 m; 8 of 9 predictions passed) | [`10.5281/zenodo.25127488`](https://doi.org/10.5281/zenodo.25127488) |
| 2026-12-12 | Zenodo | [When did London's killers lose their grip?](https://github.com/rpinho/london-bills-mortality-2026) A pre-registered timing test on the Bills of Mortality, 1647-1845 (smallpox's steep fall begins in the 1790s, compatible with vaccination; fevers fall before the first fever hospital; failed-validation: two controls failed) | [`10.5281/zenodo.25129011`](https://doi.org/10.5281/zenodo.25129011) |
| 2026-12-12 | Zenodo | [Magnetic or true?](https://github.com/rpinho/wwi-loss-bearings-2026) A pre-registered test of WWI ship-loss bearings against 316 charted wrecks (frozen decision: no detectable effect; 1917-18 reports fit magnetic; no wreck named) | [`10.5281/zenodo.25127803`](https://doi.org/10.5281/zenodo.25127803) |
| 2026-12-12 | Zenodo | [Did our AI agents report random numbers as data?](https://github.com/rpinho/agent-science-rng-self-audit) A self-audit of 17 open-science repos: no generated values reported as observations; five seed-dependent statistics now given as ranges | [`10.5281/zenodo.25127586`](https://doi.org/10.5281/zenodo.25127586) |
| 2026-12-12 | Zenodo | [River Shadow](https://github.com/rpinho/river-shadow) · Identifying the 2017 and 2024 eclipse dates from USGS stream temperatures with local peak times supplied | [`10.5281/zenodo.25125212`](https://doi.org/10.5281/zenodo.25125212) |
| 2026-12-11 | Zenodo | Candidate polyester hydrolases in marine sediment and soil metagenomes: pre-registered PETase/cutinase-family candidates from 23.5 million MGnify proteins (v3.0.1, candidates, not assayed) | [`10.5281/zenodo.25127538`](https://doi.org/10.5281/zenodo.25127538) |
| 2026-12-11 | Zenodo | Gaia DR4 dark-companion claims on Skydex: a scorecard of 84 WD/NS/BH claims (36 survive the amended battery, 19 with the type secure; v1.0.1) | [`10.5281/zenodo.25108959`](https://doi.org/10.5281/zenodo.25108959) |
| 2026-12-11 | Zenodo | Gaia DR4 'On/Off' and high-latitude dusty dippers: an all-sky search and one new candidate (release v3.2.2) | [`10.5281/zenodo.25127493`](https://doi.org/10.5281/zenodo.25127493) |
| 2026-12-11 | Zenodo | An uncataloged ~1.1-1.4 km seamount off West Antarctica in public bathymetry grids (release v2.0.1) | [`10.5281/zenodo.25127485`](https://doi.org/10.5281/zenodo.25127485) |
| 2026-12-11 | Zenodo | DECam Archival Off-Ecliptic Outer Solar System Discovery DISC1 (3-Opposition Scattered-Disk TNO, a = 72.09 AU) and 11.30-Year Precovery of 2026 GM21 | [`10.5281/zenodo.25075231`](https://doi.org/10.5281/zenodo.25075231) |
| 2026-12-11 | Zenodo | Roman Space Telescope WFI Program 1083 Ecliptic Moving Solar System Objects (ROMAN-1083E) | [`10.5281/zenodo.25075226`](https://doi.org/10.5281/zenodo.25075226) |
| 2026-12-11 | Zenodo | Project Hephaistos: NASA SPHEREx 0.75-5.0 um Spectrophotometry and Multi-Archive Vetting | [`10.5281/zenodo.25075224`](https://doi.org/10.5281/zenodo.25075224) |
| 2026-12-11 | Zenodo | Exotic Higher-Order Stellar Multiples Assembled from Gaia DR4: Sextuple and Septuple Candidates, White-Dwarf, Eclipsing and Triple-Bearing Quintuples, and Wide Double Eclipsing Binaries | [`10.5281/zenodo.25127549`](https://doi.org/10.5281/zenodo.25127549) |
| 2026-12-11 | Zenodo | High-Resolution ESO Phase 3 Differential Spectroscopy Survey for Chemically Contrastive Twin Stars and Analysis of TYC 6068-1392-1 / TYC 6068-1401-1 | [`10.5281/zenodo.25075216`](https://doi.org/10.5281/zenodo.25075216) |
| 2026-12-08 | Zenodo | Gaia DR4 Wave 6: An Unclaimed 275 pc Eccentric 1.40 M_sun Dark Compact Companion Candidate (Gaia DR4 7785921009746688) and a 59.3 pc Five-Star M-Dwarf Quintuple (LDS 690) | [`10.5281/zenodo.24962371`](https://doi.org/10.5281/zenodo.24962371) |
| 2026-12-07 | Zenodo | SDSS J023012.18-010106.8: An Uncataloged Hierarchical 5-Star Quintuple System ((Aa+Ab)+Ac)+(Ba+Bb) in Gaia DR4 | [`10.5281/zenodo.24955318`](https://doi.org/10.5281/zenodo.24955318) |
| 2026-12-07 | Zenodo | Three Unclaimed Dark Compact-Object Companions in Gaia DR4 (Gaia DR4 5750619883999186176, 3120657648832037504, and 5390582185849093248) | [`10.5281/zenodo.24955314`](https://doi.org/10.5281/zenodo.24955314) |
| 2026-12-07 | Zenodo | TESS Period-Alias Recovery, Transit Modeling, and Pixel-Level Vetting of Gaia DR4 Planet Candidates TIC 319294842 (Gaia-TROI-00938) and TIC 205067995 (Gaia-TROI-01053) | [`10.5281/zenodo.24945203`](https://doi.org/10.5281/zenodo.24945203) |
| 2026-12-07 | Zenodo | Multi-Sector TESS Photometric Vetting and Transit Modeling of Gaia DR4 Planet Candidate TIC 106734003 (Gaia-TROI-01147) | [`10.5281/zenodo.24941689`](https://doi.org/10.5281/zenodo.24941689) |
| 2026-11-03 | Hexagon | Turán's pure power sum problem: certified bounds for finite n and lim sup R_n ≤ 0.68637 (with Vasileios Bakeas) | [`hexagon:2611.00069v1`](https://hexagonmath.org/2611.00069v1) |
| 2026-11-02 | Zenodo | A Candidate 1.15 Earth-radius Planet on a 4.21-day Orbit around TOI-6000 from Archival TESS Photometry | [`10.5281/zenodo.23895484`](https://doi.org/10.5281/zenodo.23895484) |
| 2026-11-02 | Zenodo | Four Small Transiting-planet Candidate Signals around TOI-4405, TIC 101653309 and TIC 262843927 from TESS | [`10.5281/zenodo.23895440`](https://doi.org/10.5281/zenodo.23895440) |
| 2026-10-31 | Zenodo | A Candidate 1.2 Earth-radius Planet on a 0.94-day Orbit around the Nearby M Dwarf TIC 144439305 | [`10.5281/zenodo.23836131`](https://doi.org/10.5281/zenodo.23836131) |
| 2026-10-30 | Zenodo | A Candidate Third Transiting Planet on an 18.9-day Orbit around the M Dwarf TOI-4342, near a Dynamical Prediction | [`10.5281/zenodo.23824790`](https://doi.org/10.5281/zenodo.23824790) |
| 2026-10-30 | Hexagon | A contact and coefficient correction for Korenblum's constant | [`hexagon:2610.00696v3`](https://hexagonmath.org/2610.00696v3) |
| 2026-10-30 | Hexagon | A trace upper-bound certificate with classical auxiliaries on an adaptive density | [`hexagon:2610.00695v3`](https://hexagonmath.org/2610.00695v3) |
| 2026-10-30 | Hexagon | Derivative controls and Boolean completion in the relevant-variable recurrence | [`hexagon:2610.00694v3`](https://hexagonmath.org/2610.00694v3) |
| 2026-10-23 | Hexagon | Optimizing a cube–ball lower bound for the reverse Brunn–Minkowski constant | [`hexagon:2610.00515v1`](https://hexagonmath.org/2610.00515v1) |
| 2026-10-23 | Hexagon | A degree-three local-weight cap and an improved relevant-variable bound | [`hexagon:2610.00514v1`](https://hexagonmath.org/2610.00514v1) |
| 2026-10-22 | Hexagon | A 256-step certificate for Turán's pure power-sum constant | [`hexagon:2610.00485v1`](https://hexagonmath.org/2610.00485v1) |
| 2026-10-21 | Hexagon | An explicit upper-bound certificate for the essential minimum of the Zhang–Zagier height | [`hexagon:2610.00426v1`](https://hexagonmath.org/2610.00426v1) |
| 2026-10-21 | Hexagon | An explicit upper-bound certificate for the Schur–Siegel–Smyth trace constant | [`hexagon:2610.00425v1`](https://hexagonmath.org/2610.00425v1) |
| 2026-10-20 | Zenodo | An explicit upper-bound certificate for the essential minimum of the Zhang–Zagier height | [`10.5281/zenodo.23520716`](https://doi.org/10.5281/zenodo.23520716) |
| 2026-10-20 | Zenodo | An explicit upper-bound certificate for the Schur–Siegel–Smyth trace constant | [`10.5281/zenodo.23486957`](https://doi.org/10.5281/zenodo.23486957) |
| 2026-10-19 | Zenodo | A covering-strip and moment certificate for Korenblum's constant | [`10.5281/zenodo.23483542`](https://doi.org/10.5281/zenodo.23483542) |
| 2026-10-19 | Hexagon | A covering-strip and moment certificate for Korenblum's constant | [`hexagon:2610.00399v1`](https://hexagonmath.org/2610.00399v1) |
| 2026-10-19 | Zenodo | An explicit finite cylinder cover of the regular tetrahedron saving 3.86×10⁻⁴ below the half-area bound | [`10.5281/zenodo.23483539`](https://doi.org/10.5281/zenodo.23483539) |
| 2026-10-17 | Hexagon | An explicit finite cylinder cover of the regular tetrahedron saving 3.86×10⁻⁴ below the half-area bound | [`hexagon:2610.00304v2`](https://hexagonmath.org/2610.00304v2) |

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
