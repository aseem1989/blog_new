# ReAct Agents: Turning Tool Calls into Multi-Step Workflows

A tool-enabled model can request one function call. An agent needs a control loop that can interpret results and decide whether another action is needed.

## 1. The ReAct pattern

ReAct is commonly described as an iterative cycle of reasoning, acting and observing. In an implementation, the observable parts are:
- A model response or action decision.
- A structured tool call.
- A tool result.
- A subsequent model turn.

Do not confuse this with exposing hidden chain-of-thought. Applications should log concise action decisions, tool inputs and outputs, not request private internal reasoning.

## 2. The execution loop

A robust loop:
1. Sends the current conversation and available tool schemas.
2. Receives a final answer or tool-call request.
3. Validates and executes the requested tool.
4. Appends the tool result to the conversation in the required protocol.
5. Calls the model again.
6. Stops when the model finishes, an error occurs or a maximum iteration count is reached.

The companion notebook demonstrates the loop using a deterministic planner. This makes control flow reproducible without API credentials. Replace the planner with a model API that supports structured tool calling for a live model-driven implementation.

## 3. Multi-tool example

Question: "Check order ORD-1001 and tell me whether weather may affect delivery."

The agent needs an order lookup to discover the destination, then a weather lookup for that city. It should combine the two observations and state uncertainty accurately. It must not claim that weather caused a delay unless the available carrier or operational evidence supports that conclusion.

## 4. Failure handling

Production loops need:
- Maximum iterations.
- Per-tool and overall timeouts.
- Bounded retries for transient failures.
- Structured error results.
- Duplicate-call protection.
- Rate limits and budget controls.
- A safe fallback when the model requests an unavailable tool.

**Next:** We add conversation continuity and session-scoped memory.