# Insecure defaults and fail-open

Read the default, not the flag's name.

**Real when:**
- The unconfigured state is insecure: `REQUIRE_AUTH` defaults to `false`, `DEBUG` to `true`, CORS to `*`, TLS verify to off. CWE-1188.
- Errors fail open: an exception in the auth check returns "allowed", a policy timeout means "allow", a missing claim means "admin". CWE-636.
- Stack traces, SQL, env or config in error responses CWE-209; debug toolbars or consoles on in shipped config CWE-489.
- Default credentials ship: `admin/admin`, a default DB password used unless overridden. CWE-1392.
- World-readable or writable resources: `0o777`, `0o666`, public buckets, `public-read` ACLs. CWE-732.

**Ruled out when:**
- Unset crashes at startup (`os.environ["K"]`), or the default is secure.
- The default is only in a dev config the documented deployment doesn't load (read how config is chosen).

**Level:** auth off or fail-open by default in a service → Blocker. Debug details in errors → Medium.
