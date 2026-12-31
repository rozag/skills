# Exception trackers

## Sentry

- **Leaks:** `setUser({ email, ip_address, username })`, `setContext`, `setExtra`, `setTag`, breadcrumbs (console, fetch and XHR ones record messages and URLs), `captureException` on an error whose message holds the value. Default PII on adds IP, cookies, the framework user and request headers. **Python SDK with `send_default_pii` off** still attaches each frame's local variables (`include_local_variables` on by default) and framework request bodies (`max_request_body_size`). So a personal field in a local variable or form body reaches Sentry on any captured exception, unless a scrubber drops it.
- **Control:** `sendDefaultPii` / `send_default_pii` off; `beforeSend` / `before_send`, `beforeBreadcrumb` / `before_breadcrumb`; `event_scrubber` with a denylist (the default targets credential-like keys); `include_local_variables=False`; `max_request_body_size="never"`; Replay `maskAllText`, `maskAllInputs`, `blockAllMedia`.
- **Grep:** `Sentry\.init\|sentry_sdk\.init\|sendDefaultPii\|send_default_pii\|beforeSend\|before_send\|setUser\|set_user\|setContext\|setExtra\|include_local_variables\|event_scrubber\|replayIntegration`

## Bugsnag, Rollbar, Honeybadger, New Relic

- **Leaks:** user objects (`setUser`, `person`), metadata tabs, request params and bodies from framework plugins.
- **Control:** Bugsnag `redactedKeys`, `onError`; Rollbar `scrubFields`, `captureIp: false`; Honeybadger `filter_keys`; New Relic attribute excludes. The list must name the field, not only credential keys.
- **Grep:** `Bugsnag\.\(start\|notify\)\|redactedKeys\|Rollbar\|scrubFields\|captureIp\|Honeybadger\|filter_keys\|newrelic`
