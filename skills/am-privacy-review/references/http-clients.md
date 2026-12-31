# Third-party APIs and webhooks

- **Leaks:** `json=user.dict()`, `JSON.stringify(user)` where the vendor needs two fields; personal data in an outbound URL (vendor access logs); webhooks sending a full record, with other people's data, to a URL a customer or admin configured; retries and dead-letter queues keeping the payload; client debug logging (`http.client` debuglevel, `DEBUG=axios`, `httputil.DumpRequest`).
- **Control:** a payload of named fields; a per-vendor mapping function; webhook payloads with ids that the receiver resolves with its own access; client logging off in production.
- **Grep:** `requests\.\(post\|put\|get\)\|httpx\.\|fetch(\|axios\.\|http\.NewRequest\|json=\|data=\|JSON\.stringify\|webhook\|DumpRequest\|debuglevel`
