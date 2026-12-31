# Go logging

- **Leaks:** `slog.Info("msg", "user", u)`; `%v`, `%+v`; `zap.Any`, `zap.Reflect`; `fmt.Errorf("... %s", email)` puts the value into an error logged up the stack.
- **Control:** slog `HandlerOptions.ReplaceAttr` (every attribute of that handler); `LogValue()` (`slog.LogValuer`) returning safe fields; zap `zapcore.ObjectMarshaler`; `String()` covers `%v` and `%s`, not `%+v` on a struct without it, not `%#v`.
- **Grep:** `slog\.\(Info\|Debug\|Warn\|Error\)\|ReplaceAttr\|LogValue()\|zap\.\(Any\|Reflect\|String\)\|%+v\|%#v\|fmt\.Errorf`
