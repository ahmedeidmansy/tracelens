# TraceLens

[Open TraceLens](https://ahmedeidmansy.github.io/tracelens/)

TraceLens opens recorded AI agent runs in your browser. Inspect timing, failed spans, token counts and estimated model cost, then scan the trace and preview or download a redacted JSON copy. Files are read locally, not uploaded or stored by the app. There are no external dependencies or analytics.

## Open a trace

1. Choose a JSON file from your device. The waterfall shows when each step ran; select a step to see its details.
2. Select **Scan run** to count potential matches across text values and field names, including nested fields.
3. Select **Redact & preview**, then **Download redacted JSON**. Review the entire downloaded file before sharing, especially if the on-screen preview is an excerpt. The original file is unchanged.

To use the app offline, download or clone this repository and open `index.html` in your browser. No build step is needed.

## Try the demo

Select **Demo** to explore a clearly labelled fictional run. It supports the same span inspection, privacy scan, and redacted download as the real workspace. The two tabs keep their own state.

## Input format

TraceLens accepts its own recorded-run JSON format, up to 5 MiB and 5,000 spans. Raw OpenTelemetry exports and live streams are not supported.

| Location | Field | Type and meaning |
| --- | --- | --- |
| Run | `spans` | Required nonempty array of span objects |
| Run | `trace_id`, `service` | Optional strings |
| Span | `name` | Required nonblank string |
| Span | `start_ms`, `duration_ms` | Required finite numbers, in milliseconds relative to run start |
| Span | `span_id`, `parent` | Optional identifiers; `parent` may also be `null` |
| Span | `kind` | Optional `agent`, `llm`, `retrieval`, `tool` or `evaluation` |
| Span | `status`, `error` | Optional strings; `status: error` marks a failed span |
| Span | `model`, `tokens_in`, `tokens_out` | Optional model string and numeric token counts |
| Span | `attributes` | Optional object with inputs, outputs or other recorded details |

The app limits JSON nesting and value count, and bounds the values shown in the inspector. Store large numeric identifiers as strings to avoid loss of precision. Additional imported fields are retained in the redacted copy unless their names or text values match a redaction pattern.

## What to check before sharing

The scanner looks for common API key and token formats, email addresses, Luhn-valid card numbers, possible UK NHS numbers, phone numbers and IPv4 addresses in text. It replaces matches with `[REDACTED:type]`. It can miss sensitive information, including names, addresses, unfamiliar token formats and identifiers stored as numbers. A scan with no matches is not a privacy guarantee.

Cost is an estimate in USD using a small set of reference rates from [OpenAI](https://developers.openai.com/api/docs/models/gpt-4o-mini) and [Anthropic](https://www.anthropic.com/news/claude-sonnet-4-5). Unpriced spans are flagged rather than valued at zero; cache, batch, tool and other fees are not included.
