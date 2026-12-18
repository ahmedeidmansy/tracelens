# TraceLens

[Open TraceLens](https://ahmedeidmansy.github.io/tracelens/)

TraceLens opens recorded AI agent runs in your browser. Inspect timing, failed spans, token counts and estimated model cost, then scan the trace and preview or download a redacted JSON copy. Files are read locally, not uploaded or stored by the app. There are no external dependencies or analytics.

## Open a trace

1. Choose an OpenTelemetry OTLP `.json` / `.jsonl` export or a TraceLens `.json` file from your device. If the OpenTelemetry file contains multiple trace IDs, select one to inspect in the waterfall. Select a span to see its details.
2. Select **Scan run** to count potential matches across text values and field names, including nested fields. For OpenTelemetry, the scan and download cover the entire imported file, not just the selected trace.
3. Select **Redact & preview**, then download the redacted JSON or JSON Lines file. Review the entire downloaded file before sharing, especially if the on-screen preview is an excerpt. The original file is unchanged.

To use the app offline, download or clone this repository and open `index.html` in your browser. No build step is needed.

## Try the demo

Select **Try interactive demo** on the first page (or **Demo** in the header) to explore a clearly labelled fictional run. It supports the same span inspection, privacy scan, and redacted download as the real workspace. The two tabs keep their own state.

## Import OpenTelemetry traces

Use the [`file` exporter in OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/fileexporter/README.md) to write **uncompressed OTLP JSON Lines**, the exporter's default. This example accepts OTLP/HTTP locally and writes one JSON object per line:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
exporters:
  file:
    path: ./traces.jsonl
    format: json
service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [file]
```

1. Save this as `collector.yaml` and run `otelcol-contrib --config=collector.yaml`. If you already run a Collector, add `file` to its existing traces pipeline instead, leaving existing exporters in place. Do not set `compression` or `encoding` on this exporter.
2. Point your instrumented app at that Collector using OTLP/HTTP. For SDKs that support OTLP exporter environment variables, use `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces` and `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf`. The wire protocol in this example is separate from the JSON file format. Run the app, then let the Collector flush or stop it cleanly.
3. Open `traces.jsonl` in TraceLens. You can also open a saved single [OTLP/HTTP JSON](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding) request body containing `resourceSpans` as a `.json` file. Use a recent Collector that exports hex trace/span IDs. Compressed exports, binary Protobuf files and live streams are not supported.

TraceLens groups spans by trace ID, uses `service.name` when present, and shows OTLP error status. OpenTelemetry GenAI usage and model attributes are used when present; otherwise tokens may show as not recorded and cost may be unavailable. The redacted download preserves the original JSON or JSON Lines structure and structural fields such as trace IDs and timestamps. These identifiers may still be sensitive: check them before sharing.

## TraceLens recorded-run format

Both formats have a 5 MiB and 5,000-span limit. The original TraceLens JSON format is still supported:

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
