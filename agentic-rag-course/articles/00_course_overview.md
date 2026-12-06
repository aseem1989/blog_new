# From Traditional RAG to Agentic RAG: A Practical Engineering Course

Retrieval-Augmented Generation (RAG) gives language models access to external knowledge. But retrieval alone is not enough for applications that must inspect live operational data, coordinate multiple systems or perform controlled actions.

This course builds that progression from first principles. We begin with a baseline retrieval pipeline, introduce tools and function calling, implement a bounded ReAct loop, add conversation context, and finally express the workflow as a stateful LangGraph.

## What you will build

An e-commerce support assistant that can:
- Search a return-policy knowledge base.
- Look up order status.
- Inspect weather alerts relevant to a shipment.
- Check inventory.
- Create a return request in a controlled demonstration environment.

The order, weather, inventory and return examples are synthetic. They demonstrate interfaces and orchestration; they are not live integrations with a retailer.

## Learning path

1. Baseline RAG and failure modes.
2. Tool contracts, function calling and safe dispatch.
3. ReAct orchestration.
4. Multi-turn conversation and short-term memory.
5. Stateful workflows with LangGraph.
6. Production engineering, evaluation and security.

## Who should read this?

Python developers, data scientists, ML engineers and AI application architects who understand basic API usage and want to build reliable tool-using LLM systems.

## Repository structure

The accompanying ZIP contains five executable notebooks, one per technical stage, plus setup notes and this Medium article series. The notebooks are teaching implementations reconstructed from the available tutorial transcript and cross-validation notes, not copies of the original instructor notebooks.

## Core distinction

RAG retrieves evidence. Tools expose capabilities. Agent orchestration selects and sequences those capabilities. A production agent needs all three, plus authorization, validation, observability and evaluation.