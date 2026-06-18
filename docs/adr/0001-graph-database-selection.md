# ADR-001: Graph database selection

- **Status:** Proposed
- **Date:** 2026-06-18

## Context

The KG needs a property-graph store for the contract model (parties, clauses,
obligations, conditions, time triggers, jurisdictions) and the relationships
between them. Candidate stores under consideration include Kuzu (embedded,
columnar, Cypher), Neo4j (mature, server-based), and Memgraph. Selection
criteria: query expressiveness for cross-clause reasoning, embeddability and
operational simplicity for a solo build, license, and how cleanly ontology
versions map onto schema migrations.

## Decision

**Pending.** The README currently names Kuzu as the leading candidate. This ADR
will be updated to `Accepted` once v0.1 of the ontology is drafted and the access
patterns are concrete enough to evaluate the candidates against real queries.

## Consequences

To be filled in when the decision is made. The store choice constrains the query
layer (Cypher vs other), deployment story, and how the vector layer
(Postgres + pgvector) is joined to the graph at query time.
