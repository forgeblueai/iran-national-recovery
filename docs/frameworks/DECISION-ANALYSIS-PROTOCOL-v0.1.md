# Decision Analysis Protocol v0.1

**Status:** DRAFT FOR OWNER REVIEW — not approved  
**Purpose:** Proposed response to audit finding F0-04  
**Scope:** Decision-support method for policy and resource-allocation analysis; does not delegate political or public authority to a mathematical model.

## 1. Governing principle

The project may use multi-objective optimization, Multi-Criteria Decision Analysis (MCDA), cost-benefit analysis, cost-effectiveness analysis and scenario modelling where appropriate. No single method is universally suitable.

The analytical process must separate:
1. legal and rights constraints;
2. essential-service floors;
3. feasibility constraints;
4. measurable objectives;
5. distributional priorities;
6. human value judgments and final accountability.

A model may reveal trade-offs. It cannot determine which rights may be violated, which distribution is morally acceptable, or who has legitimate authority to decide.

## 2. Sequential decision architecture

### Gate 0 — Define the decision

Specify the decision question, decision owner, time horizon, population, geographic scope, policy options, baseline and consequences of delay or inaction. Identify affected groups and stakeholders before choosing criteria.

### Gate 1 — Legal and rights feasibility

Apply the Rights & Essential Services Framework. Options with unresolved material rights risks are HOLD; options with credible unmitigated violations of binding obligations or adopted non-negotiable safeguards are REJECT/REDESIGN. These dispositions cannot be overridden by aggregate scores.

### Gate 2 — Essential-service floors

Test whether each option protects the defined minimum service floors for all relevant groups and regions. Where floors are not yet defensibly quantified, report the uncertainty and do not invent a numeric constraint. A lack of data may trigger HOLD or precautionary safeguards.

### Gate 3 — Technical and implementation feasibility

Assess fiscal affordability, administrative capacity, legal authority, procurement, workforce, timing, dependencies and operational resilience. Distinguish:
- infeasible;
- feasible only with specified conditions;
- feasible within current capacity;
- feasible only after capacity-building or sequencing.

### Gate 4 — Objective and distributional analysis

Report objective-specific outcomes before aggregation. Candidate objectives may include:
- household real consumption and material security;
- poverty and deprivation reduction;
- employment and job quality;
- price and macroeconomic stability;
- health and education outcomes;
- housing affordability;
- regional and group equality;
- environmental sustainability;
- fiscal and external resilience;
- institutional performance and public-service reliability.

The final list must be specific to the decision. Avoid double counting correlated indicators or mixing inputs with outcomes.

### Gate 5 — Multi-objective comparison

Use Pareto analysis to identify options that are not dominated across the selected objectives. Publish the frontier and dominated options with reasons. Pareto efficiency does not select one preferred option; it identifies trade-offs that require further decision.

Use MCDA only when criteria, scales and stakeholder preferences can be stated transparently. Consider non-compensatory or outranking methods where poor performance on one criterion should not be offset by high performance elsewhere.

### Gate 6 — Robustness and decision record

Test the result across scenarios, weights, thresholds, parameter uncertainty, data quality assumptions and implementation delays. Record the decision, alternatives, rationale, dissent, evidence and review triggers.

## 3. Objective hierarchy and non-compensation

The default hierarchy is:

**Tier A — Non-negotiable gates:** applicable legal obligations, adopted rights safeguards, essential-service floors and basic safety constraints.

**Tier B — Feasibility gates:** fiscal, administrative, technical and timing feasibility, including explicit conditional pathways where feasible after remediation.

**Tier C — Competing objectives:** welfare, equity, productivity, stability, sustainability and other policy outcomes.

Tier C objectives may involve trade-offs. Tier A cannot be converted into a compensatory weight. Tier B constraints may be relaxed only through a documented and legitimate change to the decision context, not by changing a score.

## 4. Normalization and scoring

Before scoring:
- define the direction of improvement;
- select a defensible scale for each criterion;
- disclose any normalization formula and reference values;
- avoid min-max normalization when the option set is unstable unless the instability is tested;
- preserve original units alongside normalized scores;
- distinguish measured values from expert judgments;
- document uncertainty and missing data;
- test whether correlated criteria double count the same benefit.

Scores are not facts. They encode choices about scale, thresholds and value. The report must make those choices inspectable.

## 5. Weights and stakeholder preferences

No fixed weights are adopted by this draft.

If an additive MCDA model is used:
1. identify whose preferences are being represented and why;
2. distinguish expert judgments, affected-population input and accountable decision-maker preferences;
3. use swing weighting or another defensible elicitation method where appropriate;
4. publish the rationale, participants or role categories, conflicts and limitations;
5. test multiple plausible weight sets, including equal weights only as a diagnostic baseline;
6. report rank reversals and the conditions that cause them;
7. do not disguise a political or ethical judgment as a technical parameter.

Where legitimate preferences conflict, show the conflict. Do not manufacture consensus by averaging incompatible values.

## 6. Distributional analysis

For each option, report who gains, who loses, when, and by how much. Include absolute effects and relative effects where possible. Show impacts by income/consumption group, region and other relevant groups when data quality and privacy allow.

Do not assume aggregate gains compensate people who bear concentrated losses. Explicitly assess:
- effects on the worst-off and people below deprivation thresholds;
- access barriers and unequal ability to benefit;
- transition costs and time lags;
- compensation feasibility, funding and delivery;
- residual uncompensated harm.

A proposed distributional priority rule requires explicit owner review; this draft does not choose a numerical inequality-aversion parameter or social welfare function.

## 7. Uncertainty, sensitivity and robustness

At minimum test:
- parameter and model uncertainty;
- data-source and measurement uncertainty;
- alternative baseline definitions;
- plausible scenario states;
- alternative weights and stakeholder preference sets;
- threshold and normalization choices;
- implementation delays and capacity shortfalls;
- adverse shocks and correlated risks.

Report whether the preferred option changes, the conditions under which it changes, and whether any option remains acceptable across a broad range of assumptions. Use probability distributions only when the probability model is defensible; otherwise use ranges, stress tests or qualitative uncertainty.

Distinguish:
- **robust:** performs acceptably across a broad range of plausible conditions;
- **conditional:** performs acceptably only when stated conditions hold;
- **fragile:** small assumption changes materially alter the result;
- **not assessable:** evidence is insufficient.

## 8. Cost and financing

Do not treat fiscal cost as the only cost. Include implementation, compliance, administrative, transition, environmental and distributional costs where material. Distinguish one-off and recurring costs, cash and contingent liabilities, direct and indirect effects, and financing sources.

Avoid double counting benefits or costs across models. Where monetization is not defensible, retain non-monetized criteria rather than forcing artificial monetary values.

## 9. Reporting format

Every decision analysis should publish:
1. decision question and scope;
2. options and baseline;
3. rights/service gate results;
4. feasibility assessment;
5. criteria and indicator definitions;
6. raw performance matrix;
7. normalization and scoring methods;
8. weights and their provenance, if used;
9. Pareto frontier and dominated options;
10. distributional effects;
11. sensitivity and robustness results;
12. uncertainties and limitations;
13. human decisions still required;
14. recommendation, conditions and review triggers;
15. reproducibility materials or reason for non-publication.

## 10. Prohibited analytical shortcuts

- Do not use a single composite score as the sole basis for a national policy recommendation.
- Do not weight rights compliance as an ordinary objective.
- Do not describe a Pareto frontier as a final decision.
- Do not present weights as objective scientific truths.
- Do not rank options when evidence cannot distinguish them reliably.
- Do not hide uncertainty behind decimal precision.
- Do not use an optimization result to evade accountability for distributional choices.
- Do not treat a model's output as independent validation of its own assumptions.

## 11. Quality assurance and review

Before publication, an adversarial reviewer should attempt to:
- identify omitted objectives and affected groups;
- detect double counting and compensability errors;
- reproduce key calculations;
- test alternative weights and normalizations;
- challenge feasibility assumptions;
- identify scenarios in which the recommendation fails;
- identify whether rights or service impacts were converted into tradeable scores.

The author must document responses to material challenges. Self-review must not be labelled independent review.

## 12. References

- UK HM Treasury, *Use of Multi-Criteria Decision Analysis in options appraisal of economic cases* (updated 16 May 2024): https://www.gov.uk/government/publications/green-book-supplementary-guidance-multi-criteria-decision-analysis/use-of-multi-criteria-decision-analysis-in-options-appraisal-of-economic-cases
- UK Government Analysis Function, *An Introductory Guide to MCDA* (1 May 2024): https://analysisfunction.civilservice.gov.uk/policy-store/an-introductory-guide-to-mcda/
- OECD Well-being Data Monitor: https://www.oecd.org/en/data/tools/well-being-data-monitor.html

These are methodological references. Their institutional rules are not automatically binding on this project.
