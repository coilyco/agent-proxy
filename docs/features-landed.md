# Landed capabilities

Part of [FEATURES](FEATURES.md).

## Landed reliability collection tap


- **OpenAI-compatible request surface** - landed - `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/models`, including streaming and normalized reasoning content. `tools`, `tool_choice`, `parallel_tool_calls`, and `seed` reach the backend that can honor them, and a tool constraint an ollama-dialect backend would ignore gets a local 400, not a run that looks constrained. See [proxy-request-path.md](proxy-request-path.md).
- **Jev decision shim** - landed - `/v1/systemone` fronts TypeSafe's System One model in the vendor's shape, plus a flat-bodied `/v1/systemone/choice` sibling for a caller that cannot author the criteria map, with a mounted key the caller never holds. It emits the chat path's spans, metrics and trajectory events plus the proxy's first cost signal. See [systemone-shim.md](systemone-shim.md).
- **Remote MCP prompt surface** - landed - stateless Streamable HTTP at `/mcp`
  exposes model discovery and non-streaming prompt tools through the existing
  Agent Proxy policy, reliability, telemetry, and trajectory path. See
  [mcp.md](mcp.md).
- **Logical route registry** - landed - strict Deploy-mounted service and
  evaluation aliases hide physical backends from governed clients, route
  aliases through LiteLLM, and fail closed when direct rollback cannot serve a runtime. See
  [route-registry.md](route-registry.md).
- **Per-session context usage** - landed - `GET /v1/sessions/usage?id=...` reports a seat's context tokens per `x-agent-session-id`. See [session-usage.md](session-usage.md).
- **Backend-derived context safety** - landed - safe `num_ctx` derivation and injection, `OLLAMA_NUM_PARALLEL` compensation, context-budget trimming, a 400 for a prompt a local route would truncate, `context_window` in `/v1/models`, and loud truncation detection.
- **Current gateway resilience** - landed - bounded in-memory queue and workers, queue backpressure, structural response validation, retry with backoff, fallback chains, and per-backend circuit breakers.
- **Operational evidence** - landed - trace-correlated structured JSON logs, Prometheus metrics, OpenTelemetry traces, closed-set SigNoz exception events for every handled runtime failure under a bounded 13-code taxonomy with stage tags, Sentry crashes, traces and error logs, request spans, and Ollama final-response token plus phase-duration measurements for streaming and non-streaming requests.
- **Stream accounting instead of chunk spans** - landed - a streamed completion
  emits no per-SSE-chunk `http send` span. Frame count, bytes, total duration,
  and first-token latency ride on the request span instead, so a trace holding a
  streamed turn stays under the backend's per-trace span cap and still renders
  the work an operator opened it for. See
  [stream-accounting.md](stream-accounting.md).
- **Opt-in complete model I/O capture** - landed - complete normalized request
  and response bodies for non-streaming chat, reconstructed streaming chat,
  text completions, and MCP prompt calls are written to paired structured events
  and request-span attributes. Capture defaults off, fails hard on field loss,
  and is enabled on ser8 against restricted SigNoz storage. See
  issue #77.
- **Ward correlation** - landed - request, Ward run, workflow, repository, issue, and agent-session metadata joins in logs and spans.
- **Skill-use artifact observation** - landed - Ward reap `skill-usage.json`
  parsing durably retains metadata-only skill observations with run and
  engineering correlations while preserving structured logs and the
  `ward_skill_use_total` Prometheus counter.


- **LiteLLM parity decision and runner** - landed - a machine-readable comparison selects standalone LiteLLM, while an executable endpoint probe gates model discovery, chat shape, streaming, finish reasons, usage, and error mapping.
- **Authenticated LiteLLM inner-gateway client** - landed - mounted-file bearer authentication, service-key model filtering, tower-backed context metadata, safe top-level `num_ctx`, OpenAI option translation, and body-safe Ward correlation support a standalone LiteLLM hop without weakening Agent Proxy policy or trajectory ownership.
- **Provider prompt-cache accounting** - landed - the proxy normalizes DeepSeek,
  OpenAI-compatible, and Anthropic-style cache usage into the response usage
  block, spans, Prometheus counters, and the trajectory ledger, and keeps a
  provider that reports nothing distinguishable from a measured cache miss. It
  does not inject cache breakpoints or own a caching policy. See
  [proxy-prompt-cache.md](proxy-prompt-cache.md).
- **Runtime and delivery checks** - landed - SSM-backed configuration, local
  `/healthz`, metrics-only non-generating route readiness, `/metrics`,
  daemonless boot probing, container probing, and a reliability harness. Route
  readiness verifies authenticated LiteLLM control surfaces for hosted routes
  and adds Ollama catalog checks only when the registry declares local physical
  targets. It does not claim that GPU execution or completion validity was
  proven. See [readiness.md](readiness.md).

- **Versioned trajectory schema package** - landed - Pydantic producer and consumer validation, stable canonical serialization, compatibility fixtures, and a committed JSON Schema implement contract v1. Durable intake is the separate landed retention capability below.
- **Append-only trajectory retention** - landed - a bounded store validates and idempotently commits raw contract-v1 envelopes to SQLite, retains duplicate and quarantine receipts, blocks mutation with database triggers, and replays into fresh consumers. A bounded emitter keeps storage waits off the model hot path.
- **Request lifecycle trajectory emission** - landed - an opt-in hot-path tap
  offers metadata-only model actions and terminal execution outcomes to the
  bounded emitter without waiting for storage or retaining request and response
  bodies. Deployment enablement remains planned with durable storage.
