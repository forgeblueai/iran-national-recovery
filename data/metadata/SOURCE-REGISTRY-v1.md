# Source Registry v1

**Status:** DRAFT FOR OWNER REVIEW  
**Version:** 1.0.0  
**Initial discovery review:** 2026-12-20

## Purpose
This register identifies publishers, source families and discovery portals. It does not certify the quality of any dataset. A publisher may issue multiple datasets and vintages; see the separate Dataset Registry.

## Status vocabulary
| Status | Meaning |
|---|---|
| DISCOVERED | Candidate identified; substantive checks incomplete. |
| PAGE_INSPECTED | Landing page or documentation inspected; artifacts not necessarily authenticated. |
| PROVENANCE_CHECKED | Publisher, source chain and exact artifact identity checked. |
| METHODOLOGY_REVIEWED | Definitions, collection/estimation methods and revisions reviewed. |
| QUALITY_ASSESSED | Coverage, missingness, uncertainty, bias and comparability assessed. |
| FIT_FOR_USE | Accepted for a named analytical use only. |
| CONDITIONAL_USE | Usable only with documented restrictions and caveats. |
| DISPUTED | Material conflict or concern remains unresolved. |
| REJECTED | Not suitable for the specified use; rationale required. |
| RETIRED | Not recommended for new work; history retained. |

All entries below begin as DISCOVERED. Discovery of a landing page is not validation of every underlying dataset.

## Source records
| Source ID | Publisher / steward | Source family | Domain | Role | URL | Status | Outstanding checks |
|---|---|---|---|---|---|---|---|
| SRC-IR-001 | Statistical Center of Iran (SCI) | Official statistics portal and survey publications | Cross-domain | Intended primary producer | https://www.amar.org.ir/ | DISCOVERED | Verify current portal paths, exact series, metadata, revisions, access and file authenticity. |
| SRC-IR-002 | Central Bank of Iran (CBI) | Monetary, banking, national accounts and external-sector statistics | Macro / finance | Intended primary producer | https://www.cbi.ir/ | DISCOVERED | Identify exact tables, definitions, release calendar, revisions and methodology. |
| SRC-IR-003 | Iran Data Hub | Hosted microdata and economic-data archive | Household / labour / macro | Secondary host; not original producer by default | https://irdatahub.com/en/ | DISCOVERED | Trace each artifact to origin; compare original files; verify transformations, completeness, licence and checksums. |
| SRC-INT-001 | International Monetary Fund | WEO and country data | Macro / fiscal / external | International compiler and estimator | https://www.imf.org/external/datamapper/profile/IRN/ | DISCOVERED | Capture exact WEO vintage, series codes, units, staff estimates vs projections and metadata. |
| SRC-INT-002 | World Bank | MPO, Poverty and Equity Briefs, WDI and PIP | Macro / poverty / development | Compiler, estimator and analytical publisher | https://www.worldbank.org/en/country/iran | DISCOVERED | Record edition and vintage; distinguish observations, modeled estimates and projections; inspect underlying inputs. |
| SRC-INT-003 | International Labour Organization | ILOSTAT | Labour / decent work | International statistical compiler | https://ilostat.ilo.org/ | DISCOVERED | Inspect indicator metadata, national-source attribution, modeled vs reported series and breaks. |
| SRC-INT-004 | World Health Organization | Global Health Observatory / country data | Health | International compiler and estimator | https://data.who.int/ | DISCOVERED | Record indicator-specific source, method, uncertainty, year, coverage and validation status. |
| SRC-INT-005 | Food and Agriculture Organization | FAOSTAT and AQUASTAT | Agriculture / food / water | International statistical compiler | https://www.fao.org/faostat/ ; https://www.fao.org/aquastat/ | DISCOVERED | Inspect variable metadata, reference years, national submissions, modeled values and spatial granularity. |
| SRC-INT-006 | UNESCO Institute for Statistics | Education and science statistics | Education / skills / R&D | International statistical compiler | https://uis.unesco.org/ | DISCOVERED | Check reporting completeness, definitions, estimation and cross-system comparability. |
| SRC-INT-007 | UNDP | Human Development Data Center | Human development / inequality | International compiler and analytical publisher | https://hdr.undp.org/data-center | DISCOVERED | Record component sources, source years, imputations, revisions and limits of aggregate indices. |
| SRC-INT-008 | OECD | Well-being Data Monitor / How's Life? | Multidimensional well-being | Methodological framework and indicator publisher | https://www.oecd.org/en/data/tools/well-being-data-monitor.html | DISCOVERED | Assess Iran coverage, conceptual transferability, missing domains and comparability. |
| SRC-INT-009 | UN Statistics Division | SDG Global Database | SDG indicators | International statistical compiler | https://unstats.un.org/sdgs/dataportal | DISCOVERED | Identify custodian agency per indicator; distinguish national submissions from international estimates. |
| SRC-INT-010 | Energy Institute | Statistical Review of World Energy | Energy | Secondary statistical compilation | https://www.energyinst.org/statistical-review | DISCOVERED | Trace underlying sources, conversion factors, revisions and definitions. |
| SRC-ACA-001 | OpenAlex | Scholarly works and institution metadata | Research discovery | Discovery index, not publication authority | https://openalex.org/ | DISCOVERED | Verify each paper at publisher/repository; inspect peer review, corrections and retractions. |
| SRC-ACA-002 | Crossref | DOI and scholarly metadata | Research discovery | Metadata infrastructure | https://www.crossref.org/ | DISCOVERED | Verify DOI metadata against publisher record; registration is not quality endorsement. |
| SRC-ACA-003 | Google Scholar | Scholarly search index | Research discovery | Discovery index | https://scholar.google.com/ | DISCOVERED | Verify primary publication, duplicate versions, retractions and venue quality. |

## Source-selection rules
1. Prefer the original statistical producer for national observations and microdata.
2. Use international systems for comparison and alternative estimates, preserving their own vintages and methods.
3. Treat portals and aggregators as hosts unless they are demonstrably the producer.
4. A paper supports specific claims, not an entire domain.
5. Citation counts, prestige and search rank are not quality scores.
6. Map upstream dependencies before counting sources as independent corroboration.
7. Preserve contrary evidence and rejected sources with reasons.
8. Missing published values do not prove the phenomenon is absent.

## Required fields for future entries
Source ID; canonical publisher/steward; title/series; source type; domain; primary/secondary role; canonical URL; exact artifact identifier; publication and access dates; language; geography; population; period; collection/estimation method; metadata URL; revision policy; licence/terms; privacy/security classification; upstream dependencies; limitations; assessment status; permitted use; reviewer; review date; change history.

## Initial outcome
This is a discovery map across national producers, international statistical systems, specialist agencies and research indexes. It does not establish completeness, independence, currentness or fitness for policy-grade inference. Next work must inspect exact datasets and series rather than maximize source count.