# Research evidence index

The December 2026 research collection records bounded, independently authored experiments across six public labs. All versions below link to verified release commits. They are open computational studies, not proprietary architecture disclosures or claims of external peer review.

| Lab · immutable study | Reported evidence | Verification command | Scope boundary |
| --- | --- | --- | --- |
| [Causal decision study](https://github.com/chethanvenkatesh01/decision-science-lab/blob/6f2ed651d5378b9c4fdb16d179b21b69ca7c2d9b/CAUSAL_STUDY.md) | 640 synthetic datasets; 2,880 specifications; AIPW and known-truth policy regret | `python verify_causal.py` | Discrete synthetic confounding; no real-world identification claim |
| [Forecast selection](https://github.com/chethanvenkatesh01/forecasting-research-lab/blob/81e8d09a9463074b446e7c55c42aeaff2e096497/FORECAST_SELECTION_STUDY.md) | 2,604 Census observations; 20,160 forecasts; 15,372 matured-residual intervals | `python verify_forecast_selection.py` | Revised retrospective nominal sales; no historical-vintage or foundation-model claim |
| [Generalized assignment](https://github.com/chethanvenkatesh01/constraint-optimization-lab/blob/5f05a5e0e69d47d395b7c22e854f6da39d159706/GAP_PROTOCOL.md) | 144 synthetic instances; 576 evaluations; 48 small independent exact checks | `python verify_gap_results.py --rerun` | Solver statuses and matching bounds plus primal validation; not independent dual proofs for all optima |
| [Optical-digit robustness](https://github.com/chethanvenkatesh01/applied-intelligence-benchmarks/blob/15dd30d85654439e8cf6e0a9c4669ef948702d19/RESEARCH_DIGITS.md) | 175 cells; 63,000 probability vectors; separate calibration and threshold data | `python verify_digits.py` | Reused held-out placements in five repartitions of one dataset; no LLM or writer-disjoint generalization claim |
| [Concurrent delivery](https://github.com/chethanvenkatesh01/reliable-ai-systems/blob/084ee6860d0be8b7c0eb17d67e47f06d29dedac1/EXPERIMENT_02_PROTOCOL.md) | 12 process-fault trials; 108 child processes; 15 intentional abrupt exits | Follow the study's semantic replay instructions | Local SQLite; not distributed, machine-power-loss or production reliability |
| [SEC filing vintages](https://github.com/chethanvenkatesh01/financial-document-intelligence/blob/f325d3a82f096d2e408d28e50224992229c67c0c/RESEARCH_SEC_VINTAGES.md) | 965 SEC XBRL records, 53 positive primary-filing labels, 19 designed abstentions | `python sec_vintage.py verify` | Authored regression set; retrospectively acquired formal filing dates, not intraday point-in-time data or LLM accuracy |

Each lab contains test suites; use `python -m unittest discover -v` at its repository root after following the documented environment setup. The digit and optimization studies use pinned open-source numerical packages. The other four run on the standard library. Source and license attribution travels with the experiments. No private datasets, proprietary weights, provider credentials or external paid inference are necessary.

## Verification record

The six release trees were matched to their reviewed candidates. Full GitHub CI and local Windows replays cover all 105 test methods across the six labs, including the earlier baseline regression suites, and the corresponding empirical replay gates. These counts describe distinct tests in each project, not repeated CI matrix executions. Separate agent checks examined the methods, source provenance, result semantics and limitations; this is AI-assisted engineering/reproduction, not human peer review or certification.

## Reading

[Engineering notes](https://github.com/chethanvenkatesh01/engineering-notes) connect experiment results to practical engineering choices. Seven notes are maintained; the latest three concern transaction semantics, optimization evidence and changing validation regimes.
