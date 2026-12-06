# GraphRAG Fundamentals: Why Relationships Need More Than Vector Search

## 1. The multi-hop question problem

Consider this question: "Who is the CEO of the e-commerce subsidiary of the company founded by Morgan Reed?"

The answer depends on a chain of facts:
1. Morgan Reed founded Northstar Group.
2. MarketHub is a subsidiary of Northstar Group.
3. Taylor Chen is CEO of MarketHub.

A conventional vector retriever embeds the question and retrieves text chunks with similar semantic representations. It may retrieve the founder passage, the subsidiary passage or the CEO passage. But the vector index does not inherently encode the complete directed path.

This is not a claim that vector RAG can never answer multi-hop questions. A sufficiently rich corpus, good chunking, query decomposition and iterative retrieval can help. The key difference is that graph retrieval explicitly represents and traverses relationships.

## 2. What is a knowledge graph?

A knowledge graph represents:
- Entities as nodes.
- Relationships as directed, typed edges.
- Properties as attributes.
- Evidence and provenance as traceable metadata.

For example:

`(Morgan Reed:Person)-[:FOUNDED]->(Northstar Group:Company)`

`(MarketHub:Company)-[:SUBSIDIARY_OF]->(Northstar Group:Company)`

`(Taylor Chen:Person)-[:CEO_OF]->(MarketHub:Company)`

The edge direction and relation type are semantically meaningful. A graph is not merely a collection of co-occurring names.

## 3. GraphRAG architecture

A practical hybrid architecture contains:
1. Document ingestion.
2. Chunking and metadata preservation.
3. Entity and relation extraction.
4. Ontology validation and entity resolution.
5. Graph construction.
6. Vector embedding and indexing.
7. Query entity detection.
8. Graph neighborhood retrieval.
9. Semantic vector retrieval.
10. Context fusion and grounded synthesis.

Neo4j stores the graph. ChromaDB stores chunk embeddings. Pydantic validates extraction outputs.

## 4. When GraphRAG is useful

Graph retrieval is particularly valuable when questions require:
- Multi-hop relationship traversal.
- Entity-centric exploration.
- Organizational or supply-chain dependencies.
- Ownership, acquisition and investment relationships.
- Network analysis and impact tracing.
- Combining structured relationships with unstructured evidence.

It may be unnecessary overhead for a small corpus of independent FAQ documents. Architecture should follow query patterns, not fashion.

## 5. The course example

We use a synthetic company corpus. It is deliberately small so that each node, edge and retrieved passage can be inspected. Later, replace it with a domain corpus and a reviewed ontology.

**Next:** turn documents into stable chunks and define the entity model.
