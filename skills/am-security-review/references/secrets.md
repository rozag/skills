# Secrets and credentials

Anyone's credentials: passwords, session ids, tokens, API keys, OAuth secrets, private keys, the system's own secrets. Other personal data is for a privacy review.

**Real when:**
- A real-looking secret is committed: code, config, `.env`, fixtures, notebooks, Dockerfiles, CI files, test data with a live key. CWE-798.
- A fallback secret runs when config is missing: `os.environ.get("SECRET", "dev")`, `process.env.KEY || "changeme"`. CWE-1188 or CWE-1392.
- A credential goes to a log CWE-532, an error CWE-209, a URL CWE-598, a client bundle (`NEXT_PUBLIC_*`, `VITE_*` with a server key), analytics or a third party. Logging headers or whole requests counts (`Authorization`, cookies).
- A token stored in plain text where a hash would do (API keys, reset tokens), in a store a less-trusted party can read. CWE-312 or CWE-522.

**Ruled out when:**
- A placeholder (`<your-key>`, `xxx`, `changeme` in an example file the code never loads), a public key, a publishable client key.
- Read with `os.environ["KEY"]` or a check that fails at startup when unset.
- A redaction filter you read covers this field.

**Level:** a working credential exposed → Blocker. A fallback secret → Blocker if the documented deployment can miss the config, else Medium.
