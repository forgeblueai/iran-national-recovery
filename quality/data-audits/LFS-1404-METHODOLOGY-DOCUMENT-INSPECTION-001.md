# LFS 1404 Methodology Document Inspection 001

**Status:** DRAFT — DOCUMENT INSPECTED; SOURCE AUTHENTICITY PARTIALLY VERIFIED  
**Review date:** 2026-12-20  
**Dataset context:** DS-IR-LFS-1404-REPORT  
**Related pilot:** [Pilot Data Provenance & Quality Audit 001](../PILOT-DATA-PROVENANCE-AND-QUALITY-AUDIT-001.md)

## 1. Purpose and scope

This addendum records a deeper inspection of the SCI-branded 16-page annual summary titled **«چکیده نتایج طرح آمارگیری نیروی کار سال 1404»** (Summary of Results of the 1404 Labour Force Survey).

The PDF was retrieved from the host-distributed URL:

https://files.irdatahub.com/LFS/1404/reports/LFS-1404-annual-report.pdf

The document was inspected as a local PDF, including its cover, methodology text, definitions and indicator pages. This is a report/document inspection, not an audit of the 1403 microdata or the underlying 1404 microdata.

## 2. Retrieved artifact record

| Field | Observed value |
|---|---|
| Filename | LFS-1404-annual-report.pdf |
| Retrieved URL | https://files.irdatahub.com/LFS/1404/reports/LFS-1404-annual-report.pdf |
| File size | 1,023,044 bytes |
| PDF pages | 16 |
| PDF version | 1.7 |
| Author metadata | b_khondabi |
| Creator metadata | Microsoft Word LTSC |
| Creation timestamp in PDF metadata | 2026-06-13 04:36:11 UTC |
| Modification timestamp in PDF metadata | 2026-06-13 04:36:11 UTC |
| Locally computed SHA-256 | `02a4fae909e1b55ab1514405ef3de73d70be5d3a4dca6318b01eab4c4af92fac` |

The SHA-256 above was computed from the exact PDF bytes retrieved for this inspection. It is an independently computed hash of this retrieved copy. It does **not** prove that the file is byte-identical to a copy hosted on the official SCI domain, nor that the document has not been revised before it was mirrored.

The cover visibly carries the Statistical Center of Iran name/logo and the report title. This is evidence of document branding, not a cryptographic signature or independent publisher authentication.

## 3. Methodological information extracted

### 3.1 Survey design

The report describes the survey as:
- a two-stage, stratified cluster sample;
- a rotating sample design;
- a 2-2-2 rotation pattern;
- a master-sample approach, with a maximum of four consecutive survey rounds for a household in the described rotation sequence;
- a design intended to support quarterly and annual estimates and to observe changes over time.

The report states that the 2-2-2 rotation pattern has been used since 1397. The detailed implementation, sample identifiers and transition rules still need to be checked against the exact 1403 technical documentation and microdata.

### 3.2 Population and coverage

The report says the survey population covers ordinary households in urban and rural areas, including resident ordinary households and group households, while excluding:
- ordinary households that are non-resident;
- institutional households.

The report notes that the survey does not cover these excluded populations. National estimates must therefore be described with the actual survey target population, not casually generalized to every person or household present in Iran.

### 3.3 Sample size

The report states that 60,648 households were selected for the 1404 survey across urban and rural areas.

This is the report's stated sample size. It must not be interpreted as the number of completed interviews, effective sample size, or number of observations in the released person-level file without further response and fieldwork records.

### 3.4 Reference period and definitions

The report defines the labour-force reference period around the week preceding the interview (a seven-day reference period). It defines employment and unemployment using the stated survey definitions and references the ILO's 13th International Conference of Labour Statisticians (1982).

The report's unemployment definition includes the standard search/availability criteria described in the document. The exact variable-level operationalization in the microdata still needs to be mapped to the questionnaire and codebook.

### 3.5 Uncertainty

The report explicitly describes 95% confidence intervals for key labour-market estimates and includes a confidence-interval presentation for the national unemployment rate.

This is useful evidence that sampling uncertainty is acknowledged in the publication. It does not provide, in the inspected summary alone, a complete variance-estimation manual, replicate weights, design effects, or confidence intervals for every province-by-quarter subgroup.

### 3.6 Publication route

The report says detailed results are published in two forms:
- quarterly and annual summary tables;
- annual detailed results in Excel through the national statistics data portal.

The exact portal dataset identifier, release version, Excel file hash and update history were not captured in this inspection.

## 4. Implications for the 1403 LFS microdata audit

This report improves the evidence base for understanding SCI's LFS framework, but it is a 1404 report. It cannot be used as a substitute for the 1403 edition's technical documentation.

The following questions remain open for LFS 1403:

1. Did the 1403 edition use exactly the same sampling frame and two-stage stratified cluster design?
2. Were the same strata, primary sampling units and household selection procedures used?
3. Was the 2-2-2 rotation implemented without change in all four 1403 rounds?
4. What was the actual achieved sample and response rate by quarter, province and urban/rural stratum?
5. How were annual and quarterly weights constructed, adjusted and calibrated?
6. How were nonresponse, replacement households and panel attrition handled?
7. What variance-estimation method should be used for national and provincial estimates?
8. Did the reference-week rules, labour-force definitions, questionnaire or coding change between 1403 and 1404?
9. Can the host's `pkey + NobatAmargiri + F2_D01` row key be reconciled with official household/person identifiers and the rotation design?

Until these questions are answered with 1403-specific documentation and artifact inspection, LFS 1403 remains **NOT_ASSESSABLE for decision-grade use**.

## 5. Updated evidence status

| Item | Status | What is established |
|---|---|---|
| LFS 1404 annual summary PDF | ARTIFACT_RETRIEVED_AND_HASHED | Exact retrieved copy, byte size, PDF metadata, page count and local SHA-256 recorded. |
| PDF branding | PAGE/DOCUMENT OBSERVED | Cover carries SCI branding and report title. |
| Official SCI-origin authenticity | NOT_VERIFIED | No official SCI-hosted copy or signed release record compared. |
| 1404 sampling design description | DOCUMENTED IN SUMMARY | Two-stage stratified cluster design and 2-2-2 rotation described. |
| 1404 sample size | DOCUMENTED IN SUMMARY | 60,648 selected households stated. Achieved interviews and response rate unknown. |
| 1404 target population exclusions | DOCUMENTED IN SUMMARY | Non-resident ordinary and institutional households excluded. |
| 1404 uncertainty reporting | DOCUMENTED IN SUMMARY | 95% confidence intervals described for key estimates. |
| LFS 1403 methodology equivalence | NOT_VERIFIED | Requires 1403 technical report and questionnaire. |
| LFS 1403 microdata authenticity | NOT_VERIFIED | Original ZIP and CSV ZIP not retrieved and hashed. |

## 6. Acquisition-path findings

The public LFS 1403 landing page identifies three separate downloadable packages:
- CSV distribution: https://files.irdatahub.com/LFS/1403/LFS-1403-csv.zip
- supplement: https://files.irdatahub.com/LFS/1403/LFS-1403-supplement.zip
- original-labelled SCI package: https://files.irdatahub.com/LFS/1403/LFS-1403-original.zip

The page states that the supplement includes guides, questionnaires and code lists. It also identifies a file named `lfs-1403-metadata-original.xls` as the source for its 100-variable metadata list. The public CSV preview reports 98 columns. The apparent 100-versus-98 difference remains unresolved: the metadata list contains case-variant and normalized variable spellings, but this observation alone does not establish whether the two extra names are aliases, omitted columns or documentation inconsistencies. The XLS and CSV headers must be inspected directly.

The page identifies `IW_Yearly` as the annual individual weight and `NobatAmargiri` as the survey round/season. These labels are not enough to validate weight construction or estimation use.

### Download limitation during this pass

The analysis runtime could not directly retrieve ZIP files from the host due to a network/DNS failure. The web retrieval service can inspect the HTML landing pages, but its document-file mode does not accept ZIP archives as supported document files. Therefore the ZIP contents were not extracted in this pass.

No raw data was uploaded to GitHub or stored in the public repository.

## 7. Next verification actions

1. Obtain the LFS 1403 supplement ZIP through a supported browser download or another controlled retrieval route.
2. Extract and inspect `lfs-1403-metadata-original.xls`, questionnaire, guide and code lists.
3. Compute local SHA-256 for the CSV, supplement and original-labelled ZIPs; compare with host-published values.
4. Obtain an official SCI-hosted 1403 report/technical document and compare the design, weights and questionnaire.
5. Obtain LFS 1403 technical documentation before treating the 1404 design as applicable.
6. Reconcile the 100 metadata entries against the 98-column CSV header and determine whether any field is absent, renamed or duplicated.
7. Only then proceed to deterministic file profiling and indicator reproduction.

## 8. Audit conclusion

A real document-level advance has been made: one SCI-branded LFS 1404 report has been retrieved, inspected and hashed. It provides explicit information on the survey design, rotation pattern, target population, sample size, reference period and confidence-interval reporting.

The central gap remains unchanged: **the 1403 microdata and its edition-specific supporting files have not yet been acquired and authenticated.** This addendum does not upgrade LFS 1403 to FIT_FOR_USE and does not authorize National Baseline calculations.

**Review type:** Internal document inspection.  
**Independence:** Not an independent third-party statistical audit.  
**Access date:** 2026-12-20.
