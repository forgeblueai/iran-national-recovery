# LFS 1403 Yearbook Chapter 4 — Excel/PDF Reconciliation and Arithmetic Checks 001

- Audit date: 2026-12-20
- Status: **PARTIAL PASS — SELECTED RECONCILIATION AND INTERNAL IDENTITIES ONLY**
- Review type: internal desk review; not an independent audit.
- Workbook: https://files.irdatahub.com/YEARBOOK/1403/YEARBOOK-1403-04-labour.xlsx
- PDF: https://files.irdatahub.com/YEARBOOK/1403/YEARBOOK-1403-04-labour.pdf
- Landing page: https://irdatahub.com/en/yearbook/1403/
- Workbook SHA-256: `cd2e6a9a02712bc9080c972b7c39ec0c31dc0440b160a89d678d9d0286b175f9`
- PDF access: public PDF text extraction succeeded in the web research environment; direct runtime download was unavailable because DNS resolution failed. Therefore no local PDF byte hash is claimed.
- Workbook source: retrieved binary XLSX; 14 sheets (index + 13 tables).

## 1. Scope and reproducibility

This pass:
1. Re-opened the retrieved workbook and inspected all 13 table sheets.
2. Opened the matching 28-page chapter PDF through its public URL and inspected extracted text.
3. Compared selected national 1403 headline values and selected table content.
4. Recomputed arithmetic identities in tables 4-5, 4-9, 4-10, 4-11, 4-12 and 4-13.
5. Preserved Persian labels, source caveats, age-definition breaks and missing/suppression tokens.

This was not a complete cell-by-cell comparison of all 13 tables. PDF extraction may normalize Persian/Arabic glyphs, decimal separators, and reading order; visual page inspection and original issuer files are still needed for a fully reproducible publication-grade reconciliation.

## 2. Selected Excel/PDF reconciliations

The following workbook values agree with the corresponding figures in the PDF's introductory summary (PDF page 2 / printed page 182):

| Indicator | Workbook table | XLSX value | PDF summary | Result |
|---|---|---:|---:|---|
| Labour-force participation, age 15+ | 4-2 | 41.0% | 41.0% | Match |
| Unemployment rate, age 15+ | 4-2 | 7.6% | 7.6% | Match |
| Unemployment rate, age 15–24 | 4-2 | 20.1% | 20.1% | Match |
| Unemployment rate, age 18–35 | 4-2 | 14.7% | 14.7% | Match |
| Male unemployment rate | 4-2 | 6.2% | 6.2% | Match |
| Female unemployment rate | 4-2 | 14.3% | 14.3% | Match |
| Urban unemployment rate | 4-2 | 8.1% | 8.1% | Match |
| Rural unemployment rate | 4-2 | 5.7% | 5.7% | Match |
| Employment share: agriculture | 4-2 / 4-5 | 13.9% | 13.9% | Match |
| Employment share: industry | 4-2 | 33.3% | 33.3% | Match |
| Employment share: services | 4-2 | 52.7% | 52.7% | Match |
| Private-sector employment share | 4-7 | 85.6% (table series) | 85.9% (summary) | **Not same table/year/value; investigate definition/table scope** |
| Public-sector employment share | 4-7 | 14.4% (table series) | 14.1% (summary) | **Not same table/year/value; investigate definition/table scope** |

Important qualification: the summary reports private/public employment shares of 85.9% / 14.1%, while table 4-7's 1403 row reports 85.6% / 14.4%. This is a material internal publication discrepancy requiring resolution against the page image, source table, and underlying production file. The two values must not be silently harmonized. The summary may refer to a different classification or table scope, but that explanation is not established by the current evidence.

The PDF summary and table 4-2 values listed above were extracted from the same distributed PDF that is paired with the workbook. Agreement between two artifacts from one distributor is a consistency check, **not independent corroboration of issuer authenticity**.

## 3. Arithmetic identity checks

### 3.1 Employment by economic activity — table 4-5

The 22 published activity categories were summed from the numeric cells. Their total is **100.0%**. The aggregate broad-sector shares in table 4-2 are 13.9% agriculture, 33.3% industry and 52.7% services; these sum to 99.9%, consistent with rounding to one decimal place.

This arithmetic pass does not validate the classification mapping from detailed ISIC activities to the three broad sectors. That mapping still needs a documented crosswalk.

### 3.2 Government employment totals — tables 4-9 to 4-13

The 1403 figures support the following internal identities:

- Table 4-13: 2,330,479 employees under the civil-service/other employment-regulation group + 102,673 labour-law employees = **2,433,152 total**.
- Table 4-10: 1,579,490 formal + 750,989 non-formal = **2,330,479**.
- Table 4-11: education-category counts sum to **2,330,479**.
- Table 4-12: education-category counts sum to **102,673**.
- Table 4-9: sex subtotals shown for the two legal/employment-regime groups reconcile to the corresponding group totals in its 1403 row.

These are internal arithmetic identities among tables in the same workbook. They do not prove completeness of government employment coverage, accuracy of administrative source records, or comparability over time.

### 3.3 Distribution tables

- Table 4-5's detailed activity distribution sums to 100.0%.
- Tables 4-6 and 4-7 contain total rows of 100 for their displayed years.
- Table 4-8 has paired employed/unemployed education distributions; columns must be checked separately. Summing across years or across employed/unemployed columns would be an invalid test.

## 4. Material discrepancy and interpretation risks

### R-01 — Private/public employment share discrepancy

The PDF introductory summary reports 85.9% private and 14.1% public. Table 4-7 reports 85.6% private and 14.4% public for 1403. The chapter's summary and table therefore do not reconcile as printed. The project must retain both reported values with separate source locations and mark the indicator as disputed pending clarification.

### R-02 — Age-definition breaks

The chapter notes that some historical labour-force observations use age 10+, while the post-1398 labour-force series use age 15+. It also notes the youth unemployment age band changes from 15–29 to 18–35 from 1398. A single uninterrupted trend line would be misleading unless the break is explicitly handled.

### R-03 — Provincial historical coverage

Table 4-3 notes that Alborz was included with Tehran in historical years before its separate provincial reporting. The historical provincial series must preserve this limitation and must not be presented as a like-for-like province panel.

### R-04 — Mixed statistical production systems

The PDF introduction says the chapter combines labour-force survey results with administrative statistics from government employment systems. Tables 4-9 to 4-13 therefore require their own source, coverage, definitions, and revision records; they must not be assumed to share the LFS sampling design.

### R-05 — Non-numeric tokens

The workbook contains values such as `000` and `//`. They must be preserved as distinct tokens until the table-specific legend establishes whether they mean unavailable, not applicable, withheld, zero, or another status. They must not be globally coerced to numeric zero or null.

## 5. Findings and disposition

| Finding | Severity | Disposition |
|---|---|---|
| R-01: summary/table private-public share discrepancy | Major | OPEN — investigate before using either value as a canonical indicator |
| R-02: age-universe and youth-band breaks | Major | OPEN — encode structural breaks in indicator metadata |
| R-03: historical Tehran/Alborz coverage | Major | OPEN — retain province comparability caveat |
| R-04: survey and administrative data mixed in chapter | Major | OPEN — separate source lineage by table |
| R-05: `000` and `//` semantics | Major | OPEN — require code/legend interpretation |
| Selected headline values agree between paired artifacts | Positive check | PARTIAL PASS only |
| Selected administrative employment arithmetic identities | Positive check | PARTIAL PASS only |
| Complete 13-table PDF/XLSX cell-level reconciliation | Not completed | NOT ASSESSED |
| Issuer authenticity and official-source chain of custody | Not completed | NOT ASSESSED |
| Microdata comparability, weights, sampling and representativeness | Not assessed here | NOT ASSESSED |

## 6. Baseline-use decision

**Decision: limited provisional use only; not decision-grade baseline evidence.**

Permitted:
- cite selected figures as values reported in the distributed 1403 yearbook chapter, with explicit mirror/provenance caveat;
- retain both conflicting private/public employment shares as disputed;
- use the workbook for further table-level extraction and validation planning;
- use the internally reconciled government-employment totals as arithmetic checks, not as independently verified coverage estimates.

Not permitted:
- label the yearbook artifacts issuer-authenticated;
- claim all 13 tables have been reconciled;
- publish a single canonical private/public employment share before R-01 is resolved;
- infer microdata representativeness, weighting validity, or household/person-level distribution from these aggregate tables;
- infer causal relationships or policy effects from these descriptive aggregates.

## 7. Next actions

1. Inspect rendered PDF page images for the summary and table 4-7 to rule out text-extraction or workbook transcription errors.
2. Seek the same chapter on an SCI-controlled domain or obtain an issuer-published checksum / official archive record.
3. Resolve the 85.9/14.1 versus 85.6/14.4 discrepancy by tracing definitions, denominator, table notes and source files.
4. Complete all-13-table reconciliation with a machine-readable comparison log and page/sheet/cell coordinates.
5. Build indicator-level provenance records separating LFS survey estimates from administrative employment counts.
6. Continue microdata recovery as a separate workstream; this aggregate publication audit does not close the prior LFS 1403 microdata findings.

## 8. Conclusion

The selected headline indicators in table 4-2 match the PDF summary, and several administrative employment totals reconcile arithmetically across tables 4-9 to 4-13. However, the PDF summary's private/public employment split conflicts with table 4-7, and important age, geography, source-lineage and missing-token caveats remain. The result is a **partial consistency pass**, not full publication validation, issuer authentication, or a decision-grade National Baseline.
