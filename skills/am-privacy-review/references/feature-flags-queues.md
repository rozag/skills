# Feature flags and job queues

## Flags: LaunchDarkly, Statsig, Unleash, Split, Optimizely, GrowthBook

- **Leaks:** `LDContext` / `user` with `email`, `name`, custom attributes; `StatsigUser` with `email`, `ip`, `custom`. They show in the vendor's user dashboard and event exports; client-side SDKs send them from the browser.
- **Control:** only the key and the attributes flag rules use; LaunchDarkly `privateAttributes` / `allAttributesPrivate` keep them out of events; Statsig `privateAttributes` are evaluated, not logged. Check option names for the pinned version.
- **Grep:** `LDContext\|ldClient\|launchdarkly\|privateAttributes\|allAttributesPrivate\|StatsigUser\|statsig\|unleash\|splitio\|optimizely\|growthbook`

## Queues: Celery, RQ, Sidekiq, BullMQ

- **Leaks:** args go to the broker (Redis, RabbitMQ, SQS) and often a result backend; dashboards (Flower, Sidekiq Web, Bull Board); worker logs and failure events (Celery and Sidekiq can include args; check the pinned version and log level); retry and dead sets; trackers that attach args. A whole `user` dict copies every field to all of these.
- **Control:** pass ids, load the record in the job; Celery `argsrepr` / `kwargsrepr`; Sidekiq error handlers that drop args; BullMQ `removeOnComplete` / `removeOnFail`.
- **Grep:** `\.delay(\|apply_async\|send_task\|argsrepr\|kwargsrepr\|perform_async\|perform_later\|enqueue(\|queue\.add(\|new Queue(\|removeOnFail`
