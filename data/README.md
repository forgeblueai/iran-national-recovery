# Data Governance and Directory Guide

This directory is for carefully selected public data artifacts and metadata. Do not upload raw datasets until provenance, rights, privacy and security have been checked.

## Directory intent
- metadata/: source records, dataset descriptions and provenance.
- dictionaries/: indicator definitions, units and classifications.
- processed/: derived data only when reproducible and permitted.
- synthetic/: clearly labelled synthetic examples that contain no real personal records.

## Required dataset record
Name; publisher; source URL; access date; reference period; geography/population; variables; units; methodology; revisions; license/terms; transformations; known limitations; quality assessment; checksum where useful.

## Rules
- Public availability is not the same as permission to redistribute.
- Prefer source links and reproducible acquisition steps where licensing is unclear.
- Never commit personal, sensitive, restricted or secret data.
- Never replace missing values with zero without a defensible rule.
- Keep raw, cleaned and derived data distinguishable.
- Preserve source versions and transformation history where possible.
