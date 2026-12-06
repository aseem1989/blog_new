# Entity and Relationship Extraction with LLMs and Pydantic

The quality of a knowledge graph depends on what is extracted from source text. An LLM can identify entities and relations, but unconstrained generation often creates inconsistent labels, aliases and unsupported edges.

## 1. Define the ontology first

The course uses a compact set of entity types:
- Company
- Person
- Investor
- Product
- Location
- Industry
- Event

And relation types such as:
- FOUNDED
- CEO_OF
- BOARD_MEMBER_OF
- WORKS_AT
- SUBSIDIARY_OF
- ACQUIRED
- INVESTED_IN
- PARTNER_OF
- HEADQUARTERED_IN
- OPERATES_IN
- PRODUCES

A fixed ontology limits schema drift and makes graph queries predictable.

## 2. Structured extraction schema

Pydantic models define the expected output:
- Entity: canonical name, type and description.
- Relation: source, target, type and evidence.
- Extraction: lists of entities and relations.

Structured outputs catch malformed data and unsupported enum values before graph insertion. They do not establish factual truth. A syntactically valid relation may still be hallucinated.

## 3. Evidence and provenance

Every extracted relation should include a supporting evidence span and source chunk ID. For example:

`Morgan Reed -FOUNDED-> Northstar Group`

Evidence: "Morgan Reed founded Northstar Group."

The evidence is essential for auditing, conflict resolution and human review.

## 4. Deduplication and entity resolution

The same company may appear as "Northstar Group", "Northstar" or "Northstar Group Pvt Ltd". A basic key based on normalized name and type is useful, but production entity resolution needs aliases, context, external identifiers and ambiguity handling.

Do not merge two people simply because they share a name.

## 5. Extraction evaluation

Create a human-reviewed gold set and measure entity precision/recall, relation precision/recall, relation direction accuracy and evidence support. An LLM judge can prioritize review but should not be treated as definitive ground truth.

Notebook 02 demonstrates Pydantic validation, deduplication and provenance aggregation. Its synthetic annotations keep the lab deterministic; replace them with an LLM structured-output adapter for a live extraction pipeline.

**Next:** persist the validated graph in Neo4j.
