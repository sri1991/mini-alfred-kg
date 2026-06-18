# mini-alfred-kg

A working knowledge graph for EPC contract intelligence. Built in public over 12 weeks to demonstrate end-to-end KG construction on real regulated-industry documents.

## What this is

A KG that ingests EPC contracts (FIDIC Yellow Book 2017, NEC4 ECC, and bespoke GCCs) and answers questions like:

- "Show all obligations on the Contractor under FIDIC clause 8 with their time triggers."
- "Where does this Tata Power GCC deviate from FIDIC baseline?"
- "If Force Majeure is triggered under clause 18.4, which obligations are suspended?"

## Why

EPC contracts are the most relationship-dense documents in the regulated economy: parties, clauses, obligations, conditions, time triggers, jurisdictions. Vector RAG over them misses cross-clause reasoning. LLMs over them hallucinate. A properly designed knowledge graph is the right substrate. This repo demonstrates the design choices that make one work in production.

## Status

**Week 1 of 12.** Currently: ontology v0.1 design.

See [docs/01-why-this-exists.md](docs/01-why-this-exists.md) for the full motivation and [docs/02-design-decisions.md](docs/02-design-decisions.md) for the architectural rationale.

## Stack

- Python 3.12+
- Property graph layer: Kuzu (decision pending — see [ADR-001](docs/adr/0001-graph-database-selection.md))
- Vector layer: Postgres + pgvector
- LLM abstraction: LiteLLM
- Query API: FastAPI

## Reading list

This work is grounded in specific papers and codebases. See [docs/reading-list.md](docs/reading-list.md).

## License

MIT. The code is yours; the contract corpora are not (FIDIC, NEC are licensed — see [data/corpus/README.md](data/corpus/README.md)).

## Built by

Srinivas — Principal AI Architect. Find context on [LinkedIn](https://www.linkedin.com/) and the longer narrative in the #ShippedIt series.
