# Productionizing Agentic RAG: Evaluation, Security and Reliability

A working demo is not a production agent. Production readiness requires evidence that the system chooses the right tools, uses correct arguments, respects permissions and handles failures safely.

## 1. Evaluation dimensions

Measure separate components:
- Retrieval recall and precision.
- Tool selection accuracy.
- Tool argument accuracy.
- Task completion rate.
- Answer faithfulness and citation quality.
- Unauthorized-action rate.
- Latency and cost.
- Recovery from tool errors.

A single answer-quality score hides important failure modes.

## 2. Test matrix

Build a dataset containing:
- Policy questions answerable from documents.
- Questions with missing evidence.
- Valid and invalid order IDs.
- Weather records with and without alerts.
- Known and unknown SKUs.
- Return requests that are eligible, ineligible and ambiguous.
- Multi-step requests.
- Prompt-injection attempts embedded in retrieved documents.
- Cross-user access attempts.

Use deterministic mocks for unit tests and controlled staging integrations for end-to-end tests.

## 3. Security boundaries

- Allowlist tools.
- Validate schemas and business rules.
- Authenticate and authorize every operation.
- Treat retrieved documents and tool outputs as untrusted data.
- Separate system instructions from retrieved content.
- Require approval for sensitive or irreversible writes.
- Use least-privilege credentials.
- Apply timeouts, rate limits and request-size limits.
- Redact secrets and sensitive data from logs.
- Keep audit trails for tool execution.

## 4. Reliability patterns

Use bounded retries only for transient failures. Use idempotency keys for writes. Return structured errors. Make tool outputs explicit about source, timestamp and freshness. Do not let the model silently convert missing data into a confident answer.

## 5. Human approval

For actions such as creating returns, cancelling orders or issuing refunds, insert an approval step where policy requires it. The model can prepare the action, but authorization should be explicit and enforced by application logic.

## 6. Deployment checklist

- Reproducible dependency lockfile.
- Secrets manager or workload identity.
- Centralized logs and traces.
- Metrics and alerts.
- Evaluation suite in CI.
- Tool-level authorization tests.
- Data retention and deletion controls.
- Rollback and incident procedures.

## Conclusion

Agentic RAG is not simply RAG with a more elaborate prompt. It is a system combining retrieval, tools, orchestration, state and operational controls. Reliability comes from the engineering boundaries around the model, not from model capability alone.