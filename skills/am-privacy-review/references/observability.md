# Traces and metrics

## OpenTelemetry

- **Leaks:** `span.set_attribute("user.email", ...)`; span names from personal data; event payloads; HTTP auto-instrumentation's `url.full` (older `http.url`) with query; DB query text (check literal sanitizing); baggage headers, third parties included. GenAI instrumentation records prompts only with content capture on (e.g. `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`).
- **Control:** ids only on spans; a span processor that drops attributes; Collector `attributes`, `redaction`, `transform` processors, if that config is in the repo and the service exports through it; options that strip query strings or capture fewer headers.
- **Grep:** `set_attribute\|setAttribute\|SetAttributes\|add_event\|baggage\|propagation\|OTEL_\|otelcol\|processors:`

## Datadog

- **Leaks:** `span.set_tag`, `tracer.setTag`, `set_user` with email or name, `DD_TRACE_HEADER_TAGS`, resource names with path ids or emails; RUM `setUser`, `addAction` context, session replay; log attributes.
- **Control:** tag only ids; query obfuscation; RUM `defaultPrivacyLevel` (check the pinned default), `beforeSend`; `allowedTracingUrls`. The Sensitive Data Scanner is a dashboard setting.
- **Grep:** `ddtrace\|dd-trace\|set_tag\|setTag\|set_user\|DD_TRACE_HEADER_TAGS\|datadogRum\|defaultPrivacyLevel`

## Metrics (Prometheus, StatsD)

- **Leaks:** labels with an email, user name, IP or full URL; stores keep them long and show them on shared dashboards.
- **Control:** labels from a fixed small set (route template, status class, plan), never per-user values.
- **Grep:** `labels(\|\.labels\|Counter(\|Histogram(\|tags=\|statsd\.\|metrics\.`
