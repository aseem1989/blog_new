# ChromaDB and Hybrid Retrieval: Combining Graph and Vector Search

Graph retrieval and vector retrieval solve related but different problems.

Vector search is effective for semantic similarity: "find passages about X". Graph search is effective for explicit connectivity: "show how X is connected to Y". Hybrid retrieval combines them.

## 1. Vector indexing

Each document chunk is embedded into a dense vector. ChromaDB stores the embedding, original text, stable chunk ID and metadata. The course uses `sentence-transformers/all-MiniLM-L6-v2` as a compact CPU-friendly default, with an optional OpenAI embedding provider in the reference project.

The embedding model used at query time must be compatible with the one used for indexing. Changing embedding models generally requires rebuilding the index.

## 2. Graph retrieval

The query pipeline detects named entities, resolves them to canonical graph nodes and retrieves a bounded neighborhood. The result includes nodes, typed edges and supporting evidence.

Entity detection is not perfect. Exact name matching, aliases and fuzzy matching require careful evaluation.

## 3. Hybrid retrieval pipeline

1. Detect named entities in the query.
2. Find corresponding graph nodes.
3. Traverse a bounded neighborhood.
4. Run vector search for semantically relevant chunks.
5. Fuse graph facts and text evidence.
6. Synthesize an answer with citations and uncertainty.

## 4. Context fusion

Keep graph facts and vector passages distinguishable. Include source chunk IDs, document titles and similarity scores. Do not flatten everything into anonymous prose; preserving provenance helps the model and the user audit claims.

A simple fusion strategy concatenates graph triples and top-k passages. More advanced approaches can rerank, deduplicate, reconcile conflicting evidence and allocate context budgets.

## 5. When hybrid retrieval helps

It is particularly useful when a question requires both a relationship path and descriptive evidence. It is not guaranteed to outperform a well-tuned vector-only baseline on every query.

Notebook 04 implements ChromaDB indexing, Neo4j neighborhood retrieval and a transparent context-fusion step.

**Next:** evaluate the pipeline and design a reviewer-friendly application.
