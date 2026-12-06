# Building a Conversational Agent: Context, Memory and State

A useful assistant must understand follow-up questions. "Is the weather affecting it?" depends on what "it" refers to. Conversation context can resolve this, but memory design must be explicit.

## 1. Short-term conversation history

A simple approach retains the last N messages. The tutorial's chatbot uses a bounded recent history and lightweight context such as a name or order ID.

This is session memory: useful for follow-up turns, but not durable across sessions unless stored.

## 2. Context extraction

An application may extract entities such as order IDs from a conversation. Treat extracted values as hints, not authority. Validate the identifier against the authenticated user's permissions before querying a system.

If several orders are in context, ask the user which one they mean.

## 3. Different kinds of memory

- Session memory: recent conversation turns.
- User preferences: stable settings, requiring consent and controls.
- Operational records: orders and returns, which belong in authoritative business systems.
- Retrieval memory: searchable knowledge with provenance and access controls.

Do not turn chat history into a system of record.

## 4. Privacy and lifecycle

Define identity binding, retention, deletion, tenant isolation, encryption and data minimization. Avoid storing sensitive information unless it is necessary and authorized. Provide a way to clear session context.

Notebook 04 implements a small session object with a bounded message history and an order identifier. It intentionally does not claim to implement database-backed long-term memory.

**Next:** We model the workflow explicitly using LangGraph.