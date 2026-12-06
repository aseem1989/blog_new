# Evaluating and Productionizing GraphRAG

A fluent answer does not prove that the graph or retrieval pipeline is correct. GraphRAG must be evaluated at each stage.

## 1. Extraction metrics

Measure entity precision and recall, relation precision and recall, relation direction accuracy, type accuracy and evidence support. Track entity resolution separately because merging distinct entities can corrupt many downstream queries.

## 2. Retrieval metrics

Create a query set with expected entities, paths and supporting source chunks. Measure entity-linking accuracy, path recall at a bounded hop count, vector evidence recall@k and context precision.

## 3. Answer metrics

Measure answer correctness, faithfulness, citation correctness and uncertainty calibration. Human-reviewed examples remain essential. LLM-as-judge can assist triage but is not ground truth.

## 4. Visualization and observability

A useful UI should expose:
- Detected query entities.
- Retrieved graph nodes and typed edges.
- Vector passages and similarity scores.
- Source chunk identifiers.
- Graph hop limit and vector top-k.
- Answer citations.
- Latency, token usage and errors.

The goal is to make the reasoning evidence inspectable, not to make a graph diagram look impressive.

## 5. Production checklist

- Ontology governance and versioning.
- Entity aliases and resolution workflow.
- Evidence and provenance for every fact.
- Temporal and conflicting claim handling.
- Idempotent graph writes and index rebuilds.
- Document- and graph-level access control.
- Prompt-injection defense for retrieved text.
- Bounded traversal, timeouts and query limits.
- Regression tests and offline evaluation.
- Monitoring for drift, latency, cost and retrieval quality.

## 6. Final project

Build a GraphRAG assistant for a domain corpus. Include source ingestion, reviewed ontology, graph and vector stores, a multi-hop query set, hybrid retrieval, grounded answers and an evaluation report.

GraphRAG is not simply a graph database attached to an LLM. It is an evidence-preserving pipeline that combines semantic retrieval with explicit relationship reasoning.
