# Scenario Operationalization & Decision Reproducibility Protocol v0.1

**Status:** DRAFT FOR OWNER REVIEW — not approved  
**Package:** Second Correction Package responding to A-08, A-09, A-10, A-11 and A-12  
**Applies with:** Scenario Architecture v0.2; Decision Analysis Protocol v0.1; Welfare and Rights frameworks  
**Purpose:** Make scenario assignment and policy comparison traceable, and define a fully reproducible synthetic decision test.

## 1. Scenario state is not a forecast

A **state scenario** is a structured description of conditions at a defined analytical reference point. A **transition pathway** is a hypothesized sequence of changes between states. Neither is a forecast unless a separately specified forecasting model estimates likelihood and timing.

When probabilities are not defensible:
- do not assign numerical likelihoods;
- use unweighted stress tests;
- do not average scenario outcomes as though they were expected values;
- report which decisions remain acceptable across scenarios and which depend on a particular pathway.

## 2. Operationalization record

Each dimension-state must have an operational record:

- dimension and state ID;
- construct definition and inclusion/exclusion boundaries;
- observable indicators and source IDs;
- coding rubric and evidence period;
- state assignment, analyst and date;
- confidence and alternative interpretations;
- missing or contradictory evidence;
- dependencies with other dimensions;
- reasons for mixed, uncertain or not-assessable classification;
- review trigger and version history.

Use four assignment labels:
- **Assigned:** evidence meets the stated coding rule.
- **Mixed:** evidence supports multiple state descriptors in material parts of the system.
- **Uncertain:** evidence is incomplete or conflicting such that one state cannot be assigned confidently.
- **Not assessable:** no adequate evidence or safe measurement route exists.

Do not force a categorical assignment merely to complete a matrix.

## 3. Candidate indicators by scenario dimension

These are candidate evidence families, not a pre-approved indicator set or numeric thresholds.

| Dimension | Evidence families to consider |
|---|---|
| Institutional pathway / continuity | legal and administrative continuity; transfer-of-authority rules; staff retention; continuity of public records; dispute-resolution arrangements; service interruption |
| Executive mandate / authority | legal scope; duration and sunset; delegated powers; emergency triggers; oversight access; judicial review; publication of orders; actual exercise of powers |
| Accountability / contestability | independence and resources of audit/review bodies; access to remedy; case resolution; transparency; protection from retaliation; ability to enforce findings |
| Implementation capacity | staffing and skill; budget execution; procurement lead times; inter-agency coordination; local delivery; data completeness; service reliability; operational resilience |
| External conditions | trade/finance access; payment and insurance channels; logistics; technology access; investment conditions; remittance/migration channels; energy-market exposure |

For each evidence family, define the source, period, unit, coverage, known incentives, and whether it measures formal design or practical operation. Formal existence must not be used as proof of effectiveness.

## 4. Coding and coherence

1. Publish a coding rubric before assigning states.
2. Use multiple indicators for high-consequence constructs where feasible.
3. Explain weighting or precedence if indicators conflict; do not hide conflict in an average.
4. Permit Mixed, Uncertain and Not assessable.
5. Record correlations and dependencies; dimensions are analytically separated but not assumed statistically independent.
6. Exclude a combination only with a documented logical or empirical rationale, not because it is inconvenient.
7. Maintain both a small core scenario set for deep analysis and additional stress cases for discontinuities.
8. Include a legitimacy/consent assessment as a cross-cutting condition at minimum. Whether it becomes a separate dimension remains an owner decision; do not infer legitimacy from formal legality or administrative capacity.

## 5. State and transition-path records

For every transition pathway, record:
- starting state and destination state;
- proposed mechanism and sequence;
- trigger conditions and actors at institutional-role level;
- plausible duration range only where evidence supports it;
- dependencies and bottlenecks;
- essential-service continuity risks;
- rights and accountability risks;
- reversible and irreversible steps;
- alternative pathways and failure branches;
- early-warning indicators;
- evidence basis and confidence.

Do not assign transition probabilities without a defensible model and calibration evidence. A pathway is a conditional narrative, not a prediction.

## 6. Missing data and model uncertainty in decision analysis

### 6.1 Missing-data treatment

Every criterion receives one of: observed, estimated, proxy, imputed, disputed, missing, or not applicable. Record reason and source.

- Missing evidence on a non-critical descriptive variable may be reported without blocking analysis.
- Missing evidence that could conceal a material rights or essential-service harm triggers the applicable HOLD rule.
- Missing data on a material objective prohibits a confident ranking unless a defensible bound or alternative evidence resolves the issue.
- Proxy or imputed values must never be displayed as observed values.
- No silent deletion, zero-filling or selective imputation.

### 6.2 Model disagreement and uncertainty

Where credible models disagree:
- show model-specific results and assumptions;
- compare structural assumptions, data, calibration and scope;
- report the range and the conditions driving divergence;
- do not average models unless the ensemble method is justified;
- classify the conclusion as fragile or not assessable if disagreement changes the decision materially.

For uncertain values, preserve ranges or distributions only when their construction is defensible. Use stress-test bounds otherwise. Pareto dominance must be tested under uncertainty: an option is robustly dominated only if the dominance relation holds across the declared plausible range; otherwise mark the comparison **uncertain / not robustly dominated**.

## 7. Preference elicitation governance

If MCDA weights or preference profiles are used:
- publish the decision question and criteria before elicitation;
- distinguish technical evidence from value judgements;
- specify participant selection, roles, recruitment, exclusions and non-response;
- include affected groups through safe, accessible and voluntary methods where feasible;
- disclose conflicts and facilitation method;
- preserve individual or group-level preference distributions where consent and privacy permit;
- report disagreement and alternative profiles rather than manufacturing a single consensus;
- do not claim national representativeness without a defensible sampling design;
- show results under multiple plausible profiles and no-weight/Pareto analysis.

Expert judgement is not a proxy for public preference. The decision-maker's weights must be identified as such.

## 8. Fully worked synthetic example

**All names, data, scales and outcomes in this section are invented solely to test procedure. They are not estimates, forecasts, legal conclusions or claims about Iran or any real institution.**

### 8.1 Fictional decision

A fictional public authority considers three designs for maintaining access to a fictional essential medicine during a fiscal adjustment:

- **Option A — Rapid withdrawal:** reduce a broad subsidy immediately; compensation and access protections are not operational.
- **Option B — Staged redesign:** retain access protections during a tested pilot, fund targeted support, verify supply and appeal channels, then review before any expansion.
- **Option C — No immediate change:** retain the current arrangement for the test period while improving measurement and procurement controls.

The objective is to reduce fiscal pressure without causing material loss of access to the medicine. This example does not determine the real-world desirability of any particular subsidy policy.

### 8.2 Fictional raw evidence

| Criterion | A | B | C | Evidence status |
|---|---:|---:|---:|---|
| Projected net fiscal saving (fictional units) | 90 | 45 | 0 | Modelled estimate; high uncertainty |
| Medicine access continuity in high-dependency group | 70 | 95 | 98 | Synthetic pilot proxy for B; administrative proxy for A/C |
| Payment/delivery system tested end-to-end | No | Yes | Yes | Fictional verification record |
| Independent monitoring ready | No | Yes | Yes | Fictional verification record |
| Appeal/correction channel tested | No | Yes | Partial | Fictional test record |
| Supply continuity plan | No | Yes | Yes | Fictional operational record |

The figures 70, 95 and 98 are arbitrary test scores, not percentages or clinically meaningful thresholds. They are used only to demonstrate how the protocol handles relative evidence.

### 8.3 Rights and service gate

- Option A: **HOLD / REDESIGN**. It has no verified delivery or monitoring, and the high-dependency access proxy is materially worse. Its fiscal advantage cannot override this gate.
- Option B: **CONDITIONAL**. The pilot and safeguards are verified in this fictional test, but expansion remains conditional on monitoring, published triggers and review of pilot evidence.
- Option C: **PASS service screen for the limited test period only**, subject to its partial appeal channel being remedied before any policy change. This is not a general approval of the status quo.

### 8.4 Illustrative objective comparison (not an approved MCDA)

For demonstration only, use two competing objectives: fiscal saving and continuity of access. Do not combine them into one score.

- A has higher projected saving but fails the non-compensatory service gate.
- B has moderate projected saving and stronger verified continuity.
- C preserves continuity in the short test period but yields no projected saving.

No weights are assigned. The options cannot be reduced to a single preferred answer from this matrix. A is excluded from positive recommendation while HOLD remains. B and C remain a conditional trade-off requiring further evidence and accountable human judgement.

### 8.5 Sensitivity and uncertainty

Assume the fiscal estimate for B is materially uncertain and the access proxy for B is based on a limited pilot. The correct response is not to invent confidence intervals. Record the evidence limits, test alternative plausible ranges once data exist, and keep B conditional. If pilot coverage excludes high-risk regions, the condition is not met.

### 8.6 Reproducible disposition record

| Field | Recorded result |
|---|---|
| Synthetic Decision ID | SYN-DEC-001 |
| Scenario | Mixed external conditions; implementation capacity adequate for pilot only |
| Gate result A | HOLD / REDESIGN |
| Gate result B | CONDITIONAL |
| Gate result C | PASS for limited service screen only; other issues remain |
| MCDA result | No single ranking; no weights; trade-off retained |
| Required next evidence | Pilot coverage, access outcomes, fiscal validation, appeal performance |
| Review trigger | Any verified deterioration in high-dependency access or failure of a critical safeguard |
| Final research disposition | Do not recommend A; retain B/C for conditional comparison; no national policy conclusion |

A second analyst should be able to reproduce the gates from the stated fictional inputs. If analysts disagree, the disagreement and rule interpretation must be logged rather than silently reconciled.

## 9. Reproducibility package

For any real decision analysis, retain:
- immutable source snapshot or accessible version reference;
- data dictionary and transformations;
- code/model version and execution environment where applicable;
- scenario assignment sheets;
- raw and normalized criteria matrices;
- missingness/proxy/imputation log;
- gate decision records and evidence links;
- weight elicitation materials and conflict disclosures;
- sensitivity and model disagreement outputs;
- reviewer comments, response matrix and dissent;
- publication version and change log.

Where privacy, safety, licensing or security prevents publication, publish a redacted reproducibility statement and explain what cannot be shared.

## 10. Acceptance tests

- **AT-01 State vs pathway:** records clearly distinguish static state from transition narrative.
- **AT-02 Coding:** each assigned state cites indicators, period, rule and confidence.
- **AT-03 Uncertainty:** Mixed / Uncertain / Not assessable are available and used when warranted.
- **AT-04 Coherence:** scenario exclusions and dimension dependencies are documented.
- **AT-05 Legitimacy:** legitimacy/consent is assessed and not inferred from legality alone.
- **AT-06 Missingness:** material missing data cannot silently support ranking or PASS.
- **AT-07 Model disagreement:** divergent material results remain visible.
- **AT-08 Pareto uncertainty:** dominance is not asserted when uncertainty ranges reverse it.
- **AT-09 Preference governance:** participants, selection, conflicts and disagreement are recorded.
- **AT-10 No false consensus:** no claim of national preference without representative evidence.
- **AT-11 Synthetic traceability:** fictional inputs are visibly marked and never enter national baseline data.
- **AT-12 Reproduction:** an uninvolved analyst can reproduce gate outcomes and calculation steps.
- **AT-13 Rights non-compensation:** Option A remains HOLD regardless of fiscal score.
- **AT-14 Conditions:** Option B cannot expand until preconditions and review triggers are verified.

## 11. Limitations and owner decisions

The worked example is a procedural demonstration, not empirical validation. It uses ordinal illustrative access scores without claiming clinical meaning. A production example must be reviewed by service specialists, rights/legal experts and an analyst not involved in drafting. The owner must decide whether the proposed scenario coding and preference governance rules are acceptable.
