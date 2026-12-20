# Phase 0 Research Governance Audit — Audit 001

**Audit date:** 2026-12-20  
**Scope:** Repository documents and accessible GitHub metadata  
**Type:** Internal desk review / adversarial document audit  
**Status:** Findings recorded; corrective decisions not yet approved  
**Disposition:** **Conditional / not passed. Phase 0 is not ready to close.**

## 1. Executive conclusion

The project has a sound high-level orientation: public welfare rather than political victory is the objective; the research is nonpartisan; claims should be traceable; hypotheses are explicitly untested; and rights, distributional effects, uncertainty and failure modes are acknowledged.

However, the governance package is not yet operational enough to support authoritative national baseline measurement or policy ranking. Several essential concepts are stated as principles but lack measurable definitions, decision rules, accountable procedures or objective exit criteria.

The six principal blockers are:
1. Social welfare has no approved operational measurement architecture.
2. Fundamental rights and minimum essential-service constraints are not translated into reviewable safeguards.
3. Domestic scenarios mix institutional pathways, executive authority and implementation capacity.
4. Multi-objective optimization lacks rules for constraints, Pareto analysis, weights and trade-offs.
5. Evidence and data governance lack a sufficiently operational source registry, lineage and conflict protocol.
6. Independent review is acknowledged in principle but is not yet operationally available under a single-owner model.

These are design gaps, not evidence that the project mission is wrong.

## 2. Scope and limitations

Reviewed:
- RESEARCH_CHARTER.md
- RESEARCH_GOVERNANCE.md
- RESEARCH_POLICY.md
- project-management/DECISIONS.md
- ROADMAP.md
- research/HYPOTHESES.md
- research/future-scenarios/SCENARIO-FRAMEWORK.md
- LICENSE-AND-RIGHTS.md
- data/README.md
- docs/methodology/INDICATOR-REGISTER-TEMPLATE.md
- repository metadata, recent commits, available labels and public file tree.

The audit examined internal consistency, operational completeness, ambiguity, falsifiability, data provenance, governance feasibility, rights safeguards and Phase 0 exit criteria.

Not performed:
- external peer review or stakeholder consultation;
- legal opinion;
- empirical validation of Iranian statistics;
- code or data-pipeline testing;
- verification of branch-protection settings.

The branch-protection endpoint returned HTTP 403 to the available GitHub integration. Therefore, branch-protection status is unknown, not confirmed absent.

## 3. Findings

Severity:
- **Critical blocker:** must be resolved before Phase 0 closes.
- **Major:** should be resolved before affected research is treated as decision-grade.
- **Moderate:** should be addressed before public scale-up or formal publication.

### F0-01 — Welfare objective is not operationally defined
**Severity: Critical blocker**

The charter lists many objectives but does not define social welfare as a measurement construct: dimensions, indicators, population units, distributional lens, deprivation thresholds or interpretation rules.

GDP growth can coexist with falling real household consumption, deteriorating health, unsafe housing, insecurity or widening regional inequality. A national average or composite score could conceal severe deprivation.

**Required correction:**
- Adopt a multidimensional welfare architecture, not one headline index.
- Separate current well-being outcomes from resources and risks affecting future well-being.
- Measure levels and distributions across income/consumption groups, regions, age groups, sex where relevant and lawful, and other groups where safe and statistically defensible.
- Track absolute deprivation as well as relative inequality.
- Keep objective outcomes and subjective well-being distinct but complementary.
- State where evidence does not support disaggregation.

**Candidate references, not templates to copy:** OECD Well-being Framework and UNDP Human Development Index. OECD covers 11 dimensions of current well-being and resources for future well-being, while considering inequality. UNDP explicitly notes that HDI is partial and does not fully reflect inequality, poverty, human security or empowerment.

### F0-02 — Rights and essential-service constraints are not operational
**Severity: Critical blocker**

The charter says fundamental rights and minimum essential services are constraints rather than tradeable costs. It does not specify the reference standards, prohibited or presumptively unacceptable impacts, service guarantees, assessment procedure, complaint route or remedies.

Without an explicit framework, a model could quietly trade away rights concerns through numerical weights.

**Required correction:**
- Create a Rights and Essential Services Safeguards Framework.
- Treat rights compliance as a gate/constraint, not an ordinary weighted objective.
- Require impact assessments for major policies: affected groups, legal basis, necessity, proportionality, safeguards, remedy and review.
- Define minimum-service indicators and explain their evidentiary basis. Do not invent thresholds where no defensible standard exists.
- Record unresolved legal questions as unresolved; do not present this research as legal advice.

### F0-03 — Domestic scenarios conflate different dimensions
**Severity: Critical blocker**

A, B and C are presented as three alternatives: reform within the existing framework; broad executive authority; institutional transition. These are not necessarily mutually exclusive. B describes the scope of executive authority, while A and C describe institutional pathways. This risks attributing outcomes to one label while several mechanisms change simultaneously.

**Required correction:**
Separate at least:
1. Institutional pathway and continuity: continuity/reform, staged transition, or high-disruption transition where analytically justified.
2. Executive mandate and authority: ordinary, expanded but bounded, or exceptional and time-limited.
3. Accountability constraints: judicial review, legislative oversight, audit, transparency, public contestability, sunset clauses and remedies.
4. Implementation capacity: administrative competence, coordination, staffing, fiscal capacity and local delivery.

Do not assume expanded authority improves execution. Model capture, arbitrary use, information distortion, weak oversight and reversal risk. Do not assume institutional transition necessarily fails; examine both transition risks and potential gains.

Recalculate the scenario matrix only after dimensions and combinations are operationally defined. A larger matrix is not automatically better; avoid redundant or impossible combinations.

### F0-04 — Multi-objective optimization lacks a decision protocol
**Severity: Critical blocker**

The decision to optimize resource allocation is recorded, but there are no declared rules for:
- non-negotiable constraints;
- normalization and comparability;
- weights and who sets them;
- Pareto-efficient alternatives;
- distributional priority to the worst-off;
- uncertainty and robustness;
- value judgments that mathematics cannot resolve.

A Pareto frontier does not select a single policy. Final selection requires an explicit and accountable decision rule.

**Required correction:**
- Apply legal, rights and minimum-service feasibility gates first.
- Report objective-specific outcomes and distributional impacts before aggregation.
- Publish Pareto-efficient alternatives and dominated options.
- If weights are used, disclose their origin and sensitivity; test multiple plausible weight sets.
- Show which alternatives win under different value assumptions and where no robust winner exists.
- Separate technical model outputs from legitimate human decisions about acceptable trade-offs.

### F0-05 — Evidence policy needs operational provenance and conflict rules
**Severity: Major**

The source hierarchy and metadata requirements are a good start, but there is no repeatable source-quality assessment or procedure for contradictory official, international, academic, commercial and civil-society estimates.

**Required correction:**
- Create a source registry with stable Source IDs and dataset/version IDs.
- Record original producer, publisher, intermediaries, material funding, publication/revision dates, retrieval date, reference period, definitions, transformations and access terms.
- Distinguish source authority from reliability for the specific indicator.
- Identify publications that depend on the same underlying dataset; derivative reports are not independent corroboration.
- Preserve conflicting values and explain differences in definition, period and method. Do not force reconciliation where evidence cannot decide.
- Use quality grades with explicit criteria, not an opaque single score.

### F0-06 — Data governance is not a full lifecycle policy
**Severity: Major**

The data README covers directories and basic restrictions but not the complete lifecycle, privacy and re-identification risks, retention, access control, provenance, incident handling or publication review.

**Required correction:**
Define: discover → access → rights/privacy review → preserve source/version → transform → validate → analyze → publish or restrict → correct/retire.

Include lawful access and license review, data minimization, disclosure-risk review, reproducible transformations and lineage, retention/deletion rules, security incident handling and reasons when data cannot be shared. Public accessibility does not automatically mean lawful or safe redistribution.

### F0-07 — Independent review is described but not operationally available
**Severity: Major**

The governance document correctly says self-review is not independent review. It does not define how review status is represented when no external reviewer is available.

**Required correction:**
Use distinct labels:
- Owner self-review;
- Adversarial checklist completed;
- External reviewer invited;
- External review received;
- Independent review completed (only when independence criteria are met);
- Review declined or unavailable.

Record scope, affiliation where safe, conflicts, access to evidence, date, limitations and resulting changes. Never use independent as a decorative title.

### F0-08 — Policy work lacks a common theory-of-change format
**Severity: Major**

Current policy criteria are broad but do not require a causal chain from intervention to outputs, outcomes and welfare effects.

**Required correction:**
For every policy option document the baseline, mechanism, assumptions, dependencies, implementation authority, responsible institution, inputs, activities, outputs, outcomes, time lags, beneficiaries, adversely affected groups, costs, financing, indicators, counterfactual/evaluation design, failure modes, reversibility, review triggers and remedies.

### F0-09 — Public participation and affected-group evidence are underdeveloped
**Severity: Major**

A research-question issue template is not a public consultation or affected-group evidence protocol. A nonpartisan project can still systematically miss the experiences of people affected by policy.

**Required correction:**
Define safe, voluntary and non-extractive qualitative research. Explain sampling limits, selection bias, consent, anonymization, retaliation risks, translation, accessibility and how anecdotal testimony differs from representative evidence. Do not claim to speak for the population.

### F0-10 — Decision records lack full provenance
**Severity: Moderate**

The decision register identifies working choices and open questions, but entries lack decision date, decision authority, rationale, alternatives, evidence, consequences, review trigger and superseding decision.

**Required correction:** Extend future decision records with these fields. Preserve existing choices as historical records; do not silently relabel proposals as adopted or rewrite decision history.

### F0-11 — Phase 0 exit gate is too subjective
**Severity: Major**

"Governance documents reviewed; unresolved issues explicitly logged" is insufficient. A phase could pass despite unresolved critical blockers.

**Required correction:** Adopt explicit pass/fail criteria. Critical blockers must be closed or explicitly accepted by the owner with reasons and compensating safeguards. Rights and data-provenance blockers must not be silently waived before publishing decision-grade claims.

### F0-12 — Repository controls could not be fully verified
**Severity: Moderate**

The available integration could read repository files, metadata and labels. It could not read branch protection because the endpoint returned HTTP 403. The issue template references a research-question label, but that label was not present in the accessible label list; the template may therefore fail to apply the intended label.

**Required correction:**
- Verify branch protection and required review settings directly in GitHub settings.
- Decide whether direct commits to main are acceptable for a single-owner research repository or whether changes should use pull requests.
- Create the research-question label or remove it from the issue template.
- Review repository permissions periodically.

No repository setting was changed during this audit.

## 4. Elements to retain

The following are useful and should remain open to criticism:
- welfare and quality of life, rather than political-faction success, as the mission;
- nonpartisanship combined with explicit human-rights commitments;
- distinction between observation, estimate, inference, hypothesis and recommendation;
- refusal to treat earlier conversational estimates as validated baseline facts;
- inclusion of failed and mixed comparative cases;
- explicit consideration of distributional effects and unintended consequences;
- separation of public research outputs from sensitive private operational material;
- design for continuity under one human owner;
- the principle that publication or approval never makes a claim immune from criticism.

## 5. Proposed remediation sequence

These are audit recommendations, not yet owner-approved project decisions.

| Priority | Remediation | Deliverable | Closure evidence |
|---|---|---|---|
| P0-1 | Define welfare measurement | Welfare Framework v0.1 | Dimensions, current/future distinction, distributional breakdowns, indicator rules and limitations |
| P0-2 | Define rights/service safeguards | Rights & Essential Services Framework | Review gates, minimum-service methodology, impact assessment and remedy requirements |
| P0-3 | Redesign scenario dimensions | Scenario Architecture v0.2 | Distinct dimensions, operational definitions, feasible combinations and failure pathways |
| P0-4 | Define decision analysis | Decision Analysis Protocol | Constraint gates, Pareto reporting, transparent weights and sensitivity |
| P1-1 | Establish evidence registry | Source Registry Schema | Stable IDs, lineage, versioning, source quality and conflict protocol |
| P1-2 | Complete data lifecycle policy | Data Governance v0.2 | Privacy, rights, security, retention, disclosure and correction controls |
| P1-3 | Operationalize review status | Review Protocol | Honest independence labels, conflict disclosures and review records |
| P1-4 | Define policy evaluation format | Policy Evaluation Template | Causal chain, costing, distribution, implementation and evaluation fields |
| P1-5 | Define qualitative evidence protocol | Stakeholder Evidence Protocol | Consent, sampling, safety, accessibility and limitations |
| P2-1 | Improve decision provenance | Decision Record Template | Dated decisions with rationale, alternatives, evidence and review triggers |
| P2-2 | Verify repository controls | Repository Control Checklist | Branch protection/access and issue-label status verified |

## 6. Proposed Phase 0 exit criteria

Phase 0 should close only when:
1. The welfare framework is approved as a measurement architecture, including its limitations.
2. Rights and essential-service safeguards are defined sufficiently to review a policy proposal.
3. Scenario dimensions distinguish institutional pathway, authority and implementation capacity.
4. The decision-analysis protocol prevents rights and minimum-service constraints from being hidden in weighted scores.
5. Source registry and data lifecycle rules are ready before baseline data collection.
6. Review labels distinguish self-review from genuine independent review.
7. Policy and qualitative-evidence templates exist before recommendations or stakeholder claims are published.
8. The owner has reviewed and explicitly accepted or rejected each audit recommendation.
9. Repository controls are verified or their unknown status is documented as an accepted limitation.

**Phase 1 may begin with a non-numeric baseline architecture and source discovery while remediation is underway. It should not publish authoritative national baseline estimates or policy rankings until the relevant P0 gates are closed.**

## 7. External methodological references

These are methodological references, not endorsements or templates to copy:
1. OECD Well-being Data Monitor: https://www.oecd.org/en/data/tools/well-being-data-monitor.html
2. OECD How's Life? Database Definitions and Metadata: https://www.oecd.org/content/dam/oecd/en/topics/policy-sub-issues/measuring-well-being-and-progress/oecd-well-being-database-definitions.pdf
3. UNDP Human Development Index: https://hdr.undp.org/data-center/human-development-index
4. World Bank Measuring Poverty: https://www.worldbank.org/ext/en/topic/poverty/measuring-poverty
5. World Bank Poverty and Inequality Platform Methodology Handbook: https://worldbank.github.io/PIP-Methodology-2022-05/

## 8. Audit disposition

**Disposition: Conditional / not passed.**

The current documents are a useful draft foundation but do not establish operational readiness for authoritative baseline measurement or policy optimization.

No existing decision has been silently changed by this report. All remediation items remain recommendations pending explicit owner review.
