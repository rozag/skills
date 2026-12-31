# One-request DoS

**Real when:**
- A regex with nested or overlapping quantifiers (`(a+)+`, `(\w+\s?)*$`, `(.*,)*`) runs on attacker text in a backtracking engine (Python `re`, JS, Java, PCRE). Test it: a 30-character string in a five-line script. CWE-1333.
- A parser with no size, depth or count limit: XML entity expansion CWE-776, deep JSON on a recursive parser CWE-674, unbounded decompression CWE-409, image decoders with no pixel limit CWE-770.
- The blow-up comes after parsing: YAML aliases or XML entities expand a small document into a huge graph on `str()`, `json.dumps`, a recursive walk or re-serialising. A safe loader doesn't stop it. CWE-776.
- Input sets a loop bound, allocation size or recursion depth with no cap. CWE-770 or CWE-674.
- One malformed input kills the worker or process, not just the request.

**Ruled out when:**
- The engine doesn't backtrack (Go `regexp`, RE2, Rust `regex`), or length is capped before the regex at a size you tested.
- A framework or proxy body cap (read it) is below the size that hurts.
- The crash ends only that request.

**Level:** Blocker only when an anonymous (any-visitor) request takes down or hangs the shared service. Medium when it needs an account, hits only one worker, or the platform restarts it quickly.
