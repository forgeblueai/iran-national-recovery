# Rights Evidence & Materiality Decision Matrix v0.1

**Status:** DRAFT FOR OWNER REVIEW — not approved  
**Responds to:** B2-03 and related B2-05  
**Applies with:** Rights Decision Authority; Essential Services Interim Protection; Welfare Indicator Quality protocols.

## 1. Scope and boundary

This is a research-screening aid, not a universal legal test, legal proof standard, probability calculator, numeric risk score or mechanism to trade away rights. The applicable legal test must be identified separately for each right, jurisdiction, actor and measure. If not established, record **LEGAL TEST NOT ESTABLISHED**.

## 2. Required harm-pathway record

Create one record per material pathway. Do not merge distinct pathways merely because they concern the same policy.

| Dimension | Required question | Descriptive classification |
|---|---|---|
| Pathway | What action/omission could cause what harm, through which mechanism? | Specific causal narrative |
| Right/service interest | Which protected interest or essential-service function may be affected? | Named construct; legal applicability assessed separately |
| Severity | How serious could the consequence be? | Limited; serious; very serious; potentially catastrophic; unknown |
| Scale | How many people/what share of relevant population may be exposed? | Isolated; localized; substantial; widespread; unknown/not estimable |
| Duration | How long may exposure/consequence persist? | Brief; recurring; prolonged; persistent; unknown |
| Reversibility | Can harm be fully and promptly remedied? | Readily reversible; partly reversible; difficult; effectively irreversible; unknown |
| Exposure/dependency | How directly exposed and how dependent are people? | Low; moderate; high; acute dependency; unknown |
| Distribution | Which groups/locations/individuals bear the burden? | Identified; potentially excluded; unknown coverage |
| Evidence confidence | How reliable/relevant is evidence for this pathway? | High; moderate; low; contested; insufficient; not assessable |
| Mitigation | Is mitigation merely proposed or operationally verified? | Proposed; funded; tested; independently verified; failed; unknown |
| Residual risk | What remains after verified mitigation? | Narrative, not composite score |
| Legal status | What does qualified legal analysis establish? | Not reviewed; uncertain; no incompatibility identified within scope; potential incompatibility; qualified legal conclusion |
| Disposition | What follows under applicable project protocols? | PASS/CONDITIONAL/HOLD/REJECT-REDESIGN/NOT ASSESSABLE |

Every category requires a rationale and evidence references. These descriptors are not legal categories or fixed thresholds.

## 3. Qualitative anchors

**Severity**
- **Limited:** modest impairment with no identified threat to basic functioning, safety or effective access; justify carefully.
- **Serious:** meaningful impairment of health, livelihood, access, dignity or a protected interest.
- **Very serious:** substantial risk to life, integrity, essential treatment, basic subsistence, liberty or effective access to an essential service.
- **Potentially catastrophic:** death, mass serious injury, widespread deprivation, irreversible destruction of a protected interest or systemic loss of a life-sustaining service may plausibly result.
- **Unknown:** evidence does not support a defensible characterization.

**Scale**
- **Isolated:** one/few identified cases; not automatically unimportant.
- **Localized:** concentrated in a place, facility, system or group.
- **Substantial:** meaningful part of relevant population or multiple connected locations.
- **Widespread:** many locations/groups or large share of relevant population.
- **Unknown/not estimable:** denominator, coverage or observation inadequate.

Never infer low scale from low complaint counts where complaint access is weak or unsafe.

**Duration and reversibility:** distinguish exposure from lasting consequence; formal restoration from actual recovery; and compensation from restoration of health, dignity, liberty or lost opportunity. A temporary policy can cause irreversible harm.

**Exposure and distribution:** identify who is exposed, alternatives, dependency and indirect effects. Screen for high-dependency users and potentially excluded populations where relevant; do not assert their presence or impact without evidence.

## 4. Evidence quality

Assess provenance/authenticity; method and fitness for claim; time/geographic relevance; population coverage and selection bias; independence/incentives; consistency; transparency/reproducibility; and safe access/under-reporting risk.

Corroboration is not a source count. Multiple reports derived from one dataset are not independent confirmations. One well-documented incident may establish a mechanism or individual harm without establishing prevalence.

## 5. Difficult evidence conditions

### Low-probability / high-consequence
Do not multiply an uncertain probability by severity and allow a low expected value to erase potentially catastrophic consequences. Examine mechanism credibility, exposure, prevention, containment, fallback, reversibility and specialist review. Retain HOLD where a credible severe pathway cannot be bounded or mitigated. Unsupported imaginable scenarios are not established risks.

### Conflicting evidence
Preserve sources and versions; align populations, periods, definitions and units; inspect independence, incentives and missingness; classify the disagreement; seek targeted evidence or second review. If the conflict could change the gate, mark **DISPUTED** and HOLD the affected intended use. Do not average incompatible estimates.

### Single high-credibility incident
Treat it as a credible signal and evidence that a mechanism may occur; do not infer prevalence. For severe consequences it may justify investigation and interim protection without proving widespread impact.

### Missing group data
Record why a group is absent; do not code it as unaffected. Seek safe alternative evidence and state inference limits. If missingness could conceal material harm and no defensible bound exists, retain HOLD.

### Serious but reversible harm
Reversibility does not make harm acceptable. Examine severity during exposure, duration, access to remedy, timely correction and whether all affected people can actually access relief.

### Legal uncertainty plus plausible service harm
Keep legal and operational questions separate. Obtain qualified legal review and service expertise. Legal uncertainty is not permission to proceed; apply the interim service protocol and HOLD where its criteria are met.

## 6. Disposition sequence — no composite score

1. Identify hard constraints: applicable obligations, non-derogable rights where relevant and adopted project constraints. They are not MCDA criteria.
2. Assess evidence adequacy. Material missing/unsafe/contradictory evidence may require NOT ASSESSABLE or DISPUTED and HOLD.
3. Characterize severity, scale, duration, reversibility, exposure, distribution and confidence separately.
4. Distinguish proposed, funded, operationally tested and independently verified mitigation.
5. A credible pathway to very serious/catastrophic harm that cannot be bounded or mitigated leads to HOLD/REDESIGN pending evidence or safer design.
6. Legal incompatibility must be reasoned by qualified legal analysis; the project does not adjudicate.
7. Conditional progression is possible only when residual risk is bounded, conditions are specific/verifiable and other protocols permit it.
8. Record rationale, contrary evidence and dissent.

No arithmetic sum, weighted score, expected-value calculation or MCDA rank overrides a hard constraint or HOLD rule.

## 7. Project evidence responsibility — not legal burden

The proposal sponsor has the practical responsibility to provide enough information to assess foreseeable material risks and demonstrate claimed safeguards. Researchers must test that evidence, seek contrary evidence and disclose uncertainty. This does not define or shift any legal burden or standard of proof. Those require qualified jurisdiction-specific legal review.

Avoid both false reassurance (absence of evidence treated as safety) and unbounded precaution (unsupported possibility treated as established harm).

## 8. Synthetic micro-cases

All cases are fictional and demonstrate process only.

| Case | Evidence | Required treatment |
|---|---|---|
| S1 | One authenticated report of interruption to life-sustaining service; no prevalence data | Investigate promptly; do not infer prevalence; assess interim protection and recurrence |
| S2 | Several reports derived from one unverified feed | Not independent corroboration; inspect provenance and lineage |
| S3 | Remote group unobserved because collection is unsafe | Mark coverage unknown; seek safe alternative; HOLD if material risk cannot be bounded |
| S4 | Low estimated frequency; plausible irreversible severe harm | Do not rely on expected-value arithmetic alone; assess mechanism and safeguards |
| S5 | Two high-quality sources conflict and outcome changes | Preserve both; investigate; DISPUTED/HOLD |
| S6 | Compensation promised but enrollment/payment untested | Mitigation is proposed, not verified; cannot clear pre-implementation gate |

## 9. Decision record fields

Record: PATHWAY_ID; POLICY_ID/version; right/service interest; causal mechanism; severity/rationale; scale/denominator/limitation; duration; reversibility; exposure/dependency; affected and unobserved groups; evidence IDs; conflicting evidence; confidence/limitations; mitigation status; residual risk; legal review status; disposition/rule applied; dissent; reviewer/date/version.

## 10. Acceptance tests

- **AT-01:** No universal rights-risk score.
- **AT-02:** All material dimensions separately recorded.
- **AT-03:** Low estimated frequency alone cannot clear plausible severe/irreversible harm.
- **AT-04:** Dependent sources are not counted as independent corroboration.
- **AT-05:** Missing groups are not coded as unaffected.
- **AT-06:** Material outcome-changing conflict triggers DISPUTED/HOLD.
- **AT-07:** One incident is not inflated into prevalence.
- **AT-08:** Unverified promises are not safeguards.
- **AT-09:** Screening is not legal adjudication.
- **AT-10:** MCDA cannot override rights/service constraints.

## 11. Limitations and references

Owner adoption, domain calibration and edge-case testing remain pending. No Iran-specific data or thresholds are supplied.

- UN Human Rights Committee, General Comment No. 29 (2001): https://docstore.ohchr.org/SelfServices/FilesHandler.ashx?enc=TSELFEApUBlnwpFD%2Bmg%2F3UXgHAVSiaaNp6L%2BWIHCuS9nPdtKiUIvNjGsZTxrXb11vYeViGAb4GYBPioKtuHlaC8AgbamkcLhDAAbnGbxd6c%3D
- OHCHR, Reporting under the ICCPR: https://www.ohchr.org/Documents/Publications/Reporting-ICCPR-Training-Guide.pdf
- OECD, How's Life? 2024: https://www.oecd.org/en/publications/how-s-life-2024_90ba854a-en/full-report/component-5.html

References inform analytical discipline; they do not supply a universal legal standard or Iran-specific threshold.
