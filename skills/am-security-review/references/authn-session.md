# Authn and sessions

**Real when:**
- A new route lacks its siblings' auth decorator, middleware or dependency, and the router applies none globally. CWE-306.
- JWT: signature unchecked (`verify=False`, `options={"verify_signature": False}`) or `alg` from the token (`none`, HS/RS confusion) CWE-347; `exp`, `aud` or `iss` unchecked where the code relies on them CWE-287.
- A secret checked over the network with `==`, where the attacker can measure many tries. CWE-208.
- Password reset token guessable, never expires, reusable or not bound to the account; or the link host comes from the `Host` header. CWE-640.
- Session id not rotated on login CWE-384; logout leaves the server session alive CWE-613; session created before MFA completes CWE-287.
- OAuth: `state` unchecked, `redirect_uri` matched by prefix, or account linked by an unverified email. CWE-287.
- Passwords stored with a fast hash (MD5, SHA-1, SHA-256 without a KDF) or no salt. CWE-916.

**Ruled out when:**
- A global middleware or router dependency covers the route (read it and its exclusion list).
- A public-by-design endpoint (health check, login) returning nothing protected.
- A library you read verifies the token signature by default.

**Level:** auth bypass or a forged token → Blocker. Fixation or a missing `exp` check → Medium.
