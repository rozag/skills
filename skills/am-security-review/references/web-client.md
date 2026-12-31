# Web: XSS, CSRF, CORS, open redirect

**Real when:**
- XSS: attacker text reaches HTML unencoded: `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `document.write`, `|safe`, `mark_safe`, `{% autoescape off %}`, `Markup()`, `html/template` bypass types, `javascript:` URLs in `href` or `src`. Stored is worse than reflected. CWE-79.
- CSRF: a state-changing cookie-auth route lacks its siblings' CSRF token or `SameSite`; or a `GET` changes state. CWE-352.
- CORS: any `Origin` reflected (or `*` with credentials, or `null`) **and** `Access-Control-Allow-Credentials: true` on private data. CWE-942.
- Open redirect from input with no allowlist, **only if** it carries a token or sits in a login flow (OAuth `redirect_uri`, a login `next` carrying a code). Alone, not a finding. CWE-601.

**Ruled out when:**
- Auto-escaped output (React `{x}`, Vue `{{ x }}`, Django and Jinja autoescape), or a sanitizer you read (DOMPurify, bleach) on that value.
- CSRF: header-token auth, or `SameSite=Lax`/`Strict` cookies for cross-site POSTs.
- CORS `*` on public, non-credentialed data.

**Level:** stored XSS on shared pages, credentialed CORS on private data → Blocker. Reflected XSS, CSRF on a minor action, open redirect with a token or in a login flow → Medium.
