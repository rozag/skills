# Crypto and randomness

**Real when:**
- Tokens, ids, reset codes, nonces or keys from `random`, `Math.random`, `rand()`, `math/rand` or time seeds. CWE-338.
- ECB, a static or reused IV or nonce CWE-329, CBC with no MAC where integrity matters CWE-353, a password used as a key with no KDF CWE-327.
- MD5 or SHA-1 for passwords, signatures or integrity against an attacker. CWE-327.
- TLS checks off: `verify=False`, `rejectUnauthorized: false`, `InsecureSkipVerify: true`, a trust-all `TrustManager`, hostname checks off. CWE-295.
- A crypto error falls back to plain text or to "valid".
- A MAC or signature compared with `==` on attacker values over the network. CWE-208.

**Ruled out when:**
- No security role: checksums, cache keys, ETags, sampling, UI shuffles, test data.
- `verify=False` in a test, or in an operator tool talking only to a host the operator names.

**Level:** TLS checks off in a service, guessable tokens → Blocker. Weak primitive with a narrow gain → Medium or Optional.
