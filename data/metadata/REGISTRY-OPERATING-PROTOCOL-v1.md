# Registry Operating Protocol v1

**Status:** DRAFT FOR OWNER REVIEW  
**Version:** 1.0.0  
**Created:** 2026-12-20

## 1. Non-negotiable principles
1. Discovery is not validation.
2. Publisher reputation does not substitute for dataset-level assessment.
3. Distinguish original producer, host, compiler, estimator and analyst.
4. Every analytical use names its population, geography, period, indicator and intended inference.
5. Keep observations, administrative records, survey estimates, modelled estimates and forecasts distinct.
6. Preserve conflicting evidence; never silently select the convenient value.
7. Public availability does not grant redistribution rights.
8. Never store sensitive microdata or personal information in this public repository.
9. A dataset can be fit for one use and unfit for another.
10. Registry changes are versioned and reviewable.

## 2. Identity and linkage
Assign immutable IDs and never recycle retired IDs. Source records identify publishers and source families; dataset records identify editions/vintages; indicator records identify operational measures; claim records identify propositions. Link dataset → source, indicator → dataset and claim → evidence item explicitly. Record a portal as host when it distributes another institution's files.

## 3. Artifact acquisition record
Before use, record exact URL/API/document ID; publisher and original producer; UTC access timestamp; release/vintage and reference period; file name, format and byte size; SHA-256 checksum; licence/terms and redistribution decision; source-native storage location or retrieval instructions; transformations; software/environment and code revision; privacy/security classification; and acquisition operator.

Do not invent a checksum without downloading and hashing the exact artifact. Do not publish credentials or signed/private URLs.

## 4. Dataset quality dimensions
Assess separately; do not collapse into one opaque score.

| Dimension | Questions |
|---|---|
| Provenance / authenticity | Is the artifact traceable to the stated producer? Original, mirrored, transformed or compiled? |
| Conceptual validity | Does the definition measure the intended construct? |
| Measurement | How were values collected, coded, estimated or modelled? |
| Coverage | Which people, institutions, regions and periods are included or excluded? |
| Sampling / selection | Frame, design, response rate, weighting and known selection bias? |
| Missingness | What is missing, why, and how treated? Are empty tables meaningful or structural? |
| Timeliness | Observation age and publication lag relative to the question? |
| Revisions | Preliminary, revised, back-cast, spliced or restated? |
| Comparability | Stable definitions, boundaries, prices, currencies and classifications? |
| Uncertainty | Standard errors, confidence intervals, model uncertainty or quality flags? |
| Independence | Which upstream sources or shared inputs does this evidence depend on? |
| Fitness for use | Does it support the exact inference and granularity? |
| Legal / ethical access | Are access, reuse, publication, privacy and confidentiality conditions met? |
| Reproducibility | Can another analyst obtain the same vintage and reproduce the result? |

Each dimension needs a rationale and evidence pointer. Unknown must remain UNKNOWN; it cannot be converted to adequate.

## 5. Fitness-for-use disposition
A disposition must be scoped, e.g. "conditional use for national annual descriptive trend, 2010–2024; not suitable for provincial ranking."

- FIT_FOR_USE: requirements sufficiently supported for the named use; residual limits disclosed.
- CONDITIONAL_USE: allowed only with specified caveats, restrictions or corroboration.
- NOT_ASSESSABLE: essential provenance, method or coverage information unavailable.
- DISPUTED: material conflicts remain.
- REJECTED: unsuitable or unlawful for the intended purpose.

This is not a legal determination and does not imply objective truth. High-impact claims require independent review proportionate to their importance.

## 6. Conflict and dependence protocol
1. Align concept, unit, population, geography, reference period and vintage.
2. Identify observation vs estimate vs projection.
3. Trace upstream inputs and common dependencies.
4. Inspect definitions, revisions, conversions and model assumptions.
5. Preserve each value and explain disagreement.
6. Test whether conclusions change under each defensible value.
7. Escalate unresolved material conflicts; use DISPUTED or CONDITIONAL_USE.
8. Do not average incompatible estimates merely to remove disagreement.

Source count is not an independence count. Maintain a dependency graph where feasible.

## 7. Revisions and change control
Never overwrite a historical vintage without preserving its identifier and checksum. Record correction date, prior/new artifact, reason and affected analyses. Re-run dependent indicators and claims when revisions are material. Record affected reports and decisions. Retire obsolete records with rationale and successor pointer.

## 8. Privacy, security and rights
Before microdata acquisition, document identifiers and re-identification risk; aggregation/suppression rules; lawful access and terms; retention/deletion obligations; secure storage and access control; and incident response. Do not publish row-level microdata, restricted datasets, personal information or credentials.

## 9. Minimum release gate for a dataset-derived claim
Before publication: exact dataset and vintage identified; source chain documented; method and transformation code available where permitted; definitions, coverage and limits stated; conflicts and dependencies assessed; uncertainty and missingness disclosed; reproducibility demonstrated or limitation declared; legal/privacy review completed where applicable; review status represented honestly.

## 10. Initial operating priority
1. Compare HEIS 1403/1404 artifacts and review their methodology.
2. Review LFS 1403 source artifacts and survey design.
3. Capture IMF WEO October 2026 and World Bank MPO 2026 vintages for macro context, explicitly distinguishing forecasts from observations.
4. Create an indicator-level dependency map before comparing household outcomes with macro aggregates.

This is a proposed work sequence, not a finding that any dataset has passed quality review.