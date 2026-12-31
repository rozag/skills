# SSRF (CWE-918)

**Real when:**
- Server code fetches a URL whose host or scheme the attacker controls: webhooks, URL previews, image fetchers, import from URL, PDF renderers, OAuth discovery, `file://`, `gopher://`.
- The allowlist check and the fetch parse the URL differently, or the check runs before redirects or DNS resolution (rebinding): `http://allowed.example@169.254.169.254/` or a redirect gets through.
- The response returns to the attacker, the request carries the service's credentials, or it reaches cloud metadata or internal admin endpoints.

**Ruled out when:**
- Host and scheme are fixed, and the attacker's path or query reaches nothing new.
- The code runs in a browser or an operator's CLI.
- A resolved-IP check blocks private, loopback, link-local and metadata ranges on every hop, redirects included.

**Level:** metadata or internal services from an anonymous request → Blocker. Blind, limited reach → Medium.
