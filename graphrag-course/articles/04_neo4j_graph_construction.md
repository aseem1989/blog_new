# Building a Knowledge Graph with Neo4j and Cypher

Once entities and relationships are validated, the next step is graph persistence. Neo4j provides a property graph model and Cypher query language for representing and traversing connected data.

## 1. Node and edge design

A generic node model can use `:Entity` with `name`, `type`, `description` and `source_chunks` properties. Typed relationships represent facts such as `FOUNDED`, `SUBSIDIARY_OF` and `CEO_OF`.

A uniqueness constraint on `(name, type)` prevents duplicate canonical entities.

## 2. Idempotent insertion

Use Cypher `MERGE` rather than blindly creating nodes and edges. Re-running the ingestion pipeline should update existing entities rather than create duplicates.

Always pass user and document values as query parameters. Relationship type names are special in Cypher and cannot be parameterized like ordinary values; validate them against a strict allowlist before including them in a query template.

## 3. Traversal

A multi-hop query can explicitly traverse:
- Founder to company.
- Company to subsidiary.
- Subsidiary to CEO.

Bound traversal depth and result count. Unrestricted expansion can produce large, noisy subgraphs and degrade latency.

## 4. Evidence on relationships

Store evidence snippets and source chunk IDs on relationships. This allows the answer synthesizer or reviewer to inspect why an edge exists.

For conflicting or time-dependent facts, a simple edge may be insufficient. Consider validity intervals, source authority, extraction confidence and separate claim nodes.

## 5. Operational safety

The project code includes a destructive database reset helper. Never run it against shared or production data. Use a dedicated development database and explicit safeguards.

Notebook 03 demonstrates Neo4j connectivity, constraints, `MERGE`-based insertion and multi-hop Cypher queries.

**Next:** combine graph traversal with semantic vector search.
