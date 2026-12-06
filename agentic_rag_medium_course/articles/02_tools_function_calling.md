# Giving RAG Tools: Function Calling, Contracts and Safe Execution

Traditional RAG retrieves passages. Agentic applications also need access to APIs, databases and controlled business operations. The bridge is a tool interface.

## 1. What is a tool?

A tool is an application function exposed to a model through a structured contract. The contract describes its name, purpose, input schema and required fields. The model proposes a call; the application validates and executes it.

The model does not execute Python directly. Your application owns the execution boundary.

## 2. The five tools in our example

| Tool | Capability | Teaching implementation |
|---|---|---|
| `search_knowledge_base` | Search policy content | Local corpus; can be replaced with Bedrock retrieval |
| `check_order_status` | Read an order | Synthetic in-memory record |
| `get_weather_alerts` | Read weather alerts | Synthetic in-memory record |
| `check_inventory` | Read stock | Synthetic in-memory record |
| `create_return_request` | Create a return | Synthetic in-memory write |

This distinction is important: the course demonstrates orchestration, not a live commerce integration.

## 3. Function-calling lifecycle

1. Send the user request and tool schemas to a tool-capable model.
2. The model returns either a normal response or a structured tool-call request.
3. Parse the tool name and arguments.
4. Verify the tool is allowlisted.
5. Validate arguments against a schema and business rules.
6. Execute the function under the user's authorization.
7. Return the result to the model using the provider's tool-call protocol.
8. Let the model produce a grounded response or request another tool.

## 4. Why schemas matter

A schema reduces ambiguity. It can constrain types, required fields, ranges and unexpected properties. But schema validity is not business validity. An order ID may be a valid string but still belong to another customer. Authorization must be enforced inside the tool adapter.

## 5. Read operations versus write operations

A stock lookup is a read. Creating a return changes external state. Write operations need stronger controls:
- Authenticate the user.
- Verify resource ownership.
- Check eligibility and current state.
- Prevent duplicate submissions.
- Require confirmation when appropriate.
- Use idempotency keys.
- Record an audit event.

Never interpret a model-generated tool call as user authorization.

## 6. Implementation

Notebook 02 defines a tool registry and a dispatcher. The dispatcher uses an allowlist rather than dynamic function lookup. It also demonstrates how a mock return request mutates in-memory state.

**Next:** We combine tool calling with an iterative decision loop.