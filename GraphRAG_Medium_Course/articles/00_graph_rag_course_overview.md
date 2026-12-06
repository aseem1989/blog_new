# GraphRAG from First Principles to Production: A Hands-On Course

Large language models can summarize passages remarkably well, but questions involving relationships across multiple entities expose a limitation of ordinary vector retrieval. A vector search finds semantically similar text; it does not inherently maintain a traversable model of who acquired whom, which person founded a company, or which subsidiary is led by a particular executive.

Graph Retrieval-Augmented Generation (GraphRAG) addresses this class of problems by representing entities and relationships explicitly and combining graph traversal with semantic retrieval.

This course builds a practical hybrid GraphRAG system using Python, Pydantic, Neo4j and ChromaDB.

## What you will build

A knowledge assistant that can answer questions such as:

"Who leads the e-commerce subsidiary of the company founded by Morgan Reed?"

To answer, the system must connect:
- Morgan Reed —FOUNDED→ Northstar Group
- MarketHub —SUBSIDIARY_OF→ Northstar Group
- Taylor Chen —CEO_OF→ MarketHub

The assistant retrieves the relationship path from Neo4j, supporting passages from ChromaDB, fuses the evidence and generates a grounded answer.

## Course roadmap

1. GraphRAG fundamentals, document loading and chunking.
2. Entity and relationship extraction with constrained Pydantic schemas.
3. Knowledge graph construction and querying with Neo4j.
4. Vector indexing with ChromaDB and hybrid retrieval.
5. Evaluation, grounded synthesis, visualization and production design.

## Source and implementation note

The course notebooks are newly authored teaching implementations aligned with the GraphRAG Python modules available for this project. The original module architecture includes `data_loader.py`, `graph_extractor.py`, `graph_builder.py`, `vector_index.py`, `hybrid_retriever.py`, `llm_client.py`, `evaluator.py` and `visualization.py`. The notebooks use a small synthetic corpus for reproducibility; they are not a reproduction of the original 79-chunk course dataset.

The system is intentionally hybrid: vector retrieval answers "find passages about X"; graph retrieval answers "show how X connects to Y". Real applications often need both.
