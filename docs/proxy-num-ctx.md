# Auto num_ctx and the NUM_PARALLEL coupling

Part of [proxy.md](proxy.md).

### Auto num_ctx from the backend's real context window

The proxy no longer guesses `num_ctx` from a hand-maintained table (issue #32).
Ollama's `/api/tags` reports each model's real `context_length` in
`details.context_length` (confirmed live: `qwen3:8b` = 40960, `qwen3:4b` =
262144). The proxy reads it once (cached), and injects

```
num_ctx = min(context_length, PROXY_NUM_CTX_CEILING) - PROXY_NUM_CTX_HEADROOM
```

so a model rides its own real window up to the VRAM-safe ceiling. With the
defaults (ceiling 49152, headroom 1024): `qwen3:8b` -> 39936, `qwen3:4b` ->
48128. The **caller can never override `num_ctx`** - upstream forces the derived
value even if a client sends its own - which is the whole point of the proxy.

`num_ctx` binds local routes only. A hosted route derives its prompt budget
from the model, not from VRAM - see
[context-budget-per-model.md](context-budget-per-model.md).

The larger litellm-as-core re-core that supersedes this routing layer entirely
is tracked in `coilyco-bridge/agentic-os-hardware#25` and is compatible with this
phase-1 change.

### A prompt past a local window is refused (COI-3824)

Ollama cuts a prompt longer than its loaded `num_ctx` to about half the window and answers the rest with HTTP 200 and `finish_reason=length` (measured on `evaluation/qwen3-8-27b`: every prompt past 48128 processed exactly 24,066 tokens and answered wrong). The budget guard trims older turns first. A prompt that still overflows, always the case for one large turn, gets a **400** on a local route before dispatch, with `code: context_length_exceeded` and OpenAI's wording ("maximum context length is N tokens ... your messages resulted in M tokens"), so harnesses that compact on that error keep working.

* The limit is `num_ctx - PROXY_NUM_CTX_HEADROOM`, so the reply keeps its headroom. The size is the tiktoken `cl100k_base` count, `tools` schemas included, times `PROXY_LOCAL_TOKEN_ESTIMATE_FACTOR` (default 1.12), because Qwen counted 9.1 to 9.2% more than cl100k on the COI-3809 probes. Unscaled, the gate let 48.1k-to-51.4k-token prompts truncate. 1.12 is Jev's pick over 1.10, 1.15 and 1.20 (probabilities 0.20, 0.30, 0.16, confidence 0.12), measured on one English filler only.
* Behind the estimate, a local Ollama request carries `shift: false`, so Ollama counts the rendered prompt in the model's own tokenizer and answers 400 instead of keeping `num_ctx - (num_ctx - num_keep) / 2` tokens. The proxy passes that 400 on with `code: context_length_exceeded`. A reply that reaches the window end now stops with `length` instead of shifting.
* A hosted route is unchanged: its provider owns the window and reports its own error.
* `/v1/models` carries `context_window` per route (the loaded `num_ctx` when local, the declared window or `null` when hosted) and `max_prompt_tokens` for a local route.

### The OLLAMA_NUM_PARALLEL coupling (issue #33)

The `num_ctx` the proxy injects is the model's **total** context. ollama then
**divides it across `OLLAMA_NUM_PARALLEL` slots**, so a single request's usable
window is `num_ctx / NUM_PARALLEL`. On a backend running `OLLAMA_NUM_PARALLEL=2`,
an injected `num_ctx=49152` delivers only ~24576 tokens per request - the flagship
fix silently halved, one layer down. Measured live (Windows tower, `qwen3:4b`,
`OLLAMA_NUM_PARALLEL=2`): `num_ctx=49152 -> prompt_eval_count=24578`,
`num_ctx=65536 -> 32770`, each exactly `num_ctx/2 + 2`.

The proxy defends in depth:

* **Compensate** - it injects `derived_num_ctx * num_parallel`
  (`PROXY_OLLAMA_NUM_PARALLEL`, or per-backend `num_parallel`), so each slot still
  delivers the intended per-request window. Note the VRAM cost: total KV cache
  scales with `num_ctx * num_parallel`, so a >1-slot backend that keeps the full
  window per request needs proportionally more VRAM - which is why the *real* fix
  is pinning the backend to one slot.
* **Fail loud** - after every ollama call it compares the backend's
  `prompt_eval_count` against both the sent prompt size and the target window
  (`app/analysis.detect_context_truncation`). A materially short delivery marks the
  result (`finish_reason=length`), increments `llm_context_truncated_total`, and
  logs `dispatch.context_truncated`; `PROXY_FAIL_ON_CONTEXT_TRUNCATION` makes it a
  hard 502. This catches a misconfigured `num_parallel` - the compensation being
  wrong - instead of reporting a silent short read as success.

The deployment half - pinning `OLLAMA_NUM_PARALLEL=1` on the proxy's ollama
backends so a slot gets the whole window - belongs in the ansible ollama role, not
this repo.

## Validation

A response is *usable* when it is non-empty, any emitted tool call has parseable
arguments, and it is not degenerate repetition. Every check keys off
**structurally** broken output; none of them judge the meaning of the text. Two
deliberate refinements, both surfaced by live testing against the tower:

* a legitimately short word answer (`OK`, `42`, `no`) is **not** truncation
  garbage - only a 1-3 char *non-word* reply (a stray symbol) is.
* a reasoning model that emitted `thinking` but ran out of token budget before
  final content did real work - it is surfaced as a length-limited response, not
  rerolled into a 502.

### Removed: the self-verification claim check

An earlier check rejected first-person completion claims ("I have filed the
issue") when the response carried no tool calls, on the theory that the router
could kick the turn back rather than trust a hallucinated done-state. It was
removed. It inferred intent from a regex over English, so a **correct** turn
that merely narrated its work was rerolled through every retry and every backend
in the chain and then returned a 502. A validator that rejects correct output
costs more than the hallucination it was aimed at.

The benchmark harness keeps an equivalent-looking `missed_toolcall` rule
(`scripts/reliability_loop.py`). That one is sound because it is gated on
`expect_tool`: the harness knows out-of-band that the turn required a tool call,
which the proxy never does.

The prompt-budget guard and the delivered-context check now both use the shared
instrumentation wrapper. Prompt trimming emits a structured `request.prompt_trimmed`
event, increments `llm_truncation_avoided_total`, and adds a span event with the
trimmed token counts and drop count when tracing is active. Delivered-context
truncation keeps the existing `dispatch.context_truncated` warning and metric,
and records the same action through the wrapper so the log, metric, and span
stay aligned.

## Truncation proof

`scripts/truncation_proof.py` reproduces the leg-01 truncation test through the
proxy. It sends a ~55k-token prompt two ways and compares `prompt_eval_count`:

* direct to the tower's `/v1` with no `num_ctx` (what opencode and crush do),
  expected to cap at 32767, the silent left-truncation.
* through the proxy with the same real ollama tag (issue #32): the proxy derives
  a safe `num_ctx` from the model's real `context_length` and injects it, so the
  prompt is kept (about 48k or more).

Run `TOWER=<host> MODEL=qwen3-coder:30b uv run python scripts/truncation_proof.py`
with the proxy already running locally.
