# Traditional RAG: The Foundation of Agentic AI

## 1. Why RAG exists

A language model's parameters are not a reliable substitute for a current, private or organization-specific knowledge source. Retrieval-Augmented Generation addresses this by retrieving relevant external passages at inference time and supplying them as context.

The canonical pipeline is:

**Question → embedding → vector retrieval → context assembly → generation → answer**

An embedding model maps text into a numerical vector. A vector index retrieves passages whose vectors are close to the query vector under a chosen similarity measure. The language model then synthesizes an answer from the retrieved passages.

## 2. Retrieval is not reasoning over a live system

Suppose a customer asks, "What is the return window?" A policy document may contain the answer. But "Where is order ORD-1001?" requires a lookup against an order system. "Is weather delaying the parcel?" requires current weather or carrier data. "Create a return" is a write operation.

A vector database cannot authoritatively answer these questions merely because the query contains relevant words. It can only return what was indexed.

## 3. Baseline implementation

The companion notebook implements a deterministic local retriever so that the mechanics can be run without cloud credentials. For a managed AWS deployment, Amazon Bedrock Knowledge Bases exposes a `retrieve` API through the Bedrock Agent Runtime client.

A minimal retrieval call has four important inputs:
- Knowledge Base identifier.
- Query text.
- Vector-search configuration.
- Number of results requested.

Inspect retrieved text, scores and source metadata. Do not treat a relevance score as a probability of truth. Preserve source provenance so that answers can be traced back to documents.

## 4. Context assembly and answer generation

Retrieval results must be converted into a bounded context. In a production system, context assembly should consider relevance, duplication, token budget, document freshness, access permissions and source quality.

The generation prompt should instruct the model to answer only from supplied evidence, distinguish missing evidence from negative evidence, and cite or identify supporting sources where possible.

## 5. Failure-mode experiment

Try five requests:
1. Explain the return policy.
2. Check an order's current status.
3. Determine whether current weather affects delivery.
4. Check current stock.
5. Create a return.

The first may be answerable from a static knowledge base. The others require external tools or operational systems. This experiment establishes the architectural reason for moving beyond baseline RAG.

## 6. Engineering lessons

- Retrieval quality and answer quality are different metrics.
- Chunking, metadata and embedding choice affect recall.
- Retrieval must enforce document-level access control.
- Freshness matters for rapidly changing facts.
- The model must not invent data when retrieval is insufficient.

**Next:** We expose external capabilities through explicit tool contracts and function calling.