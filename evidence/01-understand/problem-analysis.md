# DataSentinel AI problem analysis

**Stage 1 · Understand**

**Recommendation.** Build for the engineer on call for one tabular batch-scoring pipeline. Given a reference batch and an incoming batch, run deterministic quality and drift checks and produce an incident brief whose factual statements can be traced to the saved results. Use seeded synthetic incidents for acceptance tests and UCI Bike Sharing for a realistic replay. The scope and release targets below are proposals for owner approval.

## 1. Why deployed ML systems need data monitoring

**Verified findings.** A serving pipeline can keep returning predictions when feature inputs are broken. Google's production data-validation paper describes serving features silently disappearing from logs when a backend changed their format. Google's practitioner guidance also reports that differences between training and serving can degrade performance and recommends monitoring them explicitly. Input monitoring can surface failures before the team has enough outcomes to measure model error. [Google Research, Data Validation for Machine Learning](https://research.google/pubs/data-validation-for-machine-learning/) · [MLSys paper, production examples](https://proceedings.mlsys.org/paper_files/paper/2019/file/928f1160e52192e3e0017fb63ab65391-Paper.pdf#page=9) · [Google Rules of ML, training-serving skew](https://developers.google.com/machine-learning/guides/rules-of-ml#training-serving-skew) · [Evidently monitoring overview](https://docs.evidentlyai.com/docs/platform/monitoring_overview)

**Interpretation for DataSentinel.** Quality checks ask whether data meets a declared contract. Drift checks ask whether a distribution changed relative to a named reference window. Either result can direct investigation. A detected input shift establishes a change in the measured input distribution. Assessing model impact needs outcome data or an explicitly qualified performance estimate. Concept drift, a change in the relationship between inputs and outcomes, can occur while the measured input distributions remain stable. [TensorFlow Data Validation guide](https://www.tensorflow.org/tfx/guide/tfdv) · [NannyML performance estimation assumptions](https://nannyml.readthedocs.io/en/main/how_it_works/performance_estimation.html)

## 2. Failure scenarios

These examples illustrate the signals an operator would see. The incident descriptions are illustrative unless explicitly attributed to a source.

| Scenario | Observable signal | Proposed interpretation or response |
| --- | --- | --- |
| Upstream field rename or incompatible type change | Required column absent, or values fail the configured type check | Flag a contract violation and skip drift on the affected feature with a reason. Inspect the source schema or transformation. |
| Join or upstream service failure | Missing rate spikes or a default fills the column | Flag missingness or a violated range. A valid-looking sentinel may surface as drift, so inspect the upstream join and fallback logic. |
| Partial load, empty export, or replayed batch | Unexpected row count, empty input, or duplicate keys | Inspect the load. An empty or malformed file gets an explicit status. Business-specific volume and key checks can follow the MVP. |
| Training-serving skew | Feature values or distributions differ between the training and serving paths | Compare preprocessing and source definitions. The MVP can compare supplied batches, while per-record parity checks require matched records and both paths. |
| Valid population or seasonal change | Numeric distributions shift or known category proportions change with valid schema | Flag the shift and show the reference window. Check calendar, cohort, and pipeline changes before attributing a cause. |
| New category appears | A level violates the configured allowed set or is absent from the reference | Separate configured invalid values from previously unseen but allowed values. Show category turnover through the distribution check. |
| Joint shift or changed relationship with outcome | Individual feature marginals can look stable | Joint shift requires joint analysis. Assessing concept drift needs outcomes in typical cases. These are outside the proposed release. |

[TensorFlow Data Validation guide, schema and drift checks](https://www.tensorflow.org/tfx/guide/tfdv) · [Google production data-validation paper](https://research.google/pubs/data-validation-for-machine-learning/) · [NannyML, limitations of univariate detection](https://nannyml.readthedocs.io/en/stable/how_it_works/multivariate_drift.html) · [Evidently, interpreting drift in production](https://www.evidentlyai.com/blog/ml-monitoring-data-drift-how-to-handle)

## 3. Target users and pain points

**Verified context.** Whylogs documents use cases for ML engineers, data engineers, and data scientists. NannyML is aimed at data scientists monitoring deployed tabular models, including cases with delayed targets. These sources establish that the roles are relevant to this tooling. Demand for this specific workflow remains a product hypothesis. [Whylogs project README](https://github.com/whylabs/whylogs) · [NannyML introduction](https://nannyml.readthedocs.io/en/main/landing_page.html)

| Proposed user | Pain to validate | Job in an incident |
| --- | --- | --- |
| Primary: ML engineer or solo model owner with scheduled tabular scoring | A scoring job succeeds, but outcomes are delayed and the owner must inspect feature data across scripts and reports | Find the affected feature and comparison window, see the evidence, and decide what to inspect first. |
| Secondary: Data engineer owning the upstream pipeline | The handoff omits the failed contract, measured value, or affected batch | Reproduce the finding and inspect the relevant source, join, or schema change. |
| Secondary: Data scientist responsible for model quality | The alert cannot establish whether prediction quality changed | Compare against later labels and consider whether the shift is expected for the time window. |

**Validation proposal.** Walk one or two people who support a batch pipeline through a sample incident once the prototype exists. Ask which evidence they would need to route it, what they would investigate next, and which tools they already use. Treat feedback as qualitative. A test using only the developer's own review leaves user demand unvalidated.

## 4–5. Existing solutions and fit

Primary documentation and project repositories were available. These are documented capabilities and workflow trade-offs. Products were not installed or benchmarked during this session.

| Solution | Verified capabilities | Limitation or trade-off for this workflow |
| --- | --- | --- |
| **Evidently AI** | Python reports and tests cover dataset quality, feature drift, and predictive model evaluation. The platform documents dashboards and batch monitoring. Evidently also documents summaries and plots for investigating incidents. | Its drift preset drops nulls and recommends separate quality checks for missingness. The documented batch monitoring path uses a job in the user's infrastructure to calculate reports. Its investigation features make it the closest comparison for testing the value of a shorter incident brief. [Drift preset](https://docs.evidentlyai.com/metrics/preset_data_drift) · [Data Summary preset](https://docs.evidentlyai.com/metrics/preset_data_summary) · [Monitoring workflow](https://docs.evidentlyai.com/docs/platform/monitoring_overview) · [ML monitoring and debugging](https://www.evidentlyai.com/ml-monitoring) |
| **WhyLabs and whylogs** | `whylogs` produces statistical profiles and supports constraints. WhyLabs Observe documentation describes monitors for distribution drift, quality, and performance with configurable baselines and notifications. WhyLabs announced it was discontinuing operations and published the platform source. | Profile-based analysis is designed around summaries, so a row-level investigation needs access to the source data. The standalone profiling library and the released platform have different integration needs. Current hosted availability, support, and full parity between historical service docs and the source release were not independently tested. [whylogs](https://github.com/whylabs/whylogs) · [Monitor Manager](https://docs.whylabs.ai/docs/monitor-manager/) · [Founders' announcement](https://whylabs.ai/blog/posts/introducing-whylabs-a-leap-forward-in-ai-reliability) · [Platform source](https://github.com/whylabs/whylabs-oss) |
| **NannyML** | The Python library offers univariate drift, PCA-based multivariate drift, and checks for missing and unseen values. CBPE estimates classification performance and DLE estimates regression performance when current outcomes are unavailable. | CBPE assumes calibrated probabilities, adequate samples, and no concept drift. DLE also assumes no concept drift and adequate reference coverage of relevant input regions. These methods address a different need from simply comparing feature batches and reporting what changed. [Univariate drift](https://nannyml.readthedocs.io/en/main/how_it_works/univariate_drift_detection.html) · [Multivariate drift](https://nannyml.readthedocs.io/en/stable/how_it_works/multivariate_drift.html) · [Missing values](https://nannyml.readthedocs.io/en/main/tutorials/data_quality/missing.html) · [Unseen values](https://nannyml.readthedocs.io/en/main/tutorials/data_quality/unseen.html) · [Performance estimation](https://nannyml.readthedocs.io/en/main/how_it_works/performance_estimation.html) |
| **Great Expectations** | GX Core offers declarative Expectations, reusable suites, Checkpoints, Actions, and Data Docs. Its distribution checks include KL divergence against a configured reference partition. The Core changelog records the shutdown of GX Cloud, with non-cloud contexts continuing to work. | The documented Core workflow is organized around validating declared expectations. It can validate a distribution, while the documented KL example requires an expected partition and threshold. Scheduled validation uses an external orchestrator. [GX Core overview](https://docs.greatexpectations.io/docs/core/introduction/gx_overview/) · [Distribution Expectations](https://docs.greatexpectations.io/docs/reference/learn/data_quality_use_cases/distribution/) · [GX Core changelog](https://docs.greatexpectations.io/docs/core/changelog/) |

## 6. Potential differentiation

**Product hypothesis.** A shareable, evidence-linked incident brief can shorten the first minutes of triage for a small batch ML team. A single command would save both machine-readable findings and a human-readable handoff. Each material observation would identify the batch, feature, measured value, threshold, and evidence ID. The brief would call out checks that could not run, label possible causes as hypotheses, and suggest a concrete read-only check for the operator.

An LLM would organize the handoff by selecting and ordering validated findings and suggested follow-ups. The renderer would fill metrics, units, and comparison windows directly from the evidence. The comparison established overlap in investigation features, so the proposed distinction is convenience and traceability for this specific workflow. Test that hypothesis by comparing time and correctness on the same incident with the brief and with the underlying metrics report. Counterbalance task order across reviewers if available and use equivalent incidents to limit recall effects.

## 7. Proposed MVP for 60 hours

**Scope.** One Python CLI, one tabular schema, and one reference/current CSV pair per invocation. No model training is required for the demonstration. Detection works offline. Include one optional AI explanation backend and an offline deterministic renderer. Defer streaming, a web dashboard, authentication, paging integrations, historical storage, multivariate and concept drift detection, performance estimation, and automated remediation.

1. **Read and validate.** Use explicit column types and opt-in allowed values and numeric bounds. Check required columns, type validity, missing-rate limits, and configured ranges or categories. Reject unreadable or empty batches and make failed or skipped feature checks visible. Label the reference and current windows in the run configuration.
2. **Compare feature distributions.** Use the two-sample Kolmogorov–Smirnov D-statistic for numeric columns and total variation distance across the union of normalized category frequencies for categorical columns. Use configured practical thresholds, calibrated on separate synthetic batches, with an initial minimum of 100 usable values in each batch per feature. Report missingness independently. Skip drift on invalid features or inadequate samples. Treat thresholds as demo defaults. [NannyML, KS statistic and univariate comparisons](https://nannyml.readthedocs.io/en/main/how_it_works/univariate_drift_detection.html)
3. **Save evidence.** Emit JSON with baseline and current identifiers, input/config identifiers for reproduction, check version, feature ID, metric, value, threshold, usable counts, and check status with skip reason. Write a Markdown brief with links via stable finding IDs. Include clear clean, incident, and invalid-input outcomes.
4. **Generate the handoff.** Pass allowlisted aggregate fields and neutral feature IDs to a single approved explanation backend. The model returns finding IDs in priority order and approved hypothesis or follow-up IDs. Reject unknown IDs, omission of required high-priority findings, or invalid output, and render the deterministic brief on refusal, timeout, or missing credentials. Report the explanation mode. Render measured facts from JSON and keep hypotheses visibly separate. No raw rows or arbitrary CSV strings enter the prompt.

| Work | Hours |
| --- | ---: |
| Acceptance cases, inputs, and evidence contract | 6 |
| CLI parsing and quality checks | 12 |
| Two drift metrics, thresholds, and skips | 10 |
| Evidence artifacts, brief, and one explanation backend | 12 |
| Fixtures, tests, and public replay | 12 |
| Demo instructions, user walkthrough, and contingency | 8 |
| **Total** | **60** |

**Planning assumptions.** The 60 hours are the total project ceiling. Count Stage 1 research and subsequent planning against the first budget line and adjust the remaining estimates using actual time spent. The estimate assumes a single schema, small local files, and access to one approved explanation backend. Under schedule pressure, reduce the public replay to one comparison and cut optional polish. Keep the seeded demo, automated checks, and grounded explanation path.

## 8. Proposed measurable success criteria

These are release targets. No test or benchmark results are available yet.

| Area | Proposed release gate |
| --- | --- |
| Quality and guardrails | Separate fixtures for missing column, incompatible type, missing-rate spike, out-of-range values, disallowed categories, and malformed or empty input yield the expected status and reason. Drift is skipped for affected invalid features and for samples below the minimum, with explicit reasons. |
| Drift detection and alert noise | After freezing configuration on calibration data, use 20 held-out seeds per scenario with 1,000 rows per batch. Using known numeric and categorical shifts large enough to be actionable in the demo, detect the expected feature in at least 19 of 20 runs for each drift scenario. Permit incidents in at most 1 of 20 clean runs at the batch level. Publish generation parameters, seed lists, counts, and thresholds. |
| Grounding and fallback | Every rendered measured fact matches a metric and finding ID in the run JSON. Every required high-priority finding appears. Test bad IDs, omitted findings, a timeout, and missing credentials. Invalid or unavailable AI output produces a usable fallback with a visible mode. With an approved backend, one real AI-assisted run must pass the same checks for the AI feature to count as demonstrated. |
| Reproducibility and runtime | Repeating a fixed input and configuration yields identical check evidence, excluding volatile metadata. Record three runs on the developer's machine. Target a median of at most 10 seconds for two local CSVs of 10,000 rows and up to 20 monitored columns, excluding model calls. |
| Usability | With the environment ready, a reviewer can follow the README to generate a demo brief within five minutes, then correctly identify the affected feature, threshold and measured value, and one appropriate follow-up within two minutes. Record observed times and errors. The report-vs-brief comparison is exploratory, with no general market claim based on a small sample. |

## 9. Technical risks and mitigations

| Risk | Proposed mitigation |
| --- | --- |
| Alerts caused by seasonality, batch size, or threshold tuning to the demo | Record reference windows, use similarly composed windows where possible, show sample sizes and effect sizes, and freeze configuration before running held-out seeds. Treat public replay shifts as observations. |
| Invalid types or missing values create misleading drift results | Run quality gates before drift, track missingness separately, and mark affected or underpowered comparisons as skipped. Document how values become eligible for each metric. |
| Univariate checks miss correlation changes, subtle subgroup changes, or concept drift | State coverage in the brief. Include one synthetic case with unchanged marginals and a changed joint distribution to demonstrate the boundary. Route impact assessment to a separate review when outcomes are available. |
| Fluent but unsupported causal claims | Let the model select only validated finding and follow-up IDs. Render factual statements deterministically and describe causal hypotheses as possible checks. Test fallback behavior when validation fails. |
| Sensitive data reaches logs or a model provider | Use only approved public or synthetic data. Send allowlisted aggregate scalars and neutral IDs, omit raw samples and free text, and use an offline fallback. Keep credentials outside the repository. |
| Scope growth or provider unavailability | Freeze CLI and artifact scope, time-box the optional backend, and keep detection and fallback independent of provider access. Record backend-dependent acceptance as pending if no approved backend is available. |

## 10. Evaluation datasets

| Dataset | Proposed use | Ground truth and caveats |
| --- | --- | --- |
| **Seeded synthetic batch data** | Primary acceptance suite. Generate bounded numeric features and low-cardinality categories. Use independent draws for stable batches and inject one fault at a time, plus one mixed incident. | Record generator version, seeds, affected features, injection rates, shifts, and expected statuses in a manifest. Suggested positive drift cases are a controlled numeric location shift within valid bounds and category reweighting with the same allowed vocabulary. A synthetic joint-only shift provides a coverage check. |
| **UCI Bike Sharing** | Public demonstration of hourly 2011–2012 Capital Bikeshare counts with calendar and weather features. Use `hour.csv`, sort by date and hour, and predeclare comparable reference/current windows for a stable candidate and seasonally different windows for an exploratory comparison. | UCI documents CC BY 4.0 and provides a citation. Use weather/calendar predictors and exclude `cnt`, `casual`, and `registered` from monitored inputs because the counts describe the outcome. Use the unmodified replay for realism and a documented injected copy for known incidents. A naturally different window carries no incident labels. [UCI Bike Sharing, files, fields, and license](https://archive.ics.uci.edu/dataset/275/bike%2Bsharing%2Bdataset) |

## Owner approval requested

1. Adopt the batch ML engineer as the initial user and evidence-linked incident handoff as the product hypothesis.
2. Approve the CLI-only scope and the 60-hour work budget, including how much of the overall budget remains after planning.
3. Approve the synthetic acceptance suite, UCI Bike Sharing replay with attribution, and proposed release gates. Thresholds would be frozen after calibration and before evaluating held-out seeds.
4. Approve the explanation backend and any external processing or spend before making a model call. Confirm whether fallback-only delivery is acceptable if a real AI-assisted run remains blocked.

## Research record

Read the repository working agreements and evidence guide, consulted the linked primary sources, and drafted this analysis. Reviewed coverage against all ten research questions and checked the new file path, source URLs, and hour allocations. No user interviews, competitor executions, dataset replays, application tests, or benchmarks were performed. No datasets were downloaded. Product demand, the time estimate, and achievable release rates remain unverified until evaluated.

- Model:
- Reasoning effort:
- Human review:
