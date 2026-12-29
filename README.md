# Chethan Venkatesh

**Founder · AI systems architect · Applied intelligence engineer**

I work at the intersection of machine learning, decision science, optimization and enterprise computing. I build systems that turn computational methods into credible, dependable decisions—and test where those methods stop working.

Currently building **Auctorian**. My public work is a separate, independent research collection; commercial systems, customer data and proprietary research remain private.

## Selected research

A collection of reproducible experiments across six complementary disciplines. Each project has an explicit question, executable methods, baselines or controls, machine-readable results, regression tests, and an honest account of its limits.

| Research lab | What the experiments demonstrate |
| --- | --- |
| [Decision Science](https://github.com/chethanvenkatesh01/decision-science-lab) | **Causal estimation and policy quality.** 640 generated datasets, 2,880 specifications; cross-fitted AIPW under measured confounding, weak overlap and hidden confounding. Accurate average effects need not imply effective policies. |
| [Forecasting](https://github.com/chethanvenkatesh01/forecasting-research-lab) | **Models under temporal shift.** 20,160 held-out forecasts across seven public Census categories, four horizons and six methods. Validation-selected ridge beats last-value before 2020 but loses in two subsequent periods. |
| [Optimization](https://github.com/chethanvenkatesh01/constraint-optimization-lab) | **Feasibility, bounds and optimality.** 576 evaluations over 144 capacitated assignment instances; independent small-instance reference checks and arithmetic infeasibility certificates. Heuristic completion and conditional cost tell different stories. |
| [Applied Intelligence Benchmarks](https://github.com/chethanvenkatesh01/applied-intelligence-benchmarks) | **Calibration and controlled shift.** 63,000 scored probability vectors on real optical digit images. Clean-fitted calibration helps clean log loss but can worsen it under translation. |
| [Reliable AI Systems](https://github.com/chethanvenkatesh01/reliable-ai-systems) | **Failure semantics.** 12 concurrent-delivery trials with real subprocess exits and replay; atomic transactions versus intentionally defective controls, checked against exact state invariants. |
| [Financial Document Intelligence](https://github.com/chethanvenkatesh01/financial-document-intelligence) | **Evidence and temporal boundaries.** 965 factual SEC XBRL records; 72 authored regression cases, including 53 independently checked primary-statement labels. Exact-period and filing-date controls prevent the tested wrong-period and future-evidence failures. |

[**Research evidence index**](RESEARCH_INDEX.md) — immutable experiment links, verification commands, sources and limitations.

## Engineering notes

Research findings translated into engineering guidance, with experiments you can reproduce:

- [Retries are not a transaction](https://github.com/chethanvenkatesh01/engineering-notes/blob/main/05-retries-are-not-a-transaction.md) — crash recovery, commit boundaries and why a stable state can still be wrong.
- [A feasible answer is not an optimal answer](https://github.com/chethanvenkatesh01/engineering-notes/blob/main/06-feasible-is-not-optimal.md) — solver status, denominators, paired evaluations and decision evidence.
- [Validation is not a permanent property](https://github.com/chethanvenkatesh01/engineering-notes/blob/main/07-validation-is-not-a-permanent-property.md) — temporal drift, overlap and policy regret.
- [All engineering notes](https://github.com/chethanvenkatesh01/engineering-notes)

## How I work

- Make assumptions and decision objectives explicit before optimizing.
- Compare against strong, interpretable baselines and preserve negative results.
- Separate prediction, uncertainty, policy quality and operational reliability.
- Make research rerunnable with pinned environments, source attribution and CI.
- Keep public evidence distinct from claims about private or production systems.

These independent public experiments use original synthetic or attributed public data, with AI-assisted implementation and separate agent review/reproduction. They are **not** external peer-reviewed papers, frontier-model benchmarks, customer benchmarks or proof of production readiness.

**Learn openly. Build rigorously. Earn every claim.**
