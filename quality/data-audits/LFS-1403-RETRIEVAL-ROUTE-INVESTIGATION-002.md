# LFS 1403 Retrieval Route Investigation 002

**Status:** DRAFT — PUBLIC PAGE RE-INSPECTED; ZIP ARTIFACTS STILL NOT RETRIEVED  
**Review date:** 2026-12-20  
**Dataset ID:** DS-IR-LFS-1403  
**Related records:**
- [LFS 1403 Public Metadata Reconciliation 001](LFS-1403-PUBLIC-METADATA-RECONCILIATION-001.md)
- [Pilot Data Provenance & Quality Audit 001](PILOT-DATA-PROVENANCE-AND-QUALITY-AUDIT-001.md)

## 1. Purpose and scope

This addendum records a further attempt to retrieve the small LFS 1403 supplement without requiring the project owner to supply files. It distinguishes successful inspection of the public landing page from actual retrieval of the ZIP archive.

No raw microdata or personally identifying records were downloaded, extracted, or committed.

## 2. Public source re-inspection

The current English landing page was fetched through an alternate page-scraping route:

https://irdatahub.com/en/lfs/1403/

The page returned HTTP 200 through that route and exposed the exact package links:

- CSV: https://files.irdatahub.com/LFS/1403/LFS-1403-csv.zip
- Supplement: https://files.irdatahub.com/LFS/1403/LFS-1403-supplement.zip
- Original-labelled SCI package: https://files.irdatahub.com/LFS/1403/LFS-1403-original.zip

The supplement is described as 26 KB and containing guides, questionnaires and code lists. The page identifies `lfs-1403-metadata-original.xls` as the source of its 100-variable listing. The same page preview reports 638,590 rows and 98 columns.

The repository-wide page states that files are stored on Cloudflare R2 and that the repository is independent and not affiliated with the Statistical Centre of Iran. This identifies the storage technology at a high level; it does not disclose a public bucket name, R2 account identifier, object key mapping beyond the download URLs, or an alternate endpoint.

## 3. Retrieval attempts and outcomes

| Route | Target | Result | Interpretation |
|---|---|---|---|
| Firecrawl scrape, original-file mode | Supplement ZIP | Rejected before download: file mode accepts PDF/document types, while the response was `application/zip` | Tool-format limitation; not evidence that the object is unavailable |
| Firecrawl page scrape | LFS 1403 landing page | Success; exact links and page content returned | Page metadata is inspectable; ZIP bytes were not returned |
| Browser/web direct open | Supplement ZIP | URL not accessible through the browser retrieval route | Tool access limitation; not evidence of deletion or unavailability |
| Analysis-runtime HTTPS request | Supplement ZIP | DNS resolution failed for the host | Runtime network/DNS limitation; no HTTP response or object status was obtained |
| Container download helper | Supplement ZIP | Download failed without an HTTP response | No conclusion about origin availability can be drawn |

The failed routes do not establish that the public object is offline. They establish only that the available retrieval paths in this session did not deliver the ZIP bytes.

## 4. Metadata observations now available from the page

The page's rendered variable table is accessible without downloading the supplement. It includes Persian descriptions and code labels for the published metadata entries. The page also exposes the complete preview header for the 98-column CSV distribution.

This is useful for preparing a provisional, page-derived comparison, but it is not a substitute for inspecting the XLS workbook or CSV archive:

- the 100-entry list is a website rendering attributed to an SCI workbook, not the workbook itself;
- the 98-column header is a website preview, not a byte-level extraction from the ZIP;
- display casing and labels may have been transformed during ingestion or rendering;
- no workbook sheet structure, hidden content, formulas, merged cells, or embedded documentation can be assessed from the page rendering;
- the page does not prove that the workbook and CSV were generated from the same release snapshot.

Therefore the 100-versus-98 discrepancy remains unresolved.

## 5. R2 route assessment

The statement that files are stored on Cloudflare R2 does not by itself provide a usable alternate retrieval URL. A public R2 object may be served through a custom domain, an R2 public development URL, or a Worker/custom origin. The available page reveals the custom download hostname but not the underlying bucket endpoint or account mapping.

No Cloudflare account was accessed, no private credentials were requested, and no account configuration was changed. No bucket enumeration or guessing of private object URLs was attempted.

A meaningful next attempt requires one of:
1. a retrieval environment with working DNS and outbound HTTPS to `files.irdatahub.com`;
2. an authorized browser download flow that can save binary ZIP responses;
3. a repository-maintainer-provided public mirror or alternate download URL;
4. an official SCI publication portal exposing the same edition-specific documentation.

## 6. Current evidence status

| Artifact | Current status |
|---|---|
| LFS 1403 landing page | PAGE_INSPECTED |
| Rendered 100-variable metadata list | PAGE_RENDERED; workbook NOT_INSPECTED |
| Rendered 98-column data preview | PAGE_RENDERED; CSV NOT_INSPECTED |
| Supplement ZIP | NOT_RETRIEVED |
| `lfs-1403-metadata-original.xls` | NOT_RETRIEVED / NOT_INSPECTED |
| Questionnaire, guide and code lists | NOT_RETRIEVED / NOT_INSPECTED |
| CSV ZIP | NOT_RETRIEVED |
| Original-labelled ZIP | NOT_RETRIEVED |
| Host-published SHA-256 values | HOST_ASSERTED; not independently verified |

## 7. Data protection and use restrictions

The LFS page labels the terms of use as **non-commercial use with credit**. This must not be interpreted as permission for unrestricted redistribution or commercial use.

The metadata describes `Pkey` as a questionnaire address. Until the actual data dictionary and file are inspected, the field's exact semantics and re-identification risk remain unresolved. No row-level records should be published in this repository.

## 8. Disposition

The retrieval investigation made progress in obtaining richer public-page evidence but did not obtain the requested archive. The dataset remains **NOT_ASSESSABLE for decision-grade use**. The public-page variable list may support a clearly labelled provisional metadata crosswalk, but it cannot close the artifact-level provenance, checksum, questionnaire, or methodology findings.

**Review type:** Internal retrieval investigation and desk review.  
**Independence:** Not an independent third-party audit.  
**No raw data committed:** Confirmed.
