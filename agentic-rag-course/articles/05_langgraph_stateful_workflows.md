# LangGraph for Stateful Agentic Workflows

As agent workflows grow, manually maintaining message histories, routing and tool execution becomes harder. A graph abstraction makes the control flow explicit.

## 1. Graph model

A simple tool-using agent has:
- An agent node that invokes the model.
- A tools node that executes approved tools.
- A conditional edge that checks whether the model requested tools.
- A loop from tools back to the agent.
- An end state when no further tool call is requested.

Conceptually:

`START → agent → tools? → agent → ... → END`

## 2. State

The graph carries a state object, commonly including a message sequence. A message reducer such as `add_messages` appends new messages while preserving conversation history.

## 3. ToolNode and routing

LangGraph's prebuilt tool node can execute tools bound to the model. A conditional routing function directs execution to the tools node when tool calls exist; otherwise, the graph ends.

## 4. Checkpointing

A checkpointer stores graph state between invocations. An in-memory saver is useful for local experiments. Production persistence requires a durable backend, access controls, retention policy and thread identity design.

A thread identifier must not be guessed or shared across users. State isolation is a security property.

## 5. When to use a graph

Use explicit graph orchestration when you need branching, retries, human approval, durable state, sub-workflows or observability. A small single-tool assistant may not need a graph framework.

Notebook 05 contains an optional LangGraph implementation. It requires a configured model provider and compatible package versions.

**Next:** Production hardening and evaluation.