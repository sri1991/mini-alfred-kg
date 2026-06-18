# Ontology

The ontology is the product. The code is implementation detail. That's why this
directory sits at the repo root rather than under `src/`.

## Versioning approach

- Ontology versions are **explicit, numbered, and immutable once published**:
  `v0.1.yaml`, `v0.2.yaml`, … A released version is never edited in place;
  changes ship as a new file.
- Versions follow a loose **semver intent**:
  - **patch** — additive, backwards-compatible (new optional property, new enum value);
  - **minor** — new entity/relation types that don't break existing instances;
  - **major** — breaking changes to existing types or relationships.
- Every non-trivial modelling decision (e.g. "obligations are nodes, not edges")
  is recorded as an ADR under [`../docs/adr/`](../docs/adr/) and referenced from
  the ontology file it affects.
- Each version states its **status** (`draft` → `review` → `published`) in the
  file header.

## Current version

`v0.1.yaml` — **draft**, Week 1. Defines the core EPC contract vocabulary.
