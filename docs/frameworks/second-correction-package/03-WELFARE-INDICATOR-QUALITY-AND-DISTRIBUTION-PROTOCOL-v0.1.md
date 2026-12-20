# Welfare Indicator Quality & Distribution Protocol v0.1

**Status:** DRAFT FOR OWNER REVIEW — not approved  
**Package:** Second Correction Package responding to A-05, A-06 and A-07  
**Applies with:** Welfare Framework v0.1; Data Governance documents when approved  
**Purpose:** Make indicator selection, quality judgements, omissions, distributional incidence and uncertainty reproducible.

## 1. Scope and governing rules

This protocol governs the assessment and reporting of welfare indicators. It does not establish national estimates, deprivation thresholds or legal service floors.

Rules:
- Preserve the construct being measured; do not confuse availability of data with importance of a domain.
- Keep outcome, input, output, determinant and contextual variables distinct.
- Publish raw units and metadata alongside any normalized values.
- Treat missingness, coverage gaps and unsafe disaggregation as findings, not zeroes.
- A quality profile is multidimensional; do not hide weaknesses inside one opaque grade.
- Reuse of evidence in both welfare and rights analysis is permitted, but the same impact must not be double-counted as two independent benefits.

## 2. Domain-to-construct crosswalk

The following crosswalk is a starting checklist, not a claim that every construct is a standalone domain. Each construct must have an owner domain, cross-cutting tags and explicit overlap rules.

| Construct to check | Candidate primary placement | Cross-cutting tags / boundary rule |
|---|---|---|
| Food security and nutrition | Material security / health | Separate availability, affordability, dietary adequacy and nutrition outcomes |
| Transport access | Access to services / material conditions | Treat as an enabler when it affects access to work, health, education or civic participation |
| Unpaid care and care burden | Time use / social connection | Disaggregate time burden where safe; distinguish care provision from care quality |
| Energy poverty | Material security / housing | Measure affordability, reliability, safety and ability to meet essential needs |
| Violence and personal insecurity | Personal safety | Sensitive measurement; do not infer prevalence from administrative reports alone |
| Displacement and housing insecurity | Housing / personal safety | Track forced movement, tenure, service continuity and loss of livelihood |
| Access to justice and civic agency | Civic agency / institutional conditions | Rights compliance assessed separately; avoid counting the same remedy access twice |
| Digital access and capability | Digital access or cross-cutting enabler | Record whether it is an outcome, service channel or determinant for each analysis |
| Water and sanitation access | Environmental quality / material security / health | Record service access and health outcomes separately to avoid duplication |
| Social protection access | Material security / institutional delivery | Distinguish legal eligibility, take-up, adequacy, timeliness and exclusion |
| Job quality and labor conditions | Employment and work quality | Distinguish earnings, security, safety, hours, voice and informality |
| Subjective security and stress | Subjective well-being / personal safety | Complement objective measures; do not substitute for them |

For every proposed domain map, conduct an omission review using:
1. lifecycle stages (childhood, working age, older age);
2. crisis conditions (price shock, displacement, illness, service outage);
3. rural, urban and remote access conditions;
4. gendered and intra-household allocation effects;
5. disability and accessibility needs;
6. minority, migrant and otherwise underserved groups where safe and lawful;
7. intersections between service systems.

Document constructs considered, inclusion/exclusion decision, rationale, reviewer and date. The list is revisable when evidence identifies omissions.

## 3. Indicator quality profile

Assess each indicator separately on the dimensions below. Use **Strong / Adequate / Weak / Unknown / Not applicable**, with a short evidence-based justification. Do not calculate an average quality score unless a later approved method demonstrates why aggregation is valid.

| Dimension | Review question |
|---|---|
| Construct validity | Does the measure represent the concept it claims to measure? |
| Coverage and representativeness | Which people, places and periods are covered or excluded? |
| Measurement and sampling error | What uncertainty, bias, non-response or administrative error is known? |
| Timeliness | Is the reference period recent enough for the decision? |
| Comparability | Are definitions stable across time, geography and sources? |
| Provenance and reproducibility | Can source, version, method and transformation be retrieved? |
| Independence and incentives | Does the producer have incentives or institutional dependence that may affect reporting? |
| Revision and break history | Are revisions, rebasing and methodological breaks documented? |
| Disaggregation and privacy | Can relevant groups be observed without unsafe disclosure or unreliable small samples? |
| Accessibility and interpretability | Can intended users understand units, limitations and practical meaning? |

### 3.1 Overall usability disposition

- **Usable:** no material weakness undermines the intended use; limitations remain disclosed.
- **Usable with restrictions:** suitable only for specified populations, periods, comparisons or descriptive purposes.
- **Provisional:** promising but material validation or coverage work remains; cannot alone support a high-stakes decision.
- **Disputed:** credible sources or methods materially conflict and reconciliation is incomplete.
- **Unusable for stated purpose:** construct, provenance, coverage or reliability is too weak for the proposed inference.

A single indicator may be usable for trend description but unusable for causal attribution or subgroup ranking. State the intended-use boundary.

## 4. Conflicting sources and data reconciliation

When estimates conflict:
1. preserve each estimate and its source/version;
2. align construct, population, geography, reference period and unit;
3. inspect sampling, administrative coverage, definitions, revisions and transformations;
4. identify shared upstream datasets so multiple reports are not misrepresented as independent corroboration;
5. explain whether the difference is methodological, temporal, definitional or unresolved;
6. retain a range or parallel series when reconciliation is not defensible;
7. record the chosen analytical treatment and why alternatives were not selected.

Never select a source solely because it supports a preferred conclusion. Never average incompatible estimates without a valid statistical basis.

## 5. Missingness, proxies and imputation

For each indicator, record missingness by reason where known: not collected, withheld, inaccessible, unsafe to collect, non-response, technical failure, suppressed for privacy, or not applicable.

Proxy use requires:
- explicit label and rationale;
- construct relationship and likely direction of bias;
- population/time/geography limitations;
- sensitivity analysis with and without the proxy where feasible;
- prohibition on presenting proxy values as direct observations.

Imputation is allowed only when methodologically justified, documented, reproducible and accompanied by observed-versus-imputed distinction and sensitivity analysis. For high-stakes rights/service gates, imputation must not be used to manufacture evidence of protection. If missingness could conceal material harm, the relevant decision may remain HOLD.

## 6. Distributional and incidence protocol

For every material policy or trend, report the following dimensions where data permit and collection/publication is safe:

### 6.1 Who
- individuals and households, distinguishing them where possible;
- income/consumption position and deprivation status;
- geography and service catchment;
- age/lifecycle and household composition;
- sex/gender where lawful, safe and methodologically supported;
- disability and accessibility needs where responsible data exist;
- employment, housing and care status;
- groups likely to be excluded from standard administrative or survey frames.

Do not assume household resources are equally shared. If individual allocation is unobserved, state that limitation explicitly.

### 6.2 What and how much
Report absolute change, relative change, baseline level, uncertainty and relevant denominator. Distinguish:
- exposure to a policy;
- eligibility;
- take-up;
- service received;
- effective access and quality;
- final welfare outcome.

### 6.3 When
Show immediate, transition, medium-term and longer-term effects where relevant. Identify delay, cumulative exposure, reversibility and intergenerational consequences. Do not let a favourable final-year average conceal severe transition harm.

### 6.4 Where
Separate national aggregates from regional and local conditions where data quality and privacy allow. Do not infer local service access from national supply totals.

### 6.5 Within-household and intersectional effects
Assess whether benefits and burdens may differ among household members. Use qualitative evidence or suitable microdata where available. Do not infer a person's welfare from household income alone. Where intersections cannot be measured, describe the unobserved dimensions and confidence limits rather than fabricating subgroup estimates.

## 7. Double-counting and causal discipline

Maintain an indicator relationship map. Identify when multiple measures capture the same underlying construct or causal pathway. Distinguish:
- a determinant (e.g. transport access);
- a service output (e.g. clinic visits);
- an outcome (e.g. health status);
- a rights condition (e.g. non-discriminatory access).

Evidence may support multiple lenses, but one underlying benefit must not be added multiple times in an aggregate. Causal claims require an identification strategy and explicit assumptions; otherwise report association.

## 8. Acceptance tests

- **AT-01 Crosswalk coverage:** every candidate construct has a primary placement or documented exclusion.
- **AT-02 Omission review:** lifecycle, crisis, regional, care, disability and intersectional checks are recorded.
- **AT-03 Quality profile:** each indicator has dimension-level ratings and evidence; no unexplained composite grade.
- **AT-04 Intended use:** indicator usability is stated for the actual inference, not generically.
- **AT-05 Conflicting sources:** conflicting estimates and shared upstream sources remain traceable.
- **AT-06 Missingness:** missing values have reason/status and are never silently converted to zero.
- **AT-07 Proxy control:** proxies are labelled, bounded and sensitivity-tested where feasible.
- **AT-08 Distribution:** policy analysis identifies who, what, when and where, with limits disclosed.
- **AT-09 Household limits:** household averages are not represented as individual outcomes.
- **AT-10 Double counting:** construct overlap and causal chain are documented before aggregation.
- **AT-11 Privacy:** no unsafe small-cell or re-identifying publication.
- **AT-12 Reproducibility:** another analyst can trace source, version, transformation and judgement.

## 9. Limitations and owner decisions

The crosswalk is a candidate map and requires review by relevant subject-matter experts and affected groups. Some disaggregation may be unsafe or statistically invalid. This protocol does not authorize collection of sensitive data or override data-protection requirements. Owner approval and data-governance alignment are required before operational use.
