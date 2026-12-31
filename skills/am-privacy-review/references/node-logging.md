# Node logging

- **Leaks:** `console.log(user)`, `console.log(req.body)` to stdout and the log collector; in the browser to the console, often replay and tracker breadcrumbs. pino-http and express loggers log URL and headers. morgan `combined` logs remote address (IP), full URL with query, referrer and user agent.
- **Control:** pino `redact: { paths: [...], censor }` (exact paths: check every path the field can take, and wildcards); pino `serializers` for `req` and `res`; winston a custom `format` that drops keys; morgan a custom format without the `:url` query and `:remote-addr`.
- **Grep:** `console\.\(log\|info\|debug\|error\)\|pino(\|redact\|serializers\|winston\.createLogger\|format\.\|morgan(`
