# LFS 1403 Yearbook Chapter 4 Excel Artifact Inspection 001

- Audit date: 2026-12-20
- Status: **RETRIEVED / STRUCTURAL INSPECTION COMPLETE / CONTENT RECONCILIATION PARTIAL**
- Review type: internal artifact-level inspection; not an independent audit.
- Source page: https://irdatahub.com/en/yearbook/1403/
- Retrieved artifact: https://files.irdatahub.com/YEARBOOK/1403/YEARBOOK-1403-04-labour.xlsx
- Host: `files.irdatahub.com` (Iran Data Hub distribution host; not the issuer's domain)
- HTTP status: 200
- Content type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
- ETag: `"03b1b02641da714c375a5622c2ddaad6"`
- File size: 59,336 bytes
- Independently computed SHA-256: `cd2e6a9a02712bc9080c972b7c39ec0c31dc0440b160a89d678d9d0286b175f9`
- Workbook format: XLSX / OOXML
- ZIP package members: 28
- Worksheets: 14 (one index sheet and 13 tables)

## 1. Retrieval and integrity record

The public chapter-specific XLSX URL was discovered from the yearbook landing page and retrieved successfully as a binary artifact. The file was stored temporarily for inspection; it has **not** been committed to this public repository. SHA-256 above identifies the exact retrieved bytes and enables later byte-for-byte comparison.

The successful HTTP response, file signature, readable OOXML package, and workbook parse establish that a usable XLSX artifact was retrieved. They do **not** establish that the workbook is an authentic, unmodified issuer-original file. The distributor's page attributes the yearbook to the Statistical Centre of Iran (SCI), but an issuer-hosted copy, official publication checksum, digital signature, or other independent chain-of-custody evidence has not yet been obtained.

## 2. Workbook structure

The workbook contains these sheets:

- `فهرست` (index)
- `4-1` through `4-13` (13 table sheets)

The index sheet reports table titles, yearbook page numbers, row/column counts, and a Persian control note asserting that all numbers match a separate reading of the PDF. This note is a statement embedded in the distributed workbook, **not an independent validation result**.

Observed worksheet dimensions (including title, source, notes and blank rows; these are spreadsheet dimensions, not necessarily data-record counts):

| Sheet | Rows | Columns | Subject (short) |
|---|---:|---:|---|
| 4-1 | 95 | 11 | Activity status by sex and urban/rural |
| 4-2 | 97 | 9 | Main labour-force indicators |
| 4-3 | 45 | 33 | Participation/unemployment by province and year |
| 4-4 | 41 | 19 | 1403 participation/unemployment by sex and province |
| 4-5 | 29 | 2 | Employment by broad economic activity |
| 4-6 | 21 | 9 | Employment by occupation |
| 4-7 | 17 | 9 | Employment by employment status |
| 4-8 | 19 | 17 | Employment/unemployment by literacy/education |
| 4-9 | 53 | 8 | Government employees by employment-law regime and sex |
| 4-10 | 50 | 4 | Employees under civil-service and related regulations |
| 4-11 | 51 | 8 | Employees under civil-service and related regulations by education |
| 4-12 | 50 | 8 | Labour-law employees by education |
| 4-13 | 40 | 6 | Government employees by employment regime/status and province |

The workbook's table titles and sheet names align with the 13 chapter tables listed on the public landing page.

## 3. Material methodological notes observed

The workbook contains table-level notes that affect comparability and interpretation:

- Tables 4-1, 4-6, 4-7 and 4-8 state that figures for 1385, 1390 and 1395 use the population aged 10 and over, while the later labour-force series use the 15+ population. Those early observations must not be joined into a single uninterrupted 15+ time series without explicit adjustment or separate presentation.
- Table 4-2 states that the youth age definition changed from 15–29 to 18–35 starting in 1398. Youth unemployment series across that break are not directly comparable.
- Table 4-3 notes that Alborz province statistics are included with Tehran in the relevant historical data. Provincial comparisons need to preserve that caveat.
- Tables 4-9 through 4-13 cite administrative/public-employment sources including the former planning/management bodies and the Administrative and Recruitment Organization. These are not automatically the same statistical production process as the SCI labour-force survey tables.
- The workbook includes source lines such as SCI departments and other government agencies, but source naming alone does not establish table-level definitions, revision history, coverage, or independent verification.

## 4. Structural and content-quality observations

1. **Workbook is parseable:** all 14 worksheets opened successfully using an XLSX reader; no password prompt or package corruption was encountered.
2. **No blank-only table sheet was identified:** all 13 table sheets contain non-empty content. Some sheets contain blank spacer rows, which should not be mistaken for missing observations.
3. **Mixed data types require care:** at least one table (4-12) contains string values such as `000` alongside numeric cells. These must not be silently coerced to numeric zero without confirming the publisher's notation and footnotes.
4. **Merged/header layout is multi-row:** table headers span several rows and require explicit table-specific parsing. A naive rectangular import would mislabel columns.
5. **No full PDF-to-XLSX reconciliation has yet been performed:** the index's embedded claim that all numbers were separately checked against the PDF is not accepted as evidence. A reproducible cell-by-cell or table-by-table comparison remains outstanding.
6. **No statistical validation has been completed:** totals, percentage sums, internal identities, sampling errors, weights, confidence intervals, suppression, and revisions have not been comprehensively tested.
7. **No comparison with the LFS 1403 microdata has been completed:** this yearbook workbook is an aggregate publication artifact and does not resolve the outstanding microdata provenance and methodology findings.

## 5. Immediate implications for the Aggregate Baseline

This workbook materially improves access to structured aggregate tables and provides a better extraction path than PDF text alone. It does **not** justify upgrading the chapter's figures to fully verified National Baseline indicators.

Permitted current use:
- record the existence and structure of the retrieved workbook;
- build a table inventory and extraction plan;
- preserve table-specific notes and source attribution;
- perform provisional descriptive extraction with explicit mirror/provenance caveats.

Not yet permitted as decision-grade evidence:
- treat the workbook as issuer-authenticated original;
- claim independent PDF/XLSX agreement;
- infer trends across age-definition or population-universe breaks;
- treat administrative employment tables as directly interchangeable with LFS survey estimates;
- infer microdata quality, representativeness, weighting validity, or household/person-level distributions from these aggregates.

## 6. Open issues and next tests

- Obtain the corresponding workbook or checksum from an SCI-controlled publication endpoint, if publicly available.
- Retrieve and inspect the complete yearbook PDF and the chapter PDF from the same distribution, then perform reproducible table-by-table reconciliation.
- Extract all 13 sheets using table-specific header maps; retain original Persian labels, units, footnotes, and missing/suppression tokens.
- Test arithmetic identities and percentage totals only where definitions and denominators make the test valid; report rounding tolerance rather than silently forcing totals to 100.
- Build a source-dependency map for each table, distinguishing SCI survey outputs from administrative records.
- Compare relevant published aggregates with LFS microdata only after the latter's source authenticity, codebook, questionnaire, weights, and methodology are assessed.
- Do not publish the workbook itself or any potentially identifying data in the public repository without a rights and privacy review. This workbook appears to contain aggregate tables, but the license and redistribution terms still require review.

## 7. Conclusion

**Artifact retrieval succeeded.** A 59,336-byte XLSX workbook containing an index and all 13 chapter 4 table sheets was obtained and structurally inspected. Its exact bytes are identified by SHA-256 `cd2e6a9a02712bc9080c972b7c39ec0c31dc0440b160a89d678d9d0286b175f9`.

**Issuer authenticity remains pending; table-level reconciliation and statistical validation remain incomplete.** The artifact is useful for the next aggregate extraction stage, but it does not close the prior LFS microdata audit findings and does not yet support decision-grade baseline claims.
