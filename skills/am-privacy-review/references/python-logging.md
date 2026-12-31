# Python logging

## `logging`

- **Leaks:** f-strings or `%` args; `logger.info(user)` via `__repr__`; `logger.exception` with the value in the message; `extra={...}` rendered by a JSON formatter; request or body logging middleware. Django error emails to `ADMINS` carry request data. Uvicorn and Gunicorn access logs write the path with the query string.
- **Control:** a `logging.Filter` that rewrites `record.msg`, `record.args` or extra fields. **A filter on a logger runs only for records logged on that logger, not for records propagated from child loggers. A filter on a handler runs for every record the handler emits.** Check which one the change's logger reaches. A custom `Formatter` works if every handler uses it. Django: `sensitive_variables`, `sensitive_post_parameters`.
- **Grep:** `logging\.getLogger\|addFilter\|Filter)\|dictConfig\|LOGGING =\|extra=\|logger\.\(info\|debug\|warning\|error\|exception\)`

## structlog

- **Leaks:** `log.info("event", email=...)`; `bind()` / `bind_contextvars()` put the field on every later line in that context.
- **Control:** a processor that drops or masks keys, **before** the renderer in `processors`, on the logger in use.
- **Grep:** `structlog\.configure\|processors=\|bind_contextvars\|\.bind(`

## loguru

- **Leaks:** `logger.add(..., diagnose=True)` shows variable values in tracebacks (check the pinned default; loguru's docs warn against it in production); `logger.info("{}", user)` formats the whole object.
- **Control:** `diagnose=False` on production sinks; `filter=` or `logger.patch()` that rewrites the record.
- **Grep:** `logger\.add\|diagnose\|backtrace\|logger\.patch`
