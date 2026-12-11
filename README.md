# TraceLens

**Live site: https://ahmedeidmansy.github.io/tracelens/**

TraceLens is a private, fully offline inspector for recorded AI agent runs.
Open a recorded run (a JSON trace), see what the agent actually did step by
step, check what it cost, find where it failed, and verify what sensitive data
the run contains before you share it with anyone.

Everything runs in your browser. There is no server, no account, no analytics
and no network access: the page ships with a strict Content Security Policy
(`default-src 'none'; connect-src 'none'`), so a trace you open never leaves
your machine.

## What it does

- **Waterfall view** of every span in the run (agent, LLM, retrieval, tool,
  evaluation), with durations and error highlighting.
- **Run summary**: wall time, token totals per model, estimated model cost,
  failed-span count.
- **Span detail**: inputs, outputs, attributes, model and per-span cost.
- **Privacy scan**: one click scans the whole trace for API keys and tokens,
  email addresses, payment card numbers (Luhn-checked), UK NHS numbers, phone
  numbers and IP addresses, grouped by type.
- **Redacted export**: produces a redacted copy of the trace
  (`[REDACTED:type]` placeholders) to preview in the page and download as
  JSON for sharing. Automatic detection can miss things (names, addresses,
  free-text secrets), so review the export before sharing it.

## Use it

Open the [live site](https://ahmedeidmansy.github.io/tracelens/) and either:

- click **Load demo** to explore a synthetic support-agent run, or
- **import your own trace** as JSON (max 5 MB). Nothing is uploaded.

Or run it locally: clone this repo and open `index.html` in a browser. No
build step.

### Trace format

```json
{
  "trace_id": "tr_123",
  "service": "my-agent",
  "spans": [
    {
      "span_id": "s1",
      "parent": null,
      "name": "llm.draft_reply",
      "kind": "llm",
      "start_ms": 0,
      "duration_ms": 910,
      "status": "ok",
      "model": "gpt-4o-mini",
      "tokens_in": 412,
      "tokens_out": 38,
      "attributes": { "input": "...", "output": "..." }
    }
  ]
}
```

`kind` is one of `agent`, `llm`, `retrieval`, `tool`, `evaluation`. Imported
files are validated and strictly normalized before rendering: fixed kind
allowlist, clamped numbers, bounded string lengths and span counts, and all
values render through text-only DOM APIs (no HTML injection).

## Prototype scope

This is an early prototype: it opens recorded runs only (no live capture),
and the model price table is a small built-in demo table. The bundled demo
traces are entirely synthetic; all people, keys and identifiers in them are
invented.

The redaction/validation engine (`TraceLensRedact`) is plain JavaScript with
no dependencies and can also be loaded from Node for testing.