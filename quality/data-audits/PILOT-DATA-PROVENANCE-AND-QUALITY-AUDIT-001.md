# Pilot Data Provenance & Quality Audit 001

**Status:** DRAFT — PARTIAL / NOT ASSESSABLE FOR ANALYTICAL USE  
**Audit date:** 2026-12-20  
**Scope:** Public landing-page, metadata, checksum-publication and methodological-document review  
**Repository:** forgeblueai/iran-national-recovery  
**Related registers:** `data/metadata/SOURCE-REGISTRY-v1.md`, `data/metadata/DATASET-REGISTRY-v1.md`, `data/metadata/REGISTRY-OPERATING-PROTOCOL-v1.md`

## 1. Executive determination

This pilot is a **metadata-level and documentation-level review**, not a completed artifact-level audit.

The public dataset pages were inspected and their visible metadata was cross-checked. The exact ZIP artifacts could not be retrieved in this audit environment; therefore:
- no artifact was downloaded, opened, extracted or hashed by the audit team;
- published SHA-256 strings were recorded as publisher/host assertions, not independently verified checksums;
- no microdata rows were independently profiled;
- no questionnaire, sampling manual, codebook or weighting documentation inside the ZIP supplements was inspected;
- no direct comparison against an authenticated SCI-hosted copy was completed.

**Overall disposition for HEIS 1403, HEIS 1404 and LFS 1403: NOT_ASSESSABLE for decision-grade analytical use at this stage.**

This does not mean the datasets are invalid. It means the evidence currently available does not justify a fitness-for-use approval.

## 2. Scope, evidence classes and limitations

### Evidence classes used

- **PAGE-OBSERVED:** directly visible on the public landing page or document.
- **HOST-ASSERTED:** a claim made by the distributing host, not independently authenticated.
- **SECONDARY-METHODOLOGY:** a methodological description from a secondary source; useful as a lead, not proof of the current edition's design.
- **NOT-VERIFIED:** requires artifact access, producer confirmation or further methodological evidence.
- **ANALYST-CALCULATION:** arithmetic independently recomputed from values displayed on a page.

The audit did not treat the host's designation "original SCI files, unchanged" as proof that the files are authentic or byte-identical to an official SCI release.

### Main limitations

1. The source pages are hosted by Iran Data Hub, which states that it is an independent, non-profit archive and is not affiliated with SCI.
2. The ZIP downloads were not accessible to the audit runtime. This prevents checksum verification and internal file inspection.
3. The official SCI portal was identified as the intended primary producer, but an official canonical artifact URL and a verifiable release record were not established in this audit.
4. The HEIS methodology source inspected is a secondary project document and is not an edition-specific SCI manual for 1403 or 1404.
5. The LFS methodology document inspected is the SCI-branded 1404 annual summary. It is useful evidence about the 1404 survey design, but it does not by itself prove every design detail for the 1403 microdata release.
6. No microdata has been added to this public repository.

## 3. Dataset-by-dataset findings

## 3.1 DS-IR-HEIS-1403

**Landing page:** https://irdatahub.com/en/heis/1403/  
**Host-reported producer:** Statistical Centre of Iran (SCI)  
**Reference label:** Iranian year 1403; host maps it to 2024–25  
**Host-reported package:** 42 CSV tables; 2,520,071 total rows; CSV ZIP 17 MB; supplement ZIP 1.2 MB; original-labelled SCI ZIP 34 MB  
**Host-reported terms:** non-commercial use with credit  
**Page status:** PAGE_INSPECTED  
**Dataset fitness disposition:** NOT_ASSESSABLE

### Findings

1. The page lists three separate packages: CSV distribution, supplement (guides/questionnaires/code lists), and files labelled original SCI files. This is a useful separation of transformed distribution from source-native material, but the actual transformations and source equivalence have not been tested.
2. The 42 displayed table row counts sum exactly to the page's stated 2,520,071 rows. **ANALYST-CALCULATION: pass for internal page arithmetic only.** This does not authenticate the package.
3. The page reports 18,158 rural household records in `r1403p2` and 19,347 urban household records in `u1403p2`, for 37,505 household-table rows in total.
4. Two tables, `r1403p3s10` and `u1403p3s10`, are explicitly shown as header-only with zero rows. The substantive meaning of this absence is UNKNOWN. It must not be interpreted as zero expenditure, zero incidence or absence of the relevant phenomenon without inspecting the questionnaire, skip logic, codebook and original files.
5. The preview exposes an `Address` field used as a linking key across tables and a `weight` field in household-level tables. Their exact construction, uniqueness, stability, geographic meaning and privacy risk are UNKNOWN.
6. The page states that an official variable list readable as a separate file is not available on the page and directs users to the guide PDF inside the supplement. Consequently, variable semantics cannot be approved from column names alone.
7. The host publishes the following SHA-256 strings:
   - `HEIS-1403-csv.zip`: `2d1c2046df096784de5a4d3fe068e965fa0733b2b28f4cbc323cd1287b80472f`
   - `HEIS-1403-supplement.zip`: `1372193e1d2d11824ec81ccf22d923ca28ef66834017d1d6d7ccb6d6fef52deb`
   - `HEIS-1403-original.zip`: `b595e929aaf4d28bc2753ca7304e0dc0c6df2b65b10fc0f64459c3b70100c3f3`

   These are **HOST-ASSERTED expected hashes**. They have not been recomputed against downloaded artifacts.

### Quality assessment

| Dimension | Current result | Reason |
|---|---|---|
| Landing-page identity | PAGE-OBSERVED | Page identifies SCI as original source. |
| Artifact authenticity | NOT-VERIFIED | No file-level comparison or official release record. |
| Internal package integrity | PARTIAL | Page table counts reconcile; ZIP not inspected. |
| Questionnaire / definitions | NOT-VERIFIED | Supplement unavailable to this audit. |
| Sampling frame and design | NOT-VERIFIED | Edition-specific SCI documentation not inspected. |
| Weight definition and calibration | NOT-VERIFIED | Column name and sample preview are insufficient. |
| Missingness / nonresponse | NOT-VERIFIED | No microdata profile or field documentation. |
| Geographic representativeness | NOT-VERIFIED | Province/stratum/PSU detail and precision not checked. |
| Privacy and re-identification | NOT-VERIFIED | `Address` field semantics and disclosure controls unknown. |
| Licence / redistribution | RESTRICTED / REVIEW REQUIRED | Host states non-commercial use with credit; exact redistribution permissions need legal review. |
| Reproducibility | NOT-VERIFIED | No downloaded vintage, code or reproduced indicator. |

## 3.2 DS-IR-HEIS-1404

**Landing page:** https://irdatahub.com/en/heis/1404/  
**Host-reported producer:** SCI  
**Reference label:** Iranian year 1404; host maps it to 2025–26  
**Host-reported package:** 42 CSV tables; 2,421,242 total rows; CSV ZIP 14 MB; supplement ZIP 2.0 MB; original-labelled SCI ZIP 27 MB  
**Host-reported terms:** non-commercial use with credit  
**Page status:** PAGE_INSPECTED  
**Dataset fitness disposition:** NOT_ASSESSABLE

### Findings

1. The page reports 42 tables and 2,421,242 total rows. The 42 displayed table row counts sum exactly to the reported total. **ANALYST-CALCULATION: pass for internal page arithmetic only.**
2. Household-table rows are reported as 17,856 rural and 18,768 urban, totalling 36,624.
3. The same two table families, `r1404p3s10` and `u1404p3s10`, are listed as header-only with zero rows. Their meaning remains UNKNOWN.
4. The main table schema appears structurally similar to 1403 in the page preview, including `Address`, `Fasl` and `weight`; this is not sufficient to establish stable definitions, coding or weighting across years.
5. A displayed preview row contains a blank `weight` value. This is only a preview observation and does not establish the frequency, cause or treatment of missing weights in the full file. It must be checked against the exact artifact and documentation before use.
6. The page says the official variable definitions are in the guide PDF inside the supplement; that document has not been inspected.
7. The host publishes the following SHA-256 strings:
   - `HEIS-1404-csv.zip`: `b3f7d647eac5f3acd49d414e57491b75434f2ad134c0417c65422b5a27474d46`
   - `HEIS-1404-supplement.zip`: `5ee646366e739ace6cfb6a8c9f5d273b89afd9ea60001a413d52ccec46d72b4c`
   - `HEIS-1404-original.zip`: `0ac08248ef6033abb4ee9ef4846738a27fe34ad6e07a41cfad287bf1424dd86b`

   These are **HOST-ASSERTED expected hashes**, not independently verified values.

### Cross-year comparison: 1403 vs 1404

| Page-level characteristic | 1403 | 1404 | Interpretation |
|---|---:|---:|---|
| Number of tables | 42 | 42 | Same count; not proof of same schema or meaning. |
| Total displayed rows | 2,520,071 | 2,421,242 | Difference is a property of the listed files, not a population trend. |
| Rural P2 household rows | 18,158 | 17,856 | Sample table count only. |
| Urban P2 household rows | 19,347 | 18,768 | Sample table count only. |
| Combined P2 household rows | 37,505 | 36,624 | A 2.35% lower page-reported count in 1404; no causal or population inference is justified. |
| Empty `p3s10` tables | 2 | 2 | The same table identifiers are empty; meaning UNKNOWN. |
| Published CSV SHA-256 | Yes | Yes | Neither hash independently verified. |

**Critical comparability warning:** Structural similarity in table names and column names does not establish temporal comparability. Before pooling or trend analysis, compare questionnaires, reference periods, sampling frames, strata/PSUs, household rotation, nonresponse adjustments, weight construction, item classifications, price treatment and any changes in field operations.

### Quality assessment

| Dimension | Current result | Reason |
|---|---|---|
| Landing-page identity | PAGE-OBSERVED | Page identifies SCI as original source. |
| Artifact authenticity | NOT-VERIFIED | No file-level comparison or official release record. |
| Internal package integrity | PARTIAL | Page table counts reconcile; ZIP not inspected. |
| Questionnaire / definitions | NOT-VERIFIED | Supplement unavailable to this audit. |
| Sampling frame and design | NOT-VERIFIED | Edition-specific SCI documentation not inspected. |
| Weight definition and calibration | NOT-VERIFIED | Blank weight appears in one preview row; full distribution unknown. |
| Missingness / nonresponse | NOT-VERIFIED | No microdata profile or field documentation. |
| Cross-year comparability | NOT-VERIFIED | No questionnaire/design/weight crosswalk. |
| Privacy and re-identification | NOT-VERIFIED | `Address` field semantics and disclosure controls unknown. |
| Licence / redistribution | RESTRICTED / REVIEW REQUIRED | Host states non-commercial use with credit; exact permissions need review. |
| Reproducibility | NOT-VERIFIED | No downloaded vintage, code or reproduced indicator. |

## 3.3 DS-IR-LFS-1403

**Landing page:** https://irdatahub.com/en/lfs/1403/  
**Host-reported producer:** SCI  
**Reference label:** Iranian year 1403; host maps it to 2024–25  
**Host-reported package:** one CSV table; 638,590 rows; 98 columns; CSV ZIP 11 MB; supplement ZIP 26 KB; original-labelled SCI ZIP 20 MB  
**Host-reported terms:** non-commercial use with credit  
**Page status:** PAGE_INSPECTED  
**Dataset fitness disposition:** NOT_ASSESSABLE

### Findings

1. The page reports one CSV table with 638,590 rows and 98 columns.
2. The host describes the data as quarterly and says the row key is `pkey + NobatAmargiri + F2_D01`; `NobatAmargiri` represents survey rounds 1 to 4. These claims are visible on the dataset page but have not been tested against the file.
3. The variable list identifies `IW_Yearly` as an annual individual weight and `ActivityStatus` as employed, unemployed or inactive. The exact weight universe, construction, calibration, treatment of nonresponse and suitability for quarterly estimates remain UNKNOWN.
4. The page lists 100 variables in its metadata description while the data preview reports 98 columns. This discrepancy must be resolved. It may reflect a documentation/version issue, a distinction between metadata variables and released columns, or a page error; no explanation is assumed.
5. The page documents a set of labour-status, employment, working-time and job-search variables. The precise operational definitions and their alignment with the applicable ILO standards must be checked against the original questionnaire and methodological documentation.
6. The page publishes these SHA-256 strings:
   - `LFS-1403-csv.zip`: `277fd2316442fa58f4648cd329726122e6cee4e6e8f76513ea638de95e25eef4`
   - `LFS-1403-supplement.zip`: `d9224765ebe704df9ec99e04a6fcd6f39ad041d22b54fe75fd8127ef7a404b00`
   - `LFS-1403-original.zip`: `e24d79d3920beff31c81dc82d3df7374b95c899998382b2a06612e44d0c199e9`

   These are **HOST-ASSERTED expected hashes**, not independently verified values.

### Methodology cross-check (not same-vintage proof)

The SCI-branded 1404 annual LFS summary describes:
- a two-stage stratified cluster sample;
- a rotating sample design with a 2-2-2 rotation pattern;
- a first-stage frame based on the fourth master sample, with clusters constructed using the 2016 population and housing census;
- partial urban household listing updates in winter 1403, while comparable rural listing was not undertaken;
- a target population consisting of ordinary resident or group households in urban and rural areas, excluding non-resident ordinary households and institutional households.

This is meaningful evidence about the 1404 survey documentation. It must not be silently treated as conclusive evidence for every detail of the 1403 release. The 1403 technical report, questionnaire and sample design documentation must be obtained and checked separately.

### Quality assessment

| Dimension | Current result | Reason |
|---|---|---|
| Landing-page identity | PAGE-OBSERVED | Page identifies SCI as original source. |
| Artifact authenticity | NOT-VERIFIED | No file-level comparison or official release record. |
| Internal package integrity | NOT-VERIFIED | ZIP and CSV not inspected. |
| Questionnaire / definitions | PARTIAL | Public variable descriptions exist; official supplement not inspected. |
| Sample design for 1403 | NOT-VERIFIED | 1404 summary is not a substitute for the 1403 design report. |
| Rotation and panel linkage | PARTIAL | Host describes rounds/key; actual repeat linkage not tested. |
| Weight definition | PARTIAL | Annual weight field identified; construction and use not established. |
| Quarterly estimation | NOT-VERIFIED | Seasonal weights, variance and rotation treatment unknown. |
| Coverage / exclusions | PARTIAL | 1404 summary describes exclusions; 1403 vintage confirmation pending. |
| Provincial precision | NOT-VERIFIED | Effective sample sizes, design effects and confidence intervals not assessed. |
| Missingness / nonresponse | NOT-VERIFIED | No row-level profile or response-rate evidence. |
| Licence / redistribution | RESTRICTED / REVIEW REQUIRED | Host states non-commercial use with credit; exact permissions need review. |
| Reproducibility | NOT-VERIFIED | No downloaded vintage, code or reproduced indicator. |

## 4. Cross-dataset and source-chain issues

### 4.1 Source chain

Current chain asserted by the pages:

`SCI (stated original producer) → Iran Data Hub (host / distributor) → researcher`

The chain is plausible and the pages link to SCI, but the audit has not established:
- the official SCI release identifier;
- a canonical SCI download endpoint for each exact package;
- whether the original-labelled ZIP is byte-identical to an official SCI release;
- whether the CSV transformation is complete and lossless;
- whether the supplements correspond to the same release vintage as the CSV files;
- whether corrections or revised releases exist.

### 4.2 Licensing

The host states "non-commercial use with credit." This is not equivalent to an unrestricted open-data licence. Until the original producer's terms and the host's redistribution terms are reviewed, the project must not redistribute these ZIPs, mirror them in GitHub, or assume commercial reuse is permitted.

### 4.3 Privacy

The HEIS previews expose a field named `Address` with numeric values. Its semantics are UNKNOWN. It may be an internal linkage key, geographic identifier, or another code; no assumption is safe. Before any row-level storage or publication, assess:
- direct and indirect identification risk;
- whether the key is stable across tables or years;
- whether it encodes geography or household identity;
- disclosure controls and suppression;
- whether the public microdata terms authorize the intended handling.

No raw microdata should be committed to this public repository.

### 4.4 Apparent independent corroboration

HEIS and LFS are SCI products. International series that use SCI survey inputs are not automatically independent confirmations. Any later comparison with World Bank, ILO or other international estimates must identify the upstream national source, modelling, adjustments and reference period.

## 5. Provisional permitted-use matrix

| Dataset | Current status | Permitted now | Not permitted yet |
|---|---|---|---|
| HEIS 1403 | NOT_ASSESSABLE | Describe page metadata and define audit tasks. | Publish household welfare estimates, poverty rates, provincial rankings or time trends. |
| HEIS 1404 | NOT_ASSESSABLE | Describe page metadata and define audit tasks. | Same; no cross-year trend or pooling. |
| LFS 1403 | NOT_ASSESSABLE | Describe page metadata and document the 1404 methodology cross-check with vintage caveat. | Publish unemployment/employment estimates, provincial comparisons or time trends from the uninspected file. |

## 6. Required acquisition and verification sequence

The next audit pass must be performed on an isolated analysis environment, not by adding files to this public repository.

### Gate A — Acquire and authenticate
For each of the three datasets:
1. Retrieve the CSV ZIP, supplement ZIP and original-labelled ZIP.
2. Record UTC retrieval time, exact URL, response headers, filename and byte size.
3. Compute SHA-256 locally and compare with the host-published value.
4. Preserve source-native packages separately from transformed CSV packages.
5. Seek an official SCI copy or release record and compare the original-labelled package byte-for-byte where possible.
6. Record any mismatch as DISPUTED; do not silently replace files.

### Gate B — Inspect documentation
For HEIS 1403/1404:
- questionnaire and all expenditure/income reference periods;
- code lists and variable labels;
- sample frame, strata, PSU and household selection;
- sample allocation by urban/rural and province;
- nonresponse and replacement procedures;
- household and person weights, calibration totals and variance estimation;
- panel/rotation design and year-to-year overlap;
- price adjustment and treatment of durable/non-durable items;
- empty-table explanations and structural skip patterns.

For LFS 1403:
- questionnaire and labour-force definitions;
- reference week and interview timing;
- sample frame, strata, PSU and rotation pattern;
- annual and quarterly weights and their universes;
- nonresponse, replacement and attrition;
- seasonal estimation, variance estimation and confidence intervals;
- age universe, institutional/non-resident exclusions and provincial precision.

### Gate C — Profile the exact files
Run deterministic checks and preserve scripts/results:
- archive integrity and member inventory;
- row/column counts and schema;
- duplicate keys and key uniqueness;
- missingness by variable, geography, round and household/person unit;
- invalid codes, impossible ranges and skip-pattern violations;
- weight missingness, zeros, negative values and distribution;
- weighted/unweighted totals and calibration checks;
- household/person/expenditure joins and referential integrity;
- table-level reconciliation against official published totals;
- disclosure and re-identification review.

### Gate D — Comparability and fitness-for-use
Do not assign FIT_FOR_USE until a named indicator/use case has:
- exact variable and population definition;
- validated weights and variance method;
- documented coverage and exclusions;
- missingness and nonresponse assessment;
- year-specific questionnaire/code crosswalk;
- sensitivity analysis for defensible alternatives;
- reproducible code and independent review proportionate to impact.

## 7. Open findings and blockers

| Finding ID | Severity | Finding | Closure evidence |
|---|---|---|---|
| DPQ-001 | Critical | Exact artifacts not acquired or independently hashed. | Download logs, actual SHA-256, file sizes and archive inspection. |
| DPQ-002 | Critical | Official SCI source-chain equivalence not established. | Official release URL/record and byte-level or documented comparison. |
| DPQ-003 | Major | HEIS 1403/1404 sampling and weight documentation not inspected. | Edition-specific SCI methodology, weight definitions and variance method. |
| DPQ-004 | Major | HEIS year-to-year comparability not established. | Questionnaire, code, sample-frame, rotation and weight crosswalk. |
| DPQ-005 | Major | LFS 1403 sample design and weight methodology not independently verified. | 1403 technical report and official supplement. |
| DPQ-006 | Major | LFS page discrepancy: 100 variables in metadata vs 98 preview columns. | Reconcile against actual CSV header and official metadata. |
| DPQ-007 | Major | Empty HEIS expenditure tables not explained. | Official guide, questionnaire skip logic and source-native files. |
| DPQ-008 | Major | HEIS `Address` key privacy semantics unknown. | Data dictionary, disclosure-control statement and risk assessment. |
| DPQ-009 | Major | Redistribution rights are not established for project use. | Applicable producer/host licence and documented legal review. |
| DPQ-010 | Major | No indicator has been reproduced from source to output. | Versioned script, input hash, output hash and independent reproduction. |

## 8. Audit conclusion

The public pages provide enough information to establish that these are serious candidate datasets worth investigating. They do **not** provide enough evidence to endorse their analytical quality.

The most important result of this pilot is a boundary: **page inspection and host-published checksums must not be confused with artifact authentication or methodological validation.**

No National Baseline indicator should be calculated from these datasets until Gates A–D are completed for the exact intended use. The project remains in evidence-acquisition and validation, not baseline-production.

## 9. Sources inspected

1. Iran Data Hub, HEIS 1403 page: https://irdatahub.com/en/heis/1403/
2. Iran Data Hub, HEIS 1404 page: https://irdatahub.com/en/heis/1404/
3. Iran Data Hub, LFS 1403 page: https://irdatahub.com/en/lfs/1403/
4. Iran Data Hub, About: https://irdatahub.com/en/about/
5. SCI-branded LFS 1404 annual summary PDF, distributed from Iran Data Hub: https://files.irdatahub.com/LFS/1404/reports/LFS-1404-annual-report.pdf
6. Secondary HEIS documentation project, Introduction and sample design: https://m-hoseini.github.io/HEIS/introduction.html
7. Iran Data Hub, HEIS collection methodological notes: https://irdatahub.com/en/heis/

**Access date for all sources:** 2026-12-20  
**Review type:** Internal desk review. Not an independent third-party audit.  
**Reviewer independence:** The same assistant workflow that supported prior registry drafting performed this review; independent statistical and legal review remains outstanding.
