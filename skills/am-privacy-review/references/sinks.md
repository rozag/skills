# Sinks and their controls

Common sinks by ecosystem. For each: how personal data leaks, which setting or API is the control, and what to grep. Read the section for a library the change uses.

SDK defaults change between versions. A default counts as a control only with the lockfile line that pins the version, and only after you check it in the installed source or shipped docs. From memory → PLAUSIBLE.

## Logging

### Python `logging`

- **Leaks:** f-strings or `%` args with personal fields; `logger.info(user)` through `__repr__`; `logger.exception` with a message that holds the value; `extra={...}` with personal fields rendered by a JSON formatter; request or body logging middleware.
- **Control:** a `logging.Filter` that rewrites `record.msg`, `record.args` or extra fields. **A filter on a logger runs only for records logged on that logger, not for records that propagate from child loggers. A filter on a handler runs for every record the handler emits.** Check which one the change's logger reaches. A custom `Formatter` also works if every handler uses it.
- **Also:** Django sends error emails with request data to `ADMINS`; `sensitive_variables` and `sensitive_post_parameters` hide values there. Uvicorn and Gunicorn access logs write the full path with the query string.
- **Grep:** `logging\.getLogger\|addFilter\|Filter)\|dictConfig\|LOGGING =\|extra=\|logger\.\(info\|debug\|warning\|error\|exception\)`

### structlog

- **Leaks:** `log.info("event", email=...)`; `bind()` or `bind_contextvars()` put a field on **every later line** in that context.
- **Control:** a processor that drops or masks keys. It must come **before** the renderer in the `processors` list, and the logger in use must be configured with that list.
- **Grep:** `structlog\.configure\|processors=\|bind_contextvars\|\.bind(`

### loguru

- **Leaks:** `logger.add(..., diagnose=True)` shows variable values in tracebacks. Check the default for the pinned version; loguru's own docs warn against it in production. `logger.info("{}", user)` formats the whole object.
- **Control:** `diagnose=False` on production sinks; a `filter=` or `logger.patch()` that rewrites the record.
- **Grep:** `logger\.add\|diagnose\|backtrace\|logger\.patch`

### Node: `console`, pino, winston, morgan

- **Leaks:** `console.log(user)` or `console.log(req.body)` goes to stdout and then to the log collector. In the browser it reaches the console and, often, session replay and tracker breadcrumbs. pino-http and express loggers log the request with URL and headers. morgan's `combined` format logs the remote address (IP), the full URL with query string, the referrer and the user agent.
- **Control:** pino `redact: { paths: [...], censor }` (paths are exact; check every path the field can take, and wildcards); pino `serializers` for `req` and `res`; winston a custom `format` that drops keys (winston has no built-in redaction); morgan a custom format or token without `:url` query and `:remote-addr`.
- **Grep:** `console\.\(log\|info\|debug\|error\)\|pino(\|redact\|serializers\|winston\.createLogger\|format\.\|morgan(`

### Go: `log/slog`, zap, `fmt`

- **Leaks:** `slog.Info("msg", "user", u)` logs the struct; `%v` and `%+v` print every field; `zap.Any` and `zap.Reflect` log the whole value; `fmt.Errorf("... %s", email)` puts the value into an error that gets logged up the stack.
- **Control:** slog `HandlerOptions.ReplaceAttr` (runs on every attribute of that handler); a `LogValue()` method on the type (`slog.LogValuer`) that returns only safe fields; zap `zapcore.ObjectMarshaler` on the type; a `String()` method for `%v` and `%s` (not `%+v` on a struct without it, and not `%#v`).
- **Grep:** `slog\.\(Info\|Debug\|Warn\|Error\)\|ReplaceAttr\|LogValue()\|zap\.\(Any\|Reflect\|String\)\|%+v\|%#v\|fmt\.Errorf`

### Other stacks, briefly

- **Rails:** `config.filter_parameters` filters request params in logs (by key substring). The new-app list changes by version; read the file.
- **Phoenix:** `:filter_parameters` (default filters `password` only).
- **Java:** logback and log4j patterns; `toString()` from Lombok `@Data` prints every field; `@ToString.Exclude` is the control.
- **Mobile:** Android `Log.d` and iOS `print` / `NSLog` reach device logs; `os_log` with `%{private}` masks values in release builds.

## Exception trackers

### Sentry

- **Leaks:** `setUser({ email, ip_address, username })`, `setContext`, `setExtra`, `setTag`, breadcrumbs (console, fetch and XHR breadcrumbs record messages and URLs), `captureException` on an error whose message holds the value. With default PII sending on, the SDK adds the IP address, cookies, the user from the framework integration and request headers. **The Python SDK does two things even with `send_default_pii` off:** it attaches the local variables of each stack frame (`include_local_variables` is on by default), and it attaches request bodies from framework integrations (size set by `max_request_body_size`). So a personal field in a local variable or a form body reaches Sentry on any captured exception, unless a scrubber drops it.
- **Control:** `sendDefaultPii` (JS) or `send_default_pii` (Python) off; `beforeSend` / `before_send` and `beforeBreadcrumb` / `before_breadcrumb` hooks that drop fields; the Python `event_scrubber` with a denylist (the default list targets credential-like keys, not most personal fields); `include_local_variables=False`; `max_request_body_size="never"`; Session Replay `maskAllText`, `maskAllInputs`, `blockAllMedia`. Server-side data scrubbing lives in the project settings and is not visible in code.
- **Grep:** `Sentry\.init\|sentry_sdk\.init\|sendDefaultPii\|send_default_pii\|beforeSend\|before_send\|setUser\|set_user\|setContext\|setExtra\|include_local_variables\|event_scrubber\|replayIntegration`

### Bugsnag, Rollbar, Honeybadger, New Relic errors

- **Leaks:** user objects (`setUser`, `person`), metadata tabs, request params and bodies attached by framework plugins.
- **Control:** Bugsnag `redactedKeys` and `onError` callbacks; Rollbar `scrubFields` and `captureIp: false`; Honeybadger `filter_keys`; New Relic attribute exclude lists. Check that the list holds the field's name, not only credential keys.
- **Grep:** `Bugsnag\.\(start\|notify\)\|redactedKeys\|Rollbar\|scrubFields\|captureIp\|Honeybadger\|filter_keys\|newrelic`

## Traces and metrics

### OpenTelemetry

- **Leaks:** `span.set_attribute("user.email", ...)` or `setAttribute`; span names built from personal data; events with payloads. HTTP auto-instrumentation records the full URL (`url.full`, older `http.url`), query string included. DB instrumentation can record query text; check whether the instrumentation sanitizes literals. **Baggage** is sent in headers to every downstream service, third parties included. GenAI instrumentation records prompts and completions only when message content capture is turned on (for example `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`).
- **Control:** set only ids on spans; a span processor that drops attributes; Collector processors (`attributes`, `redaction`, `transform`) in a Collector config, if the repo holds it and the service exports through that Collector; instrumentation options that strip query strings or capture fewer headers.
- **Grep:** `set_attribute\|setAttribute\|SetAttributes\|add_event\|baggage\|propagation\|OTEL_\|otelcol\|processors:`

### Datadog

- **Leaks:** APM span tags (`span.set_tag`, `tracer.setTag`), user tags (`set_user` with email or name), header tags (`DD_TRACE_HEADER_TAGS`), resource names that hold path ids or emails; RUM `setUser`, `addAction` context, RUM session replay; log attributes.
- **Control:** tag only ids; query obfuscation settings; RUM `defaultPrivacyLevel` (check the default for the pinned SDK version) and `beforeSend`; `allowedTracingUrls` scope. The Sensitive Data Scanner is a dashboard setting.
- **Grep:** `ddtrace\|dd-trace\|set_tag\|setTag\|set_user\|DD_TRACE_HEADER_TAGS\|datadogRum\|defaultPrivacyLevel`

### Metrics (Prometheus, StatsD, any metrics SDK)

- **Leaks:** a label or tag holding an email, user name, IP or full URL. Metric stores keep labels a long time and show them on shared dashboards.
- **Control:** labels from a fixed small set (route template, status class, plan); never per-user values.
- **Grep:** `labels(\|\.labels\|Counter(\|Histogram(\|tags=\|statsd\.\|metrics\.`

## Analytics and session replay

### Segment, RudderStack

- **Leaks:** `identify(userId, { email, name, phone })` traits; `track` properties with personal fields; `page()` sends the full URL with query string, the referrer and the page title. Segment forwards every event to all connected destinations, ad platforms included.
- **Control:** pick fields in the call; strip query strings before `page()`; a source middleware (`addSourceMiddleware`) that drops fields. Tracking plans and destination filters are dashboard settings.
- **Grep:** `analytics\.\(identify\|track\|page\|group\|alias\)\|addSourceMiddleware\|rudderanalytics`

### PostHog

- **Leaks:** `identify` and `people.set` / `setPersonProperties` with personal fields; `capture` properties; autocapture records element text and `$current_url`; session recording.
- **Control:** `mask_all_text`, `mask_all_element_attributes`, `property_denylist`, `sanitize_properties`, `session_recording.maskAllInputs`, `ph-no-capture` class on elements; `autocapture: false`.
- **Grep:** `posthog\.\(init\|identify\|capture\)\|setPersonProperties\|people\.set\|sanitize_properties\|property_denylist\|mask_all\|ph-no-capture`

### Mixpanel, Amplitude

- **Leaks:** `identify` plus `people.set` (Mixpanel) or `Identify().set` (Amplitude) with personal fields; event properties; autocaptured page URLs; IP-based geolocation.
- **Control:** pick fields; Mixpanel `ip: false` in `init`; Amplitude `trackingOptions` (turn off `ipAddress` and others) and autocapture options. Check defaults for the pinned version.
- **Grep:** `mixpanel\.\(init\|identify\|track\|people\)\|amplitude\.\(init\|track\|identify\|setUserId\)\|trackingOptions`

### Google Analytics (gtag, GA4, Tag Manager)

- **Leaks:** page views send the full page URL (`page_location`), the referrer and the title, so a query string with an email or a name in the title goes to Google. `dataLayer.push` with personal fields; `user_id` set to an email.
- **Control:** strip personal data from URLs before the page view (`page_location` override); push only ids; tags in a container managed outside the repo are not visible.
- **Grep:** `gtag(\|dataLayer\.push\|page_location\|user_id\|googletagmanager`

### Session replay: LogRocket, FullStory, Hotjar, Microsoft Clarity

- **Leaks:** recordings of the screen: input values, page text, and (LogRocket) network request and response bodies. `identify` with name and email. A replay of an account page shows every personal field on it to everyone with dashboard access.
- **Control:** LogRocket `dom.inputSanitizer`, `dom.textSanitizer`, `network.requestSanitizer` and `responseSanitizer`, `data-private` attribute; FullStory `fs-exclude` and `fs-mask` classes (private-by-default mode is a dashboard setting); Hotjar `data-hj-suppress`; Clarity `data-clarity-mask`. Check that new pages and fields with personal data carry the attribute.
- **Grep:** `LogRocket\.\(init\|identify\)\|inputSanitizer\|requestSanitizer\|data-private\|FS(\|FS\.identify\|fs-exclude\|fs-mask\|hotjar\|data-hj-suppress\|clarity\|data-clarity-mask`

## Feature flags and experiments

### LaunchDarkly, Statsig, Unleash, Split, Optimizely, GrowthBook

- **Leaks:** the user context or user object passed to evaluate a flag (`LDContext` / `user` with `email`, `name`, custom attributes; Statsig `StatsigUser` with `email`, `ip`, `custom`). The SDK sends it to the vendor, and it shows in the vendor's dashboard of users and in event exports. Client-side SDKs send it from the browser.
- **Control:** pass only the key and the attributes the flag rules use; LaunchDarkly `privateAttributes` (or `allAttributesPrivate`) keeps attributes out of events; Statsig `privateAttributes` is used for evaluation and not logged. Check the option name for the pinned version.
- **Grep:** `LDContext\|ldClient\|launchdarkly\|privateAttributes\|allAttributesPrivate\|StatsigUser\|statsig\|unleash\|splitio\|optimizely\|growthbook`

## Job queues

### Celery, RQ, Sidekiq, BullMQ, and others

- **Leaks:** job arguments are serialized into the broker (Redis, RabbitMQ, SQS) and often into a result backend. They show in dashboards (Flower, Sidekiq Web, Bull Board), in worker logs and failure events (Celery and Sidekiq can include job args there; check the pinned version and log level), in retry and dead sets, and in error trackers that attach job args. A whole `user` dict as an argument copies every field to all of these.
- **Control:** pass ids and load the record inside the job; Celery `argsrepr` / `kwargsrepr` hide args in logs and events; Sidekiq error handlers that drop args; BullMQ jobs with ids only, and `removeOnComplete` / `removeOnFail`.
- **Grep:** `\.delay(\|apply_async\|send_task\|argsrepr\|kwargsrepr\|perform_async\|perform_later\|enqueue(\|queue\.add(\|new Queue(\|removeOnFail`

## LLM providers

### OpenAI, Anthropic, Google, Mistral and others; frameworks on top

- **Leaks:** personal or sensitive fields in `messages`, system prompts, tool results or retrieved documents sent to the provider; files uploaded for retrieval, batch jobs or fine-tuning; embeddings of personal text stored in a hosted vector store. Some APIs store requests by default (for example OpenAI's Responses API keeps responses unless `store=false`; check the pinned SDK and API docs). `user` or `metadata.user_id` fields set to an email instead of an opaque id. Tracing tools (LangSmith, Langfuse, Helicone, provider dashboards) store full prompts and completions. Local logging of prompts and completions is a log sink too.
- **Control:** send only the fields the task needs; replace names and contact details with placeholders before the call; opaque ids in `user` and `metadata`; `store=false` where the API stores by default; tracing off or masked (`LANGCHAIN_TRACING_V2`, Langfuse `mask`); a recorded decision for sensitive data. A zero-retention agreement is a contract, not code: it can make a flow INTENDED, never REFUTED.
- **Grep:** `openai\|anthropic\|messages\.create\|chat\.completions\|responses\.create\|embeddings\|generate_content\|mistral\|langchain\|LANGCHAIN_TRACING\|langsmith\|langfuse\|helicone\|store=\|metadata=`

## Email, SMS and push

### SendGrid, Mailgun, Postmark, Amazon SES, Resend; Twilio, Vonage; FCM, APNs

- **Leaks:** wrong recipient (address taken from the wrong user, a stale variable in a loop, a list in `To` or `Cc` instead of separate sends or `Bcc`); personal or sensitive data in the subject, SMS text or push text, which shows on lock screens and stays in provider logs; template data with more fields than the message shows (providers store it); click tracking rewrites links, so personal data in a link passes through the provider.
- **Control:** recipient taken from the record the message is about; one send per recipient or `Bcc`; minimal subject and push text ("You have a new message"); pick template fields; click tracking off for links with personal data, or no personal data in links.
- **Grep:** `send_mail\|EmailMessage\|sendgrid\|mailgun\|postmark\|ses\.send\|SendEmail\|resend\|twilio\|messages\.create\|vonage\|fcm\|apns\|notification\|to=\|cc=\|bcc=`

## Web responses, URLs and client storage

- **Serializers:** DRF `fields = '__all__'`; FastAPI without `response_model` returns the whole object; Pydantic `model_dump()` dumps every field; Rails `to_json` and `as_json` dump every column; Prisma returns every scalar field without `select` or `omit`; Mongoose returns every field without `select: false` or a `toJSON` transform; Go structs without `json:"-"`; GraphQL types that expose a field with no per-field check. Control: an explicit field list for this route.
- **Error responses:** FastAPI's default 422 handler with Pydantic v2 echoes the submitted `input` value; Express's default handler shows the stack outside production; Django `DEBUG=True` pages show settings and request data. Control: a custom handler that returns a generic message.
- **Server-rendered props:** Next.js `getServerSideProps` and `getStaticProps` props go into `__NEXT_DATA__` in the HTML; props passed to React client components are serialized into the page. Control: pass only fields the page shows.
- **URLs and Referer:** query strings land in access logs, proxy and CDN logs, browser history and analytics page views. Modern browsers default to `strict-origin-when-cross-origin`, which sends only the origin cross-site; a `Referrer-Policy` of `unsafe-url` or `no-referrer-when-downgrade` sends the full URL to third parties. Control: POST bodies or opaque tokens instead of personal data in URLs.
- **Caches:** `Cache-Control: public` or a CDN cache key without the user on a personalized response serves one user's data to another. Control: `private` or `no-store`, a cache key with the user, `Vary` on the right header.
- **Client storage:** `localStorage`, `sessionStorage`, IndexedDB and cookies without `HttpOnly` are readable by every script on the origin, third-party scripts included, and stay after logout on shared devices. Android `SharedPreferences` and iOS `UserDefaults` are plain files. Control: keep personal data server-side, or clear it on logout; encrypted stores on mobile.
- **Grep:** `fields = '__all__'\|response_model\|model_dump\|to_json\|as_json\|select:\|omit:\|json:"-"\|getServerSideProps\|__NEXT_DATA__\|Referrer-Policy\|Cache-Control\|localStorage\|sessionStorage\|indexedDB\|document\.cookie\|SharedPreferences\|UserDefaults`

## Third-party APIs and webhooks

- **Leaks:** a whole object serialized into a request body (`json=user.dict()`, `JSON.stringify(user)`) where the vendor needs two fields; personal data in the URL of an outbound call (it lands in the vendor's access logs); webhooks that send a full record to a URL a customer or admin configured, including data about other people in that record; retries and dead-letter queues that keep the full payload; HTTP client debug logging (`http.client` debuglevel, `DEBUG=axios`, `httputil.DumpRequest`) that writes bodies to logs.
- **Control:** a payload built from named fields; a per-vendor mapping function; webhook payloads that carry ids and let the receiver fetch details with its own access; client logging off in production.
- **Grep:** `requests\.\(post\|put\|get\)\|httpx\.\|fetch(\|axios\.\|http\.NewRequest\|json=\|data=\|JSON\.stringify\|webhook\|DumpRequest\|debuglevel`

## Exports, temp files and buckets

- **Leaks:** CSV or JSON exports with more columns than the requester needs, or rows about people outside the requester's scope; files written to a shared temp dir and not removed; export files in a bucket with public read or a long-lived public link; uploads served from a public path; crash dumps and core files.
- **Control:** a column list per export; a scope filter on the query; private buckets with short-lived signed URLs; `tempfile` with automatic removal; cleanup in a `finally` block.
- **Grep:** `to_csv\|csv\.writer\|DictWriter\|export\|NamedTemporaryFile\|mkstemp\|os\.CreateTemp\|/tmp/\|public-read\|ACL\|signed_url\|presign\|expires`

## Committed data

- **Leaks:** fixtures, seeds, snapshots, recorded HTTP cassettes (VCR, Polly, nock recordings), notebooks with outputs, SQL dumps and example configs that hold real people's data. Cassettes often hold real API responses with real customer records.
- **Fake data looks like:** reserved example domains and test top-level domains (RFC 2606); reserved fictional phone ranges; placeholder names; Faker or factory output; obviously sequential values. Recognize it; don't quote it in the report.
- **Real data looks like:** real email providers and company domains, varied realistic names, valid-format national ids or card numbers that pass a checksum, many rows with production-like spread, file names like `prod_dump` or `export_2024`.
- **Control:** generated fake data; cassette filters (`filter_headers`, `before_record_response`) that scrub fields; `.gitignore` for dumps.
- **Grep:** `fixtures\|seeds\|cassettes\|\.yaml\|\.json\|\.sql\|\.csv\|\.ipynb\|before_record\|filter_headers` over the changed files, then read them.
