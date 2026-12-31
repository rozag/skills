# Logging in other stacks

- **Rails:** `config.filter_parameters` filters log params by key substring; the new-app list changes by version, so read the file.
- **Phoenix:** `:filter_parameters` filters only `password` by default.
- **Java:** logback and log4j patterns; Lombok `@Data` `toString()`; control `@ToString.Exclude`.
- **Mobile:** Android `Log.d`, iOS `print` / `NSLog` reach device logs; `os_log` `%{private}` masks values in release builds.
