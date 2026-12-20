# Second Correction Package — Adversarial Audit 001

**Audit date:** 2026-12-20  
**Scope:** Four draft protocols and package index under `docs/frameworks/second-correction-package/`  
**Type:** Internal adversarial desk review; cross-document consistency review; synthetic-example challenge  
**Status:** Findings recorded; owner decisions pending  
**Disposition:** **Conditional / not passed**  
**Independence:** This is not an external or independent peer review. The same assistant that helped draft the package conducted this audit. It is exposed to shared assumptions, confirmation bias and blind spots. No claim of independent validation is made.

## 1. Executive conclusion

The Second Correction Package materially improves the first P0 framework set. It introduces role separation, a precautionary rule for undefined essential-service floors, a multidimensional indicator-quality profile, explicit missing-data categories, scenario state labels, preference-elicitation safeguards and a synthetic end-to-end example.

However, the package is **not yet decision-grade**. The principal weakness has shifted: the documents now name roles and controls, but several remain governance intentions rather than operational procedures. In particular:

1. The proposed decision authority is not constituted, appointed or bounded by an identified legitimate mandate. The procedure does not distinguish an internal research disposition from a lawful public decision.
2. The single-human-owner limitation is acknowledged but not resolved. The package says external review is required for high-impact decisions, without defining how such review is obtained, qualified, protected, funded or made accessible.
3. The rights evidence standard still depends on undefined terms such as plausible, material, severe, adequate and credible. The procedure does not give a reproducible decision rule for borderline cases.
4. The emergency exception remains vulnerable to discretionary interpretation. Its central comparison — whether delay creates a greater imminent threat — has no explicit evidence test, independent authorization sequence or tightly specified scope.
5. The scenario protocol requires a coding rubric but does not provide the rubric or an operational state-assignment method. It therefore specifies what a future method must contain rather than supplying a method that can currently be applied.
6. The synthetic example does not reproduce a complete decision calculation. It assigns arbitrary ordinal values and gate outcomes without a rule that mechanically or procedurally derives those outcomes from the inputs.
7. The example's treatment of Options B and C is not fully coherent: B is described as having verified safeguards but remains conditional without listing its exact unsatisfied preconditions; C receives a limited service-screen PASS despite a partial appeal/correction channel, without explaining whether that channel is a mandatory condition for the service gate or a separate rights gate.

The package should remain draft. It should not be used to approve or recommend a material policy until the Critical findings are resolved and a reviewer not involved in drafting reproduces the worked example.

## 2. Scope and method

Reviewed:
- `docs/frameworks/second-correction-package/01-RIGHTS-DECISION-AUTHORITY-AND-REVIEW-PROCEDURE-v0.1.md`
- `docs/frameworks/second-correction-package/02-ESSENTIAL-SERVICES-INTERIM-PROTECTION-PROTOCOL-v0.1.md`
- `docs/frameworks/second-correction-package/03-WELFARE-INDICATOR-QUALITY-AND-DISTRIBUTION-PROTOCOL-v0.1.md`
- `docs/frameworks/second-correction-package/04-SCENARIO-OPERATIONALIZATION-AND-DECISION-REPRODUCIBILITY-PROTOCOL-v0.1.md`
- `docs/frameworks/second-correction-package/README.md`
- Relevant upstream rights and decision-analysis frameworks and the prior P0 adversarial audit.

Methods:
1. Cross-document dependency and terminology review.
2. Adversarial review of authority, burden of evidence, precaution, emergency exceptions and verification.
3. Challenge of indicator grading, distributional incidence, scenario coding and missing-data treatment.
4. Attempted reproduction of the synthetic decision record from its stated inputs.
5. Comparison with public guidance on pre-decision impact assessment, statistical quality and scenario planning.

Not performed:
- independent external peer review;
- legal review by a qualified lawyer;
- consultation with affected people or subject-matter practitioners;
- empirical validation with Iranian data;
- quantitative implementation, simulation or code testing;
- operational testing of a real complaint, remedy, service-delivery or monitoring institution.

## 3. Findings

Severity:
- **Critical:** must be resolved before the framework can support a material policy recommendation or approval decision.
- **Major:** must be resolved before decision-grade use in the affected analytical domain.
- **Moderate:** should be resolved before routine use or broad publication.

### B2-01 — Project decision authority is not constituted or bounded by a legitimate mandate
**Severity: Critical**

The procedure names a project-level Decision Authority but does not specify how that authority is constituted, who appoints it, what mandate it holds, what decisions it may issue, how its jurisdiction is bounded, or how it is accountable. The document correctly says it does not replace courts or statutory authorities, but it does not provide a complete distinction between:
- an internal research gate disposition;
- a research recommendation;
- a public authority's legally valid decision; and
- a legal determination by a competent body.

**Risk:** An internal research role may be mistaken for a public decision-maker or legal adjudicator. Alternatively, the project may claim a gate has been cleared without defining who had authority to clear it.

**Required correction:**
- Define the project's authority as research-only and non-binding unless a separate lawful mandate is demonstrated.
- Specify who can issue each project disposition and what it means.
- Prohibit the project from presenting an internal gate as a legal ruling or public authorization.
- Add an authority-and-jurisdiction statement to every material decision record.
- Require jurisdiction-specific legal review before any claim about legal competence or enforceability.

### B2-02 — External review is required in principle but not operationalized for a single-human-owner project
**Severity: Critical**

The package states that self-review cannot close a critical gate for a high-impact policy and that external qualified review is required. It does not specify:
- minimum reviewer qualifications by subject;
- how reviewer independence is assessed;
- who selects and pays the reviewer;
- how conflicts and prior involvement are handled;
- what materials and confidential evidence the reviewer can access;
- how reviewer dissent is protected;
- what happens if no suitable reviewer can be obtained.

**Risk:** The rule may be impossible to satisfy in practice, or a nominal external reviewer may be treated as independent without sufficient competence or freedom to challenge the owner.

**Required correction:**
- Define a reviewer qualification matrix by domain (legal, clinical/service, statistics, economics, affected-community methods).
- Define independence and conflict tests, including prior authorship and financial/institutional dependence.
- Define minimum review scope, access, response rights and dissent preservation.
- State that no reviewer available means **NOT CLEARED / HOLD**, not a waiver.
- Distinguish external technical review from independent institutional oversight; one does not automatically provide the other.

### B2-03 — Rights dispositions still lack a sufficiently reproducible evidence and materiality rule
**Severity: Critical**

The procedure usefully distinguishes a screening signal, plausible material risk, substantiated impact, established legal violation and not-assessable evidence. However, the operational meanings of *plausible*, *material*, *severe*, *widespread*, *irreversible*, *adequate* and *credible* remain undefined. The sponsor's responsibility to provide evidence is stated, but no structured test explains how assessors should handle:
- low-probability/high-severity pathways;
- conflicting evidence of similar quality;
- a single high-credibility incident;
- evidence that is systematically unavailable for a group;
- a risk that is serious but reversible;
- an uncertain legal interpretation combined with a plausible service harm.

**Risk:** Two assessors can apply the same words and reach opposite dispositions while both claim compliance. The precautionary rule may become either excessively permissive or indiscriminately blocking.

**Required correction:**
- Add a risk-characterization record separating severity, scale, duration, reversibility, exposure, distribution and confidence.
- Define evidence-quality and corroboration considerations without pretending that one numeric score can decide rights.
- Specify decision rules for conflicting evidence and low-probability/high-consequence risks.
- Require a reasoned explanation whenever an assessor departs from the default precautionary disposition.
- Keep legal proof standards separate and subject to qualified jurisdiction-specific legal advice.

### B2-04 — Emergency exception lacks a sufficiently constrained comparative test and authorization path
**Severity: Critical**

The interim protocol permits an exception where delay creates a greater imminent threat and no less harmful feasible alternative exists. It lists important safeguards, but does not define:
- the evidence required to establish imminence;
- how the competing harms are compared without converting rights into a simple utility score;
- who independently verifies that the exception is necessary;
- who authorizes it and who can stop it;
- what happens when the independent monitor is unavailable;
- how the exception is reviewed during operation, not only after the event.

**Risk:** An emergency label could be used to bypass the very protection rule the protocol is intended to establish.

**Required correction:**
- Define a narrow exception record with evidence, affected population, exact scope, start/expiry, alternatives rejected and residual risk.
- Require qualified legal review of applicable emergency and non-derogation rules.
- Require independent pre-authorization where feasible; where immediate action is genuinely unavoidable, require rapid retrospective independent review and a short, explicit sunset.
- Prohibit the exception from suspending non-derogable legal obligations or the project's absolute constraints.
- Make absence of an independent monitor a blocking condition except under a separately justified, narrowly limited life-saving contingency with mandatory review.

### B2-05 — The undefined-floor protocol does not specify a defensible threshold for moving from HOLD to CONDITIONAL
**Severity: Major**

The protocol allows CONDITIONAL where credible evidence shows continuity and access are protected, even when a numerical service floor is undefined. It does not define what constitutes credible evidence, sufficient subgroup coverage, acceptable residual uncertainty or adequate monitoring sensitivity.

**Risk:** The exception may become a route around the default HOLD: a sponsor can characterize limited pilot or administrative evidence as credible without demonstrating that it covers the people most likely to be harmed.

**Required correction:**
- Define a minimum evidence bundle for CONDITIONAL when a floor is undefined.
- Require explicit coverage of high-dependency groups and underserved locations, or mark the condition unmet.
- Require a documented justification for why the available evidence is sufficiently protective despite the undefined floor.
- Distinguish evidence that a delivery mechanism exists from evidence that people actually receive effective access.
- Keep the decision at HOLD where severe harm cannot be bounded.

### B2-06 — Indicator-quality categories lack anchored scoring descriptions and adjudication
**Severity: Major**

The welfare protocol uses Strong / Adequate / Weak / Unknown / Not applicable for each quality dimension. This avoids an opaque composite score, but the categories have no anchored descriptors or examples. It also does not specify how to resolve disagreement between reviewers or how to calibrate grades across different indicator types.

**Risk:** Quality grades may become subjective labels and appear more standardized than they are.

**Required correction:**
- Add dimension-specific anchors for each grade, with examples for survey, administrative, modelled and qualitative data.
- Require a written intended-use statement before grading.
- Include reviewer calibration or a second-rater check for high-consequence indicators.
- Record disagreement and retain separate grades where reconciliation is not defensible.
- Reassess grades when source methods, coverage or intended use change.

### B2-07 — Scenario state coding is still a specification for a future rubric, not an executable rubric
**Severity: Major**

The scenario protocol requires a coding rubric, evidence period, observable indicators, confidence and source IDs, but supplies only broad evidence families. It does not define state-specific descriptors, coding thresholds, evidence sufficiency, precedence rules, or how conflicting evidence leads to Assigned versus Mixed versus Uncertain.

**Risk:** Scenario labels can still be assigned through analyst intuition or political preference. The protocol does not yet enable another analyst to reproduce a state assignment.

**Required correction:**
- Create a state-by-state coding sheet for every scenario dimension.
- For each state, define observable descriptors, inclusion/exclusion rules, minimum evidence and disconfirming evidence.
- Define how conflicting indicators and geographic/domain heterogeneity affect classification.
- Add at least one worked coding example for each dimension.
- Require a second analyst to independently code a sample and record disagreement before the scenario set is used.

### B2-08 — Legitimacy and consent are named but not operationalized
**Severity: Major**

Legitimacy/consent is treated as a cross-cutting condition, but no definition or evidence method is supplied. Formal legality is correctly distinguished from legitimacy, yet the protocol does not say how to examine meaningful participation, coercion, exclusion, public contestability, or disagreement where safe and representative consultation is unavailable.

**Risk:** Legitimacy may be reduced to a rhetorical paragraph or inferred from administrative performance, formal rules or a small convenience sample.

**Required correction:**
- Define legitimacy-related constructs separately (procedural inclusion, contestability, consent where relevant, accountability and perceived legitimacy).
- Specify which claims can and cannot be inferred from surveys, consultation or institutional records.
- Report dissent, non-participation and unsafe-to-consult groups.
- Do not use a single legitimacy score as a substitute for rights, legality or public authorization.
- Keep the owner decision open on whether this becomes a separate scenario dimension.

### B2-09 — Synthetic worked example does not demonstrate reproducible derivation of its gate outcomes
**Severity: Major**

The example provides fictional inputs and explicit disclaimers, but:
- access values 70, 95 and 98 have no defined scale semantics;
- no rule maps those values and evidence statuses to the gate dispositions;
- Option B is described as having verified safeguards, but the exact unmet conditions that make it CONDITIONAL are not enumerated;
- Option C receives a limited service-screen PASS despite a partial appeal/correction channel, without explaining whether the channel is a mandatory service condition, a separate rights condition or a condition precedent;
- no evidence bundle, reviewer disagreement or decision rationale is recorded at field level.

**Risk:** The example demonstrates the intended conclusion, but does not demonstrate that the procedure produces that conclusion consistently from the stated inputs.

**Required correction:**
- Separate each option's rights gate, service gate, feasibility gate and final project disposition.
- Define the fictional access scale or remove the ordinal values.
- List every condition for B, its owner, verification evidence and whether it blocks pilot launch or expansion.
- Explain the exact scope of C's PASS and whether the partial appeal channel blocks a rights clearance.
- Include the full decision record and a step-by-step rule application.

### B2-10 — The example is not a complete sensitivity or Pareto reproducibility test
**Severity: Major**

The example states that uncertainty should be tested once data exist, but contains no actual alternative-range test, rank-reversal test, Pareto comparison or reproducible calculation. Avoiding invented confidence intervals is correct; it does not remove the need for a fully specified fictional sensitivity test using explicitly arbitrary test ranges.

**Risk:** Acceptance tests AT-07, AT-08 and AT-12 are asserted but not demonstrated by the example.

**Required correction:**
- Use explicitly synthetic ranges and demonstrate when a ranking or dominance relationship changes.
- Show a case where model disagreement changes the comparison.
- Demonstrate how missingness or a proxy changes the eligibility or ranking conclusion.
- Include calculations in plain text or a small reproducible table; do not imply statistical precision.
- Ensure all synthetic values remain clearly segregated from the national baseline.

### B2-11 — Distributional incidence protocol lacks a complete policy counterfactual and indirect-incidence method
**Severity: Major**

The protocol is strong on who/what/when/where, intra-household limitations and service take-up. It does not prescribe a common counterfactual/baseline method or a systematic way to capture indirect incidence through prices, wages, employment, taxes, supply chains, regional spillovers and behavioral responses.

**Risk:** Direct beneficiaries and recipients may be counted while indirect burdens and general-equilibrium effects are omitted. A policy can appear progressive at the transfer stage while its financing or price effects are regressive.

**Required correction:**
- Require a stated counterfactual and baseline period for each policy appraisal.
- Map direct, indirect and induced channels, with a clear distinction between measured effects and modelled pathways.
- Track financing incidence as well as benefit incidence.
- State which effects cannot be estimated and how that uncertainty affects conclusions.
- Avoid adding correlated effects more than once.

### B2-12 — Stakeholder and affected-group participation is not yet a safe, reproducible method
**Severity: Major**

The package calls for voluntary, accessible, safe participation and records selection, non-response and conflicts. It does not specify a minimum protocol for risk assessment, informed consent, recruitment channels, accessibility accommodations, safeguarding, secure handling, compensation/undue influence, withdrawal, complaints or safe non-participation.

**Risk:** Consultation can unintentionally expose participants to retaliation, over-represent accessible groups, or be presented as meaningful participation when important groups were absent.

**Required correction:**
- Add a stakeholder evidence protocol before conducting primary research.
- Define a pre-contact risk assessment and a stop rule where safe participation cannot be assured.
- Document recruitment, informed consent, accessibility, non-response, withdrawal and data minimization.
- Do not publish identifying or granular data that could expose participants.
- Treat unsafe or absent participation as an evidence limitation, never as consent.

### B2-13 — Independent monitoring is required but its independence and stop authority are underspecified
**Severity: Major**

The documents repeatedly rely on an independent monitor, yet do not define the monitor's appointment, funding, tenure, access to records, protection from interference, reporting line, publication rights or authority to trigger a pause.

**Risk:** The monitor may be nominally independent while practically controlled by the policy sponsor or unable to intervene.

**Required correction:**
- Define functional and financial independence criteria.
- Specify access rights, reporting channels, publication protections and conflict rules.
- Identify who has legal and operational authority to stop or pause implementation.
- Distinguish monitor recommendation from binding stop authority.
- If no independent monitoring arrangement exists, retain the relevant gate as not cleared.

### B2-14 — Cross-document dependencies and terms remain partly uncontrolled
**Severity: Moderate**

The package references the Welfare Framework, Rights Framework, Decision Analysis Protocol and Data Governance work, but does not provide a versioned dependency map or controlled glossary. Terms such as material risk, essential service, credible evidence, high-dependency group, independent monitor, verified safeguard and robust dominance remain capable of differing across documents.

**Risk:** A downstream analysis may silently use a newer or incompatible definition, or treat a draft dependency as approved.

**Required correction:**
- Create a versioned dependency map and shared glossary.
- Define which document is authoritative for each term.
- Record whether each dependency is draft, approved, superseded or unavailable.
- Add a compatibility check before a decision record can be published.

### B2-15 — Publication and release controls are not included in this correction package
**Severity: Moderate — explicitly deferred**

The package index deliberately covers A-01 through A-12. The previous audit's A-13 (glossary/dependency map) and A-14 (release/publication gate) are not closed by this package. The package also lacks a release checklist that ensures a public recommendation carries its gate outcomes, uncertainty, dissent, reviewer status, distributional effects and conditions.

**Risk:** The project could publish a polished conclusion detached from the limitations and unresolved objections that qualify it.

**Required correction:**
- Treat A-13 and A-14 as open findings, not implicitly resolved.
- Add a publication gate before any decision-grade report or policy recommendation is released.
- Require disclosure of review independence, unresolved findings, dissent, uncertainty and withheld information.

### B2-16 — Single-owner operating feasibility has not been demonstrated
**Severity: Moderate**

The package acknowledges that one person may perform multiple roles sequentially for preliminary screening, but it does not assess the workload, bottlenecks, reviewer procurement, maintenance burden or minimum viable operating model. Several requirements depend on legal, service, statistical and community expertise that one owner cannot credibly supply alone.

**Risk:** The formal framework may be too demanding to operate, leading to undocumented shortcuts or the appearance of compliance without substantive review.

**Required correction:**
- Classify requirements into owner-performed desk work, specialist review and independent assurance.
- Define a minimum evidence package for a low-risk exploratory analysis versus a high-impact decision.
- Provide a no-reviewer / no-safe-participation fallback state.
- Estimate the resource and time requirements only after a pilot workflow; do not weaken critical safeguards merely to fit a single-person model.

## 4. Cross-document consistency test

| Test | Result | Explanation |
|---|---|---|
| Rights gate cannot be overridden by MCDA | **Partial pass** | Repeated clearly, but the authority and evidence rule for assigning/clearing a gate remain incomplete. |
| Undefined service floor does not automatically imply PASS | **Partial pass** | Default HOLD exists; route to CONDITIONAL relies on undefined credible-evidence criteria. |
| Conditional safeguards require verification | **Partial pass** | Verification artifacts are listed; monitor independence and condition-specific acceptance criteria remain incomplete. |
| Indicator quality is multidimensional | **Partial pass** | Dimensions are useful; rating anchors and inter-rater calibration are absent. |
| Distributional effects are not hidden by household averages | **Partial pass** | Explicit caution exists; counterfactual and indirect incidence methods remain incomplete. |
| Scenario states are reproducible | **Fail** | A coding rubric is required but not supplied. |
| Missing data cannot silently support a ranking | **Partial pass** | General rule exists; materiality and uncertainty propagation are not fully operational. |
| Preference elicitation avoids false national consensus | **Partial pass** | Strong principles exist; participant safety and practical elicitation methods are underspecified. |
| Synthetic example can be independently reproduced | **Fail** | Gate outcomes and sensitivity results are not derived through explicit reproducible rules. |
| Single-owner constraints do not create false independence | **Partial pass** | Self-review limitation is acknowledged; external review mechanism is not operationalized. |

## 5. External methodological cross-check

The following public guidance was consulted as a methodological comparison, not as binding law or a template to copy:

- UK Government, *Guide to Making Legislation — Impact Assessment*: describes impact assessment as an ongoing policy-development process and includes problem definition, objectives, options, impacts, valuation, implementation and evaluation. This reinforces the need to connect assessment to the actual decision cycle rather than treat it as a static checklist: https://www.gov.uk/government/publications/guide-to-making-legislation/guide-to-making-legislation-html--2
- Equality and Human Rights Commission, *Assessing impact and the equality duty*: emphasizes assessment early enough to influence the decision, documentation, publication and monitoring of actual impacts. The package should make the timing and feedback loop more explicit: https://www.equalityhumanrights.com/guidance/public-sector/public-sector-equality-duty/assessing-impact-and-public-sector-equality-2
- UK Office for Statistics Regulation, *Spotlight on Quality Framework: Assuring Confidence in Economic Statistics* (2024): stresses fitness for intended use and source-specific assessment, including coverage, missingness, survey design, administrative-data limitations and model assumptions. This supports the package's multidimensional direction but also shows why the proposed grade anchors must be tailored by source type: https://osr.statisticsauthority.gov.uk/publications/spotlight-on-quality-framework-assuring-confidence-in-economic-statistics/
- UK Government Office for Science, *Futures Toolkit*: provides a structured process for uncertainty axes, scenario descriptions, discussion and write-up. The current package needs to go beyond a list of candidate evidence families and define repeatable state coding and scenario selection: https://www.gov.uk/government/publications/futures-toolkit-for-policy-makers-and-analysts/the-futures-toolkit-html

These references do not validate the project's rules, establish legal duties in Iran or substitute for external expert review.

## 6. Remediation priority

### P0 — Critical before any decision-grade policy recommendation
1. B2-01: define the project's decision authority and non-binding jurisdiction.
2. B2-02: operationalize external reviewer qualifications, independence and unavailable-reviewer fallback.
3. B2-03: make rights evidence/materiality decisions reproducible without inventing legal proof standards.
4. B2-04: constrain the emergency exception and its authorization/review path.

### P1 — Major before operational use of the affected protocols
5. B2-05: define the evidence bundle for CONDITIONAL when service floors are undefined.
6. B2-06: anchor indicator quality grades.
7. B2-07: produce actual scenario-state coding rubrics.
8. B2-08: operationalize legitimacy/consent evidence.
9. B2-09: repair and fully specify the synthetic gate example.
10. B2-10: demonstrate uncertainty, sensitivity and Pareto calculations using synthetic ranges.
11. B2-11: add counterfactual and indirect-incidence analysis.
12. B2-12: define safe stakeholder evidence methods.
13. B2-13: define independent monitor criteria and stop authority.

### P2 — Governance and sustainability before routine publication
14. B2-14: shared glossary and dependency map.
15. B2-15: publication/release gate, including the still-open A-14.
16. B2-16: single-owner operating model and specialist-review requirements.

## 7. Audit disposition and closure criteria

**Disposition: CONDITIONAL / NOT PASSED.**

The package is a meaningful design improvement but does not pass operational-readiness review. None of the findings above should be marked closed merely because a proposed correction is written. Closure requires:
- an updated document with explicit owner approval status;
- a test case demonstrating the rule;
- evidence that the rule can be applied without relying on unstated judgement;
- cross-document consistency review;
- where required, review by a qualified person not involved in drafting.

The four source documents remain drafts. No finding is represented as independently validated. No Iranian national estimate, legal conclusion, service threshold or policy recommendation is produced by this audit.

## 8. Suggested next stage

Do not immediately rewrite all four protocols. First resolve the four P0 findings in a tightly scoped **Third Correction Package**:
1. Project Decision Mandate & Non-Binding Authority Statement.
2. External Review and Independence Standard.
3. Rights Evidence and Materiality Decision Matrix.
4. Emergency Exception Authorization and Rapid Review Procedure.

Then re-run the synthetic example. Only after the critical authority and evidence rules work should the project invest in the wider P1 implementation package.

---
**Audit record:** Internal adversarial desk review; not independent external peer review.  
**Repository:** `forgeblueai/iran-national-recovery`
