# Evidence Registry — Data Metadata

**Status:** DRAFT FOR OWNER REVIEW  
**Version:** 1.0.0  
**Created:** 2026-12-20

This directory maintains source and dataset metadata. It is not a raw-data repository and inclusion is not approval for analytical use.

## Registers
- [Source Registry v1](SOURCE-REGISTRY-v1.md)
- [Dataset Registry v1](DATASET-REGISTRY-v1.md)
- [Registry Operating Protocol v1](REGISTRY-OPERATING-PROTOCOL-v1.md)

## Status distinction
DISCOVERED means identified, not validated. PAGE_INSPECTED means a landing page was inspected, not that every artifact was authenticated. PROVENANCE_CHECKED, METHODOLOGY_REVIEWED and QUALITY_ASSESSED require documented evidence. FIT_FOR_USE and CONDITIONAL_USE must name the exact analytical use, population, geography and period. DISPUTED, REJECTED and RETIRED require a rationale.

## Data handling
Do not commit raw or microdata until provenance, licence, privacy, security and retention have been checked. Preserve source-native files separately from transformed files. Record SHA-256 only after obtaining the exact artifact and hashing it. Never publish personal, restricted or sensitive data.

## Initial limitation
This is a discovery inventory built from source pages and documentation inspected on 2026-12-20. It is not a complete census of Iranian data sources. Recheck URLs, publication status, availability and terms at acquisition time.