# LFS 1403 Official Publication Route and Aggregate Fallback Review 001

**Status:** DRAFT — AGGREGATE PUBLICATION FOUND; ISSUER AUTHENTICITY NOT INDEPENDENTLY VERIFIED  
**Review date:** 2026-12-20  
**Dataset ID:** DS-IR-LFS-1403  
**Related records:**
- [Pilot Data Provenance & Quality Audit 001](PILOT-DATA-PROVENANCE-AND-QUALITY-AUDIT-001.md)
- [LFS 1403 Public Metadata Reconciliation 001](LFS-1403-PUBLIC-METADATA-RECONCILIATION-001.md)
- [LFS 1403 Retrieval Route Investigation 002](LFS-1403-RETRIEVAL-ROUTE-INVESTIGATION-002.md)
- [LFS 1404 Methodology Document Inspection 001](LFS-1404-METHODOLOGY-DOCUMENT-INSPECTION-001.md)

## 1. Purpose

This review searches for an alternative to the inaccessible LFS 1403 microdata ZIPs and identifies aggregate publications that may support a limited labour-market baseline.

It distinguishes:
- microdata access and validation;
- official statistical publication content;
- a mirrored publication whose issuer authenticity has not been independently established;
- aggregate indicators that can be cited descriptively but cannot replace microdata.

No microdata ZIP was retrieved in this review.

## 2. Search outcome: official portal route

Searches targeting the Statistical Centre of Iran domain for the 1403 annual LFS summary, quarterly reports, questionnaires and technical documentation did not return a directly verifiable 1403 artifact on an official SCI URL in the available search results.

The SCI website is identified as the original source by the dataset landing page, but a working official direct-download URL for the 1403 questionnaire, metadata workbook, microdata or annual report was not established.

This is a bounded search outcome, not proof that the SCI portal contains no such publication. Search-engine coverage, site indexing, regional access controls and portal navigation may be incomplete.

## 3. Aggregate fallback located: 1403 Statistical Yearbook, Chapter 4

A PDF titled **Statistical Yearbook of Iran — 1403, Chapter 4: Human Resources** was located at:

https://files.irdatahub.com/YEARBOOK/1403/YEARBOOK-1403-04-labour.pdf

The document's opening pages identify it as the 1403 national statistical yearbook and describe labour-force concepts and coverage. The PDF is hosted on the Iran Data Hub file domain, not on an SCI-controlled domain. Its content appears to reproduce a statistical yearbook chapter, but the file's issuer authenticity, exact edition provenance and checksum against an SCI-hosted copy have not been independently verified.

Accordingly, treat this as **MIRRORED_PUBLICATION — issuer authenticity pending**, not as a fully authenticated official source artifact.

The PDF states that the LFS covers usual resident households and excludes collective households and ordinary non-resident households. It defines employment, unemployment, labour-force participation and related concepts. It also notes that published LFS indicators have been based on population aged 15 and over since 1398.

## 4. Aggregate values transcribed from the mirrored yearbook

The yearbook's introductory summary reports the following 1403 values:

| Indicator | Reported value | Population / scope |
|---|---:|---|
| Economic activity rate | 41.0% | Population aged 15+ |
| Unemployment rate | 7.6% | Economically active population aged 15+ |
| Male unemployment rate | 6.2% | Economically active men aged 15+ |
| Female unemployment rate | 14.3% | Economically active women aged 15+ |
| Urban unemployment rate | 8.1% | Economically active urban population aged 15+ |
| Rural unemployment rate | 5.7% | Economically active rural population aged 15+ |
| Unemployment rate, ages 15–24 | 20.1% | Economically active population aged 15–24 |
| Unemployment rate, ages 25–35 | 14.7% | Economically active population aged 25–35 |

The same summary reports:
- provincial unemployment rates at the high end: Kermanshah 12.9%, Sistan and Baluchestan 12.3%, Khuzestan 12.1%;
- provincial unemployment rates at the low end: Tehran 4.8%, South Khorasan 5.3%, Markazi 5.4%;
- employed population distribution by broad economic sector: agriculture 13.9%, industry 33.3%, services 52.7%;
- employed population distribution by private/public sector: 85.9% / 14.1%.

The chapter's table 4-1 reports 1403 activity-status shares for the total population aged 15+:
- economically active: 41.0%;
- employed: 37.9%;
- previously employed unemployed: 1.6%;
- previously non-employed unemployed: 1.5%;
- economically inactive: 59.0%.

The values above are transcriptions from the PDF text layer. They have not yet been cross-checked against the original Excel tables or an SCI-hosted copy. Decimal notation in the Persian PDF uses slash-like separators (for example ۷/۶); the table above renders these as decimal points. The underlying PDF should be visually checked before formal publication of any number.

## 5. Important interpretation constraints

1. These are aggregate statistics, not microdata. They cannot validate the 638,590-row CSV, its 98-column schema, row key, weights, missingness, or questionnaire routing.
2. They cannot resolve the 100-variable metadata versus 98-column preview discrepancy.
3. They do not establish the validity of provincial estimates, confidence intervals, design effects, or standard errors beyond what is explicitly published in the source.
4. The yearbook states that its chapter uses LFS results and other administrative sources for some workforce-related material. Each table must be checked for its specific source before mixing it with survey estimates.
5. The sector distribution and private/public split describe employed persons, not the whole population. They must not be interpreted as shares of GDP, output or national income.
6. A single annual value is not a time series and does not by itself establish improvement or deterioration.
7. No comparison with LFS 1402 or 1404 should be made until definitions, age thresholds, population coverage, weights, questionnaire and estimation methods are reconciled.
8. The 1404 methodology report describes frame/listing updates in urban areas during winter 1403 and no equivalent rural listing update. This is a comparability risk to investigate, not proof that 1403 estimates are biased.

## 6. Potential role in the research baseline

Subject to source-authenticity review, these aggregate values may be used as **provisional secondary-publication observations** in a labour-market evidence ledger, with:
- source type = mirrored statistical yearbook chapter;
- publisher attribution = Statistical Centre of Iran as printed in the document;
- host = Iran Data Hub;
- authenticity = pending;
- artifact checksum = not yet independently recorded in this review;
- extraction method = PDF text-layer transcription;
- verification state = not independently cross-checked against Excel or SCI-hosted source;
- permitted use = descriptive citation with explicit provenance caveat;
- prohibited use = validation of microdata, independent re-estimation, or unsupported trend claims.

They should not yet be promoted to a fully verified National Baseline indicator.

## 7. Retrieval and provenance next actions

1. Locate the corresponding 1403 yearbook chapter or workbook on an SCI-controlled domain and compare the file byte-for-byte or by a trusted checksum.
2. Retrieve the corresponding Excel tables if publicly available; verify values, cell formats, footnotes, units, suppressed values and revisions.
3. Inspect the remaining Chapter 4 tables and record each table's specific source and reference period before adding indicators.
4. Search the official portal by Persian publication titles and the 1403 annual/quarterly release names, including archived or alternate portal paths.
5. Continue the separate microdata retrieval workstream; do not close DPQ-001 through DPQ-010 on the basis of aggregate publications.
6. When the XLS supplement is retrieved, reconcile the exact 100 metadata names with the exact 98 CSV headers and inspect questionnaire/code-list contents.

## 8. Disposition

**Microdata:** still NOT_ASSESSABLE for decision-grade use.  
**Aggregate yearbook values:** potentially useful as provisional secondary-publication evidence; issuer authenticity and table-level verification remain open.  
**Official SCI-hosted 1403 artifact:** not located in this bounded search.  
**National Baseline:** no indicator is promoted to fully verified status by this review.

**Review type:** Internal source-discovery and document review.  
**Independence:** Not an independent third-party statistical audit.  
**Raw microdata committed:** No.
