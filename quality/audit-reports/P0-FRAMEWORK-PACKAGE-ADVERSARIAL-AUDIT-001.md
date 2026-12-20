# P0 Framework Package — Adversarial Audit 001

**Audit date:** 2026-12-20  
**Scope:** Four P0 draft frameworks and their index  
**Type:** Internal adversarial desk review with synthetic policy stress test  
**Status:** Findings recorded; owner decisions pending  
**Disposition:** **Conditional / not passed**  
**Independence:** This is not an external or independent peer review. The same assistant that helped draft the package conducted this review. The review is therefore vulnerable to shared assumptions and blind spots.

## 1. Executive conclusion

The P0 package is a material improvement over the initial governance documents. It now distinguishes current well-being from future resources, distribution from averages, rights gates from weighted objectives, institutional pathway from executive authority, and Pareto analysis from final choice.

However, the package is not yet operationally decision-grade. The principal weakness is the gap between declared rules and executable procedures. Several important verbs — assess, protect, define, review, monitor, remedy, reject — lack a named decision authority, evidentiary standard, time limit, escalation route, or verification artifact.

The synthetic stress test shows that the architecture can conceptually stop a high-scoring option. It does not yet guarantee that a real reviewer would reach a consistent, timely, reviewable disposition when data are missing, service floors are unquantified, institutions disagree, or a policy sponsor disputes the evidence.

**Recommendation:** retain all four documents as drafts; do not approve them as final frameworks yet. Resolve the Critical and Major findings below, then run a second test with a fully specified worked example and a separate reviewer.

## 2. Scope and method

Reviewed:
- docs/frameworks/WELFARE-FRAMEWORK-v0.1.md
- docs/frameworks/RIGHTS-AND-ESSENTIAL-SERVICES-FRAMEWORK-v0.1.md
- docs/frameworks/SCENARIO-ARCHITECTURE-v0.2.md
- docs/frameworks/DECISION-ANALYSIS-PROTOCOL-v0.1.md
- docs/frameworks/README.md

Methods:
1. Internal consistency and cross-document dependency review.
2. Adversarial reading for ambiguous terms, missing decision rights and unverifiable requirements.
3. Synthetic policy stress test using explicitly fictional values.
4. Comparison with public methodological guidance on well-being measurement, human-rights impact assessment and MCDA.

Not performed:
- external peer review or legal review;
- consultation with affected people;
- empirical validation using Iranian data;
- quantitative model implementation or code testing;
- operational testing of complaint, remedy or monitoring institutions.

## 3. Synthetic stress test: high fiscal gain, essential-service harm

### 3.1 Fictional policy proposal

Assume a government proposes a rapid reduction in public expenditure through a package combining:
- a sharp reduction in a broad household energy subsidy;
- tighter eligibility for a medicine reimbursement programme;
- a cash transfer intended to compensate low-income households.

The sponsor claims the package would materially improve the fiscal balance and reduce price distortions. For this test only, assume a model gives the package a high aggregate economic score.

The following are deliberately invented test inputs, not estimates about Iran:

| Test item | Fictional assumption |
|---|---:|
| Annual fiscal saving before compensation | 100 units |
| Annual compensation budget | 35 units |
| Net projected fiscal saving | 65 units |
| Estimated households with delayed or failed compensation | 8% |
| Estimated affected households reporting increased medicine access barriers | 6% |
| Reliability of household targeting data | Low |
| Validated essential-service floor for medicine access | Not yet defined |
| Independent monitoring body ready before launch | No |

These values exist only to exercise the decision rules. They must not be copied into a national baseline or policy model.

### 3.2 Required application of the current protocol

**Gate 0 — Define the decision:** The proposal is sufficiently specified for screening, but the population, eligibility rules, implementation authority and exact medicine list would need to be made explicit before appraisal.

**Gate 1 — Legal and rights feasibility:** The medicine access impact and distributional effect require assessment. The low reliability of targeting data prevents a confident conclusion that affected households will be protected. The present framework supports HOLD while material uncertainty remains. If a credible unmitigated breach of an applicable legal obligation or adopted safeguard is established, it supports REJECT / REDESIGN.

**Gate 2 — Essential-service floors:** No validated medicine-access floor exists in this test. The protocol correctly prohibits inventing a threshold, but it does not specify a complete interim rule for deciding whether the risk is tolerable. A precautionary HOLD is the defensible disposition until the floor and protection mechanism are established.

**Gate 3 — Feasibility:** The compensation system is not ready to demonstrate reliable delivery. The package is therefore not implementation-ready even if the fiscal model is internally correct.

**Gates 4–6 — Objectives, Pareto and robustness:** The high fiscal score must not be used to override the unresolved rights/service gate. The policy must not proceed to a preferred-option ranking as though it were feasible. A redesigned alternative could be compared after it has a credible service-protection mechanism.

### 3.3 Test result

**Disposition: HOLD / REDESIGN before implementation or final recommendation.**

This is the correct conceptual outcome under the draft architecture. The test also reveals four operational gaps:
1. No explicit burden or standard of proof for moving from HOLD to PASS, CONDITIONAL or REJECT.
2. No named adjudicator or appeal/escalation path for disputed rights-screening findings.
3. No interim service-protection rule when the minimum floor is not yet quantified.
4. No mandatory verification evidence proving that compensation and safeguards work before harmful measures take effect.

The architecture therefore passes the conceptual non-compensation test, but fails the operational-readiness test.

## 4. Findings

Severity:
- **Critical:** must be resolved before the framework can be used to approve material policy recommendations.
- **Major:** must be resolved before decision-grade application in the affected domain.
- **Moderate:** should be resolved before broad publication or routine use.

### A-01 — Rights gate has no explicit decision authority or review path
**Severity: Critical**

The Rights Framework defines PASS, CONDITIONAL, HOLD and REJECT, but not who assigns the disposition, how conflicts among legal, technical and policy reviewers are resolved, or how the sponsor may challenge an assessment without controlling it.

**Risk:** A policy sponsor could effectively determine whether its own policy passes the rights gate, or a reviewer could block a policy without accountable reasons.

**Required correction:**
- Define role separation between policy sponsor, rights assessor, legal reviewer and final accountable decision-maker.
- Require a written reasoned determination with evidence references and uncertainty.
- Provide escalation for unresolved disagreement and a review/appeal route.
- Require recusal and conflict-of-interest disclosure.
- Preserve the rule that no aggregate score can override a HOLD or REJECT.

### A-02 — No burden or standard of proof for rights dispositions
**Severity: Critical**

Terms such as credible risk, material risk, adequate evidence and no identified breach are not operationally defined.

**Risk:** Similar cases may receive inconsistent outcomes. Absence of evidence could be misread as evidence of safety.

**Required correction:**
- Distinguish screening suspicion, plausible risk, substantiated impact and established legal violation.
- State that the policy sponsor bears responsibility for providing sufficient evidence that foreseeable material harms are identified and safeguards are credible.
- Define a precautionary rule for serious or potentially irreversible harms where evidence is incomplete.
- Record confidence and evidence limitations separately from the disposition.
- Obtain qualified legal advice before defining legal proof standards; this research framework must not invent a legal standard.

### A-03 — Essential-service floors lack an interim protection protocol
**Severity: Critical**

The documents appropriately refuse to fabricate numeric thresholds, but do not specify what happens while a threshold is being researched.

**Risk:** A policy could be implemented during the period in which the project admits it cannot determine whether essential access is protected.

**Required correction:**
- Establish a default interim presumption against measures that foreseeably risk severe interruption of an essential service to an affected group when no validated floor or reliable mitigation evidence exists.
- Allow only a time-limited, narrowly scoped exception where necessary to prevent a greater imminent harm, supported by documented alternatives analysis, continuity arrangements, monitoring and remedy.
- Require the relevant service floor and evidence plan to be completed before the temporary exception expires.
- Do not interpret the interim presumption as a substitute for applicable law.

### A-04 — Conditional safeguards are not tied to verification gates
**Severity: Major**

The Rights Framework requires safeguards to be funded and enforceable but does not state who verifies readiness, what evidence is required, or whether the policy can begin before verification.

**Risk:** A promise of future compensation or monitoring may be treated as if it already protects people.

**Required correction:**
- Add pre-implementation conditions precedent.
- Require proof of appropriated funding, operational systems, staffing, accessible enrollment, tested payment/delivery channels and independent monitoring.
- Require a pilot or staged rollout where feasible.
- Define stop triggers, rollback authority, incident reporting and remedy timelines.
- Treat unverified safeguards as absent for gate purposes.

### A-05 — Welfare domain taxonomy has omissions and boundary ambiguity
**Severity: Major**

The candidate taxonomy is broad, but it does not explicitly identify food security/nutrition, transport access, unpaid care, energy poverty, exposure to violence and displacement as standalone indicators or cross-cutting determinants. Some may fit within existing domains, but the framework does not say where or how.

Civic agency/access to justice appears in current well-being while rights are also assessed separately. Digital access may be a domain, determinant or service enabler. These are legitimate design choices but need a mapping rule.

**Risk:** Important conditions disappear between domains, or the same construct is counted twice.

**Required correction:**
- Add a domain-to-construct crosswalk with explicit coverage, indicator ownership and non-duplication rules.
- Include a systematic omission review with affected-group and subject-matter input.
- Distinguish well-being outcomes from rights compliance: the same underlying evidence may inform both, but it must not be double-counted as two independent benefits.
- Test the taxonomy against household lifecycle and crisis situations.

### A-06 — Indicator quality grading is underspecified
**Severity: Major**

The Welfare Framework requires a quality grade but gives no grading dimensions or rule for conflicting data.

**Risk:** An author may assign a convenient grade without reproducible criteria.

**Required correction:**
Define a transparent assessment across construct validity, coverage, timeliness, sampling/measurement error, comparability, revision history, provenance, independence and disclosure risk. Avoid compressing these dimensions into one unexplained number. Add rules for provisional, disputed and unusable indicators.

### A-07 — Distributional analysis lacks explicit incidence and time rules
**Severity: Major**

The documents ask who gains and loses, but do not prescribe how to handle household versus individual incidence, intra-household allocation, lifecycle effects, transition timing, cumulative effects or intergenerational impacts.

**Risk:** A household-level average can conceal unequal access by women, children, older people or people with disabilities; short-term losses can be hidden by long-run averages.

**Required correction:**
- Require both household and individual analysis where data permit.
- Show impacts by time period, not only net present value or final-year outcome.
- Include cumulative exposure, transition costs and intra-household allocation limitations.
- Explicitly report groups for whom data are unavailable or unsafe to collect.
- Do not infer individual welfare from household-level data without qualification.

### A-08 — Scenario dimensions remain descriptive, not operational
**Severity: Major**

The Scenario Architecture separates four dimensions but does not define indicators, coding rules or decision thresholds for assigning scenario states. Accountability is a list of mechanisms, and implementation capacity is a profile, but neither has a repeatable assessment protocol.

**Risk:** Analysts may assign labels based on political preference or narrative plausibility. The dimensions may be correlated rather than independent.

**Required correction:**
- Define observable indicators and evidence sources for each state.
- Permit mixed/uncertain states rather than forcing false categorical certainty.
- Record dependencies and correlations between dimensions.
- Define a rule for excluding incoherent combinations.
- Add a legitimacy/consent dimension or explicitly explain why legitimacy is assessed as a cross-cutting condition rather than a separate axis.
- Use scenario narratives and stress tests before creating a combinatorial matrix.

### A-09 — Scenario transition paths and probabilities are not distinguished enough
**Severity: Moderate**

The document says scenarios are not forecasts and assigns no probabilities, but does not define whether scenario states are static snapshots, transition pathways, or both.

**Risk:** Readers may mistake a scenario for a predicted sequence, or policy tests may ignore transition periods.

**Required correction:**
Separate state scenarios from transition pathways. Where probabilities are not defensible, use unweighted stress tests and avoid probability language. If probabilities are later introduced, document the forecasting method, calibration and uncertainty.

### A-10 — Decision protocol needs stronger rules for missing data and model uncertainty
**Severity: Major**

The protocol discusses uncertainty and sensitivity but does not define how missing indicators, incompatible data, wide uncertainty intervals or model disagreement affect eligibility and ranking.

**Risk:** Options with poor evidence may appear superior because harms are unmeasured.

**Required correction:**
- Define when missing data trigger HOLD, when proxy use is allowed and how proxy uncertainty is carried.
- Report raw performance ranges and evidence quality alongside normalized scores.
- Prohibit silent imputation or deletion of inconvenient indicators.
- Require model comparison or independent replication for material results where feasible.
- Define how uncertainty affects dominance and Pareto classification.

### A-11 — MCDA preference elicitation needs governance safeguards
**Severity: Major**

The protocol mentions swing weighting and stakeholder preferences but does not specify participant selection, representation, facilitation, conflict disclosure, accessibility or how disagreement is preserved.

**Risk:** A small or unrepresentative group can define weights for the entire population while appearing technically neutral.

**Required correction:**
- Identify whose preferences are represented and whose are absent.
- Separate technical experts, affected people and accountable decision-makers.
- Use accessible and safe methods; disclose selection and non-response bias.
- Publish ranges or multiple preference profiles when consensus is absent.
- Do not claim that elicited weights represent national preferences without a defensible representative design.

### A-12 — No complete worked example or reproducibility requirement
**Severity: Major**

The package has not yet demonstrated a full end-to-end decision record. The synthetic stress test in this audit is a narrative exercise, not a reproducible model.

**Risk:** Rules may conflict when implemented, and the same inputs may produce different results across analysts.

**Required correction:**
- Add a fully worked fictional example with fictional data, complete gate decisions, raw criteria matrix, uncertainty, sensitivity and final decision record.
- Provide calculation steps or executable reference implementation only after the method is approved.
- Include at least one case where rights gate blocks a high aggregate score and one case where a policy passes with conditions.
- Have a reviewer not involved in drafting reproduce the result.

### A-13 — Cross-document terminology and version dependencies need a controlled glossary
**Severity: Moderate**

Terms including essential service, minimum floor, material risk, worst-off, robust, independent, legitimate and feasible are used across documents without a shared glossary or versioned dependency map.

**Risk:** The same term may have different meanings in different frameworks.

**Required correction:**
Create a controlled glossary and a dependency table specifying which document defines each term and which versions are required by downstream protocols.

### A-14 — Review and publication safeguards are not integrated into a release gate
**Severity: Moderate**

The documents refer to adversarial review and independent monitoring but do not define what must be published with a policy recommendation or how dissent and unresolved limitations appear in the final report.

**Risk:** A polished recommendation could circulate without its caveats, rights disposition or dissenting analysis.

**Required correction:**
Require a public-facing decision record, subject to privacy/safety limits, containing gate outcomes, evidence quality, uncertainty, distributional effects, reviewer status, dissent, conditions, monitoring triggers and update history.

## 5. Cross-document dependency test

| Dependency | Current state | Audit result |
|---|---|---|
| Welfare Framework → Decision Protocol | Welfare indicators feed objective analysis | Partial: no common quality grades or missing-data rule |
| Rights Framework → Decision Protocol | Rights gates precede MCDA | Conceptually sound; operational authority and proof standard missing |
| Scenario Architecture → Decision Protocol | Options tested across scenarios | Partial: scenario states lack coding/assignment protocol |
| Welfare Framework ↔ Rights Framework | Outcomes and rights/service protections inform one another | Boundary and double-counting rules missing |
| Rights Framework → Policy evaluation | Impact assessment fields listed | No actual reusable policy template verified in this package |
| All frameworks → Review process | Adversarial review is expected | No release gate or independent reviewer requirement integrated |

## 6. Remediation priority

### P0-A — Critical before decision-grade use
1. Rights decision authority, conflict handling and appeal/escalation route.
2. Evidence/burden standard and precautionary treatment of uncertainty.
3. Interim essential-service protection when floors are undefined.
4. Pre-implementation verification of conditional safeguards.

### P0-B — Major before baseline or policy ranking
5. Welfare domain crosswalk and omission review.
6. Indicator quality rubric and data-conflict handling.
7. Distributional and temporal incidence protocol.
8. Scenario state indicators and assignment protocol.
9. Missing-data and model-uncertainty rules.
10. Preference-elicitation governance.
11. Fully worked fictional example and reproducibility test.

### P1 — Before broad publication and routine operation
12. Shared glossary and version dependency map.
13. Release/publication gate including dissent and review status.
14. Scenario transition-path methodology.

## 7. Overall disposition

**Disposition: Conditional / not passed.**

The package passes the narrow conceptual test that aggregate fiscal or economic gains must not override a rights/service gate. It does **not** yet pass operational readiness for real policy screening, ranking or public recommendations.

The most important correction is not adding more aspirational principles. It is defining who must do what, on what evidence, by when, with which verification record, and what happens when the evidence is absent or disputed.

No draft framework has been approved or silently changed by this audit. No Iranian statistical claim or numeric threshold is established here. The synthetic values above are fictional and must never be treated as research data.

## 8. Methodological references consulted

1. OECD, Well-being Data Monitor: https://www.oecd.org/en/data/tools/well-being-data-monitor.html
2. OECD, *How's Life? 2024*, framework and distribution of current well-being: https://www.oecd.org/en/publications/how-s-life-2024_90ba854a-en/full-report/component-5.html
3. UK Government Analysis Function, *An Introductory Guide to MCDA*: https://analysisfunction.civilservice.gov.uk/policy-store/an-introductory-guide-to-mcda/
4. UK HM Treasury, *Use of Multi-Criteria Decision Analysis in options appraisal of economic cases*: https://www.gov.uk/government/publications/green-book-supplementary-guidance-use-of-multi-criteria-decision-analysis/use-of-multi-criteria-decision-analysis-in-options-appraisal-of-economic-cases
5. Council of Europe, *Toolkit for Human Rights Impact Assessment of Measures Taken by States in Situations of Crisis*: https://rm.coe.int/toolkit-for-human-rights-impact-assessment-of-measures-taken-by-states/1680afc6cf

These sources are methodological references, not legal determinations or templates to copy. Their applicability to the Iranian context must be assessed separately.
