# Dataset Registry v1

**Status:** DRAFT FOR OWNER REVIEW  
**Version:** 1.0.0  
**Initial discovery review:** 2026-12-20

## Purpose and identifiers
A dataset record describes a specific statistical product, edition, vintage or microdata release. It is distinct from its publisher or portal.

Suggested IDs:
- DS-IR-HEIS-YYYY for annual Household Income and Expenditure Survey editions.
- DS-IR-LFS-YYYY for annual Labour Force Survey editions.
- DS-INT-IMF-WEO-YYYYMM for WEO vintages.
- DS-INT-WB-MPO-YYYYMM for MPO editions.
- DS-INT-AGENCY-FAMILY-VINTAGE for other series.

YYYY for Iranian survey IDs is the Iranian calendar label, not a Gregorian year. Preserve the producer's label and document calendar mapping.

## Lifecycle
DISCOVERED → ARTIFACT_LOCATED → PROVENANCE_CHECKED → METADATA_REVIEWED → QUALITY_ASSESSED → FIT_FOR_USE or CONDITIONAL_USE. Other states: NOT_ASSESSABLE, DISPUTED, REJECTED, SUPERSEDED, RETIRED, ACCESS_BLOCKED. Record evidence for every transition.

## Initial inventory
| Dataset ID | Dataset / edition | Original producer / publisher | Reference period | Coverage | Access route | Format / notes | Status | Critical checks |
|---|---|---|---|---|---|---|---|---|
| DS-IR-HEIS-1404 | Household Income and Expenditure Survey 1404 | SCI; hosted by Iran Data Hub | Iranian year 1404; host labels 2025–26 | Urban and rural households; detailed design unknown | https://irdatahub.com/en/heis/1404/ | Host lists CSV tables, supplements and original SCI files; 42 tables; some header-only tables noted | DISCOVERED | Authenticate original; questionnaire, weights, strata/PSU, nonresponse, variable definitions, empty tables, confidentiality, licence and comparability. |
| DS-IR-HEIS-1403 | Household Income and Expenditure Survey 1403 | SCI; hosted by Iran Data Hub | Iranian year 1403; host labels 2024–25 | Urban and rural households; detailed design unknown | https://irdatahub.com/en/heis/1403/ | CSV tables, supplements and original SCI files; 42 tables | DISCOVERED | Verify source and same design details; compare structure, codes, weights and questionnaire with adjacent years. |
| DS-IR-HEIS-1402 | Household Income and Expenditure Survey 1402 | SCI; hosted by Iran Data Hub | Iranian year 1402; host labels 2023–24 | Urban and rural households; detailed design unknown | https://irdatahub.com/en/heis/1402/ | CSV tables, supplements and original SCI files | DISCOVERED | Same checks; inspect table structure and comparability before pooling. |
| DS-IR-LFS-1403 | Labour Force Survey 1403 | SCI; hosted by Iran Data Hub | Iranian year 1403; host labels 2024–25; quarterly rounds | People aged 15+ per host description; frame/exclusions to verify | https://irdatahub.com/en/lfs/1403/ | One CSV table, supplements and original SCI files | DISCOVERED | Questionnaire, sampling frame, rotation, weights, seasonality, labour definitions, nonresponse and provincial precision. |
| DS-IR-LFS-1404-REPORT | Labour Force Survey annual report 1404 | SCI report surfaced via Iran Data Hub file host | Iranian year 1404 | National and provincial labour estimates per report description | https://files.irdatahub.com/LFS/1404/reports/LFS-1404-annual-report.pdf | PDF summary report, not raw microdata | DISCOVERED | Verify full official release, exact periods, confidence intervals, sample design and revisions. |
| DS-INT-IMF-WEO-202610 | World Economic Outlook October 2026 vintage | IMF | Annual series; historical periods and projections vary | Country and aggregate level | https://www.imf.org/external/datamapper/profile/IRN/ ; https://www.imf.org/en/Publications/WEO/weo-database/2026/October | Database / DataMapper; includes staff estimates and projections | DISCOVERED | Capture exact vintage, series codes, units, historical vs projected status, splicing, revisions and source dependencies. |
| DS-INT-WB-MPO-202610 | Macro Poverty Outlook for Iran, Annual Meetings 2026 | World Bank | Outlook 2026/27; edition dated 2026-10-01, disclosed 2026-10-15 | National outlook | https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099741010152618088 | Final analytical brief, not raw statistical dataset | DISCOVERED | Retrieve report; record underlying series, assumptions, fiscal-year convention, uncertainty and common inputs. |
| DS-INT-WHO-GHO-IRN | WHO Global Health Observatory — Iran indicators | WHO | Indicator-specific years and releases | National indicators; coverage varies | https://data.who.int/ | Online indicator database; not one homogeneous dataset | DISCOVERED | Create indicator-level records; identify national reported vs WHO-estimated values, intervals and update dates. |
| DS-INT-FAO-AQUASTAT-IRN | AQUASTAT water/agriculture indicators — Iran | FAO | Variable-specific reference years | National; subnational detail varies | https://www.fao.org/aquastat/en/databases/maindatabase | Database with data-point, variable and database metadata | DISCOVERED | Extract Iran values and metadata; inspect last observation year, estimation flags, definitions and basin-level gaps. |
| DS-INT-ILO-ILOSTAT-IRN | ILOSTAT labour indicators — Iran | ILO | Indicator-specific | National; disaggregation varies | https://ilostat.ilo.org/data/ | Statistical database | DISCOVERED | Record source attribution and reported/harmonized/modelled status; inspect breaks and overlap with SCI LFS. |
| DS-INT-UIS-IRN | UIS education and science indicators — Iran | UNESCO UIS | Indicator-specific | National; education levels vary | https://uis.unesco.org/ | Statistical database | DISCOVERED | Definitions, reporting completeness, estimates, missingness and comparability with national administrative data. |
| DS-INT-UNDP-HDR-IRN | Human Development Data Center — Iran series | UNDP | Edition- and component-specific | National aggregate; distributional detail varies | https://hdr.undp.org/data-center | Composite indices and component series | DISCOVERED | Technical notes, component source years, imputations, revisions and limits of HDI/IHDI. |
| DS-INT-UNSD-SDG-IRN | SDG Global Database — Iran observations | UN Statistics Division / custodian agencies | Indicator-specific | National; some subnational records | https://unstats.un.org/sdgs/dataportal | Multi-agency indicator database | DISCOVERED | Custodian agency, national vs international estimates, metadata and missingness. |
| DS-INT-EI-ENERGY-IRN | Statistical Review of World Energy — Iran tables | Energy Institute | Edition-specific annual series | National energy data | https://www.energyinst.org/statistical-review | Annual statistical compilation | DISCOVERED | Underlying sources, conversion methodology, stock/flow definitions, revisions and reconciliation with national data. |

## Critical interpretation notes
### Hosted microdata
Iran Data Hub is an access route/host in this register, not automatically the original producer. Compare hosted files labelled original against an official SCI distribution or independently authenticated copy. Document any transformation.

### Calendar and reference period
Preserve the producer's calendar label and exact period boundaries. Do not silently treat an Iranian year as a Gregorian calendar year.

### Independence
IMF, World Bank, ILO, WHO and other agencies may use national data, shared inputs or models. Map upstream dependencies before counting apparent agreement as independent corroboration.

### Reports vs datasets
The World Bank MPO and SCI LFS annual report are publications. They are not raw microdata or complete underlying series.

### No baseline values endorsed
No numerical baseline value is entered here. Figures displayed on source pages remain source-reported until exact series, vintage, units, period and status are checked.

## Required fields
Dataset ID; exact title; publisher; original producer; host; Source ID; stable landing URL; exact artifact URL/identifier; release/vintage; publication and retrieval dates; reference period; calendar; geography; target population; sampling frame; unit of observation; sample design; weights; variables; definitions; units; method; revisions; missingness; uncertainty; quality flags; raw/cleaned/derived status; format; size; checksum; licence; privacy classification; transformations; code; upstream dependencies; limitations; fitness-for-use statement; reviewer; status; change log.

## Initial outcome
The first pilot candidates are HEIS 1403/1404 and LFS 1403, with IMF WEO October 2026 and World Bank MPO 2026 as macro context. None is certified FIT_FOR_USE. Artifact-level provenance and methodology review is still required.