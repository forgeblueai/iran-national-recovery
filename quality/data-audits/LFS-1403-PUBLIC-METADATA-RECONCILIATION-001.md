# LFS 1403 Public Metadata Reconciliation 001

**Status:** DRAFT — PAGE METADATA INSPECTED; ARCHIVE CONTENT NOT VERIFIED  
**Review date:** 2026-12-20  
**Dataset ID:** DS-IR-LFS-1403  
**Related audit:** [Pilot Data Provenance & Quality Audit 001](PILOT-DATA-PROVENANCE-AND-QUALITY-AUDIT-001.md)

## 1. Purpose

This note records a targeted reconciliation of the public LFS 1403 landing page, its published package inventory, row-key description, variable metadata and checksum declarations. It does not claim that any ZIP archive has been downloaded or authenticated.

## 2. Public package inventory

Landing page: https://irdatahub.com/en/lfs/1403/

| Package | Published size | Direct URL | Host-published SHA-256 |
|---|---:|---|---|
| CSV distribution | 11 MB | https://files.irdatahub.com/LFS/1403/LFS-1403-csv.zip | `277fd2316442fa58f4648cd329726122e6cee4e6e8f76513ea638de95e25eef4` |
| Supplement | 26 KB | https://files.irdatahub.com/LFS/1403/LFS-1403-supplement.zip | `d9224765ebe704df9ec99e04a6fcd6f39ad041d22b54fe75fd8127ef7a404b00` |
| Original-labelled SCI package | 20 MB | https://files.irdatahub.com/LFS/1403/LFS-1403-original.zip | `e24d79d3920beff31c81dc82d3df7374b95c899998382b2a06612e44d0c199e9` |

The page describes the supplement as containing guides, questionnaires and code lists, and labels the third package as original SCI files, unchanged. These are host descriptions and have not been independently verified by inspecting the archives.

The page states **non-commercial use with credit**. This must not be interpreted as unrestricted redistribution or commercial-use permission.

## 3. Dataset metadata observed

The page reports:
- one CSV table;
- 638,590 rows;
- 98 columns;
- a quarterly survey for people aged 15 and over;
- survey rounds/seasons 1 to 4;
- a row key described as `pkey + NobatAmargiri + F2_D01`;
- `IW_Yearly` described as the annual individual weight;
- `ActivityStatus` described as employed, unemployed or inactive.

These are public-page statements and previews. The actual archive has not been inspected, so none of these claims has been independently re-computed from the released file.

## 4. Metadata workbook and 100-versus-98 discrepancy

The page explicitly says its variable list comes from an SCI file named:

`lfs-1403-metadata-original.xls`

It reports 100 metadata variables, while the data preview reports 98 columns.

The public metadata and preview show case/name variants, including:
- `Pkey` versus `pkey`;
- `F2kol_DJAYGOZIN` versus `F2Kol_DJAYGOZIN`;
- several upper/lower-case variants in the `F3_D14`, `F3_D15` and `F3_D18` families.

These variants could account for some or all of the numerical difference, but this is **not established**. The XLS must be opened and compared with the exact CSV header using a documented normalization rule. Case-folding must not silently collapse distinct fields unless the producer's semantics establish that they are aliases.

Required reconciliation output:
1. exact ordered 100-name metadata list;
2. exact ordered 98-name CSV header;
3. case-sensitive exact match;
4. normalized match under explicitly stated rules;
5. metadata-only names and CSV-only names;
6. duplicate-name and alias analysis;
7. a signed-off crosswalk only after evidence supports each mapping.

## 5. Checksum status

The three SHA-256 values above are published by the host. They remain **HOST_ASSERTED**, not VERIFIED.

No checksum comparison was possible in this pass because the analysis runtime could not retrieve ZIP files from the host. The values must not be promoted to verified checksums until each exact archive is downloaded and hashed locally.

## 6. Cross-reference to LFS 1404 methodology

The SCI-branded LFS 1404 annual summary describes a two-stage stratified cluster design, rotating sample design and 2-2-2 rotation pattern. It also describes the target population and exclusions, and reports a 1404 sample of 60,648 households.

This is useful contextual evidence about the survey programme, but it does not prove that the 1403 microdata used identical frames, strata, rotation execution, weights or questionnaire. The 1403 technical report and edition-specific materials remain required.

The 1404 summary also states that part of the urban household listing within master-sample clusters was updated in winter 1403, while rural listing was not similarly updated. This creates a specific comparability question for the 1403-to-1404 transition; it must be examined rather than assumed harmless.

## 7. Retrieval attempt outcome

- Public landing page and direct package URLs: inspected.
- Host-published checksums: captured.
- LFS 1404 annual summary PDF: retrieved separately, inspected and locally hashed in [LFS 1404 Methodology Document Inspection 001](LFS-1404-METHODOLOGY-DOCUMENT-INSPECTION-001.md).
- LFS 1403 CSV ZIP: NOT_RETRIEVED.
- LFS 1403 supplement ZIP: NOT_RETRIEVED.
- LFS 1403 original-labelled ZIP: NOT_RETRIEVED.
- `lfs-1403-metadata-original.xls`: NOT_RETRIEVED / NOT_INSPECTED.
- 1403 questionnaire and code lists: NOT_RETRIEVED / NOT_INSPECTED.

The browser-based document retrieval route used in this pass does not support ZIP archives as document files. The direct analysis-runtime network request also failed due to DNS resolution failure. No raw files were added to GitHub.

## 8. Required next actions

1. Obtain the 26 KB supplement ZIP through a supported browser download route.
2. Extract `lfs-1403-metadata-original.xls` and inspect its workbook sheets, dimensions, formulas and hidden rows/columns.
3. Reconcile 100 metadata entries against the exact 98-column CSV header.
4. Obtain and inspect the questionnaire, guide and code lists.
5. Retrieve the CSV and original-labelled ZIPs; compute and compare SHA-256 against the host values.
6. Seek an official SCI 1403 report or technical documentation and compare it to the 1404 methodology summary.
7. Only after these steps, run row-key uniqueness, round distribution, weight diagnostics, missingness and questionnaire-skip consistency tests.

## 9. Disposition

LFS 1403 is a well-described candidate with a discoverable supplement and host-published checksums, but the key artifacts remain unauthenticated. The dataset remains **NOT_ASSESSABLE for decision-grade use**. No National Baseline calculation is authorized by this note.

**Review type:** Internal desk review.  
**Independence:** Not an independent third-party statistical audit.  
**Access date:** 2026-12-20.
