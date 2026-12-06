# Document Ingestion and Chunking for GraphRAG

Graph quality begins before a graph database is created. The ingestion pipeline must preserve source identity, document structure and evidence boundaries.

## 1. Document model

A useful document record contains:
- Stable document ID.
- Title.
- Source path or URI.
- Text.
- Optional timestamp, author, access-control labels and version.

The accompanying Notebook 01 loads Markdown files and extracts the first H1 as the title. It then creates overlapping chunks with stable IDs.

## 2. Why chunking matters

Chunks are consumed by two downstream processes:
- Embedding and semantic retrieval.
- LLM-based entity and relationship extraction.

If a chunk is too large, extraction may become noisy and retrieval may return irrelevant context. If it is too small, a subject and its relationship may be separated. Overlap helps preserve boundary context, but excessive overlap duplicates evidence and increases cost.

The reference project uses character-based chunks with paragraph and sentence boundary preferences. This is simple and reproducible, but production systems should evaluate token-aware or semantic chunking against their corpus.

## 3. Preserve provenance

Each chunk should retain:
- `chunk_id`
- `doc_id`
- document title
- chunk index
- character or token offsets
- source URI
- document version

The graph should preserve source chunk IDs on nodes and edges. The vector index should preserve the same IDs and metadata. This shared identity makes graph facts traceable to original passages.

## 4. Practical guidance

Do not assume a single chunk size works for all corpora. Evaluate chunk size, overlap, retrieval recall, extraction accuracy and context length together.

Notebook 01 includes a local corpus and chunking implementation. Change the chunk size and inspect whether key relations remain intact.

**Next:** use a constrained ontology and structured extraction to convert text into graph candidates.
