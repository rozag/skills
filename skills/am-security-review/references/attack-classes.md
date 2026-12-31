# Attack classes

Read the class that fits a hunk before you decide it. Each class says what makes a candidate real, what rules it out, the usual CWE ids and a level hint. The finding gate in `SKILL.md` still applies to every class: attacker, input, path with file:line at head, missing control, gain, change type.

The level hints assume the attacker is less trusted than the result. Move them with the rules in `SKILL.md` step 6.

## Injection

Sinks: SQL, NoSQL queries, shell commands, process arguments, server-side templates, LDAP filters, XPath, GraphQL built as strings, header values.

**Real when:**
- Attacker input is concatenated, formatted or interpolated into the query or command text: `f"... {x}"`, `` `... ${x}` ``, `"..." + x`, `%` formatting, `.format()`.
- An ORM escape hatch gets a built string: `.raw()`, `.extra()`, `RawSQL`, `text(f"...")`, `$where`, `knex.raw`, `Sequelize.literal`.
- NoSQL: a request object is passed as the filter, so `{"$ne": null}` or `{"$gt": ""}` slips in (`find({user: req.body.user})`).
- Shell: `shell=True`, `os.system`, `child_process.exec`, backticks, `sh -c` with attacker text. Argument injection: attacker text that starts with `-` reaches a command's arguments with no `--` before it (`git`, `tar`, `curl`, `ssh`).
- Template: attacker text becomes the template itself (`render_template_string(user_text)`, `Template(user_text)`, `new Function`), not a value in it.
- Identifiers (column names, sort keys, table names) from input go into SQL without an allowlist. Parameters can't bind identifiers.

**Ruled out when:**
- The value is bound as a parameter (`%s`, `?`, `$1`, `:name`) or passed through the ORM's normal filter methods.
- The value is an int, enum or UUID after parsing at the edge, and the parse fails closed.
- `subprocess.run([...])` with a list and no shell, and no argument can start with `-` or the command stops options with `--`.
- The value is from config, env or a constant (trust table).

**CWE:** SQL CWE-89; NoSQL CWE-943; shell CWE-78; argument injection CWE-88; template CWE-1336; LDAP CWE-90; XPath CWE-643; header CRLF CWE-113.
**Level:** anonymous SQL or shell injection → Blocker. Behind login, own-tenant data only → Medium.

## Authn and sessions

Sinks: login, logout, password reset, sign-up, MFA, session creation, token checks, API key checks, OAuth and OIDC callbacks, "remember me".

**Real when:**
- A new route or handler lacks the auth decorator, middleware or dependency its siblings have, and the router doesn't apply one globally.
- JWT: the signature is not checked (`verify=False`, `jwt.decode` with `options={"verify_signature": False}`), `alg` comes from the token (`none`, HS/RS confusion), or `exp`, `aud` or `iss` are not checked where the code relies on them.
- A token check compares with `==` on a secret, where the attacker can measure many tries (CWE-208). Only for secrets checked over the network.
- Password reset: the token is guessable, doesn't expire, isn't single-use, isn't bound to the account, or the reset link host comes from the `Host` header.
- Session: the id is not rotated on login (fixation), logout doesn't end the server session, or a session is created before MFA completes.
- OAuth: `state` is not checked, `redirect_uri` is matched by prefix, or the account is linked by an email the provider didn't verify.
- Passwords stored with a fast hash (MD5, SHA-1, SHA-256 without a KDF) or no salt.

**Ruled out when:**
- A global middleware or router-level dependency already enforces auth on the route (read it and its exclusion list).
- The endpoint is meant to be public (health check, login itself) and returns nothing protected.
- The token is checked by a library you read that does verify the signature by default.

**CWE:** missing authn CWE-306; improper authn CWE-287; JWT signature CWE-347; fixation CWE-384; session expiry CWE-613; weak reset token CWE-640; fast password hash CWE-916; timing compare CWE-208.
**Level:** auth bypass or a forged token → Blocker. Fixation or a missing `exp` check → Medium.

## Authz and tenant isolation

Sinks: any read or write of a resource by id, admin actions, bulk and export operations, role changes, invitations, billing.

**Real when:**
- The object is loaded by an id from the request and the code doesn't check that the caller owns it or belongs to its tenant (IDOR): `Invoice.get(id=id)` with no owner or tenant filter.
- The route checks authn but not the role or permission its siblings check.
- One operation has two paths (single and bulk, v1 and v2, UI and API, GraphQL field and REST) and only one has the check.
- Mass assignment: the request body sets fields the user must not set (`role`, `is_admin`, `tenant_id`, `owner_id`, `price`), through `Model(**body)`, `update(req.body)` or a serializer with all fields writable.
- The tenant comes from the request (header, body, path) instead of the session, and is not checked against the session.
- A cache, search index or queue key lacks the tenant or user, so one caller gets another's result.
- A refactor moved the check after the side effect, or into a branch that some callers skip.

**Ruled out when:**
- The query is scoped by the session's user or tenant (read the scope: a base queryset, a repository method, row-level security in the database).
- A policy layer (decorator, middleware, `get_object` override) does the check; you read it and it covers this route.
- The id is an unguessable random token and is meant to work as a capability (a share link). A sequential or guessable id is not.

**CWE:** IDOR CWE-639; missing authz CWE-862; wrong authz CWE-863; mass assignment CWE-915.
**Level:** cross-user or cross-tenant read or write → Blocker. Leak of low-value metadata of other users → Medium.

## Secrets and credentials

Covers credentials of anyone: users' passwords, session ids, tokens, API keys, OAuth secrets, private keys, the system's own secrets. Personal data that is not a credential belongs to a privacy review.

**Real when:**
- A real-looking secret is committed: in code, config, `.env`, fixtures, notebooks, Dockerfiles, CI files, test data that holds a live key.
- A fallback secret runs when config is missing: `os.environ.get("SECRET", "dev")`, `process.env.KEY || "changeme"`.
- A credential goes where it must not: a log line, an exception message, an error response, a URL or query string, a client bundle (`NEXT_PUBLIC_*`, `VITE_*` holding a server key), an analytics event, a third-party call.
- Request headers or the whole request are logged (they hold `Authorization` and cookies).
- A token is stored in plain text where a hash would do (API keys, reset tokens), and the store is readable by a less-trusted party.

**Ruled out when:**
- The value is an obvious placeholder (`<your-key>`, `xxx`, `changeme` in an example file that the code never loads), a public key, or a publishable key meant for the client.
- The secret is read with `os.environ["KEY"]` or a check that fails at startup when unset.
- The logger has a redaction filter you read that covers this field.

**Never** copy the value. Name file:line and kind.

**CWE:** hard-coded credential CWE-798; credential in a log CWE-532; in a URL CWE-598; in an error CWE-209; cleartext storage CWE-312; weak protection of stored credentials CWE-522; default or fallback credential CWE-1392.
**Level:** a working credential exposed → Blocker. A fallback secret that is used only when config is missing → Blocker if the documented deployment can miss it, else Medium.

## Crypto and randomness

**Real when:**
- Security tokens, ids, reset codes, nonces or keys come from a non-crypto random source: `random`, `Math.random`, `rand()`, `math/rand`, time-seeded generators.
- Encryption uses ECB, a static or reused IV or nonce, unauthenticated modes where integrity matters (CBC with no MAC), or a key derived from a password with no KDF.
- MD5 or SHA-1 for passwords, signatures or integrity against an attacker.
- TLS or certificate checks are turned off: `verify=False`, `rejectUnauthorized: false`, `InsecureSkipVerify: true`, a trust-all `TrustManager`, hostname checks off.
- A crypto error falls back to plain text or to "valid".
- A MAC or signature is compared with `==` on attacker-supplied values over the network.

**Ruled out when:**
- The hash or random value has no security role: checksums, cache keys, ETags, sampling, UI shuffles, test data.
- `verify=False` is in a test, or in an operator tool that talks only to a host the operator names.

**CWE:** weak algorithm CWE-327; weak PRNG CWE-338; predictable IV CWE-329; certificate validation CWE-295; timing compare CWE-208; missing integrity check CWE-353.
**Level:** TLS checks off in a service, guessable tokens → Blocker. Weak primitive with a real but narrow gain → Medium or Optional.

## Deserialization and code execution

**Real when:**
- Attacker bytes reach `pickle.loads`, `yaml.load` with an unsafe loader, `marshal`, `shelve`, Java `ObjectInputStream`, .NET `BinaryFormatter`, PHP `unserialize`, Ruby `Marshal.load`, `node-serialize`.
- Attacker text reaches `eval`, `exec`, `Function`, `vm.runInContext`, `compile`, `setTimeout(string)`, dynamic `import` or `require` of a path they choose.
- XML parsers with external entities on (`resolve_entities=True`, default Java `DocumentBuilderFactory`) parse attacker XML.
- A prototype-polluting merge (`_.merge`, a recursive assign) takes attacker JSON with `__proto__` or `constructor` keys, and a later read of a polluted key changes a security decision.

**Ruled out when:**
- The data is signed and the signature is checked before loading, with a key the attacker doesn't have.
- `yaml.safe_load`, `json.loads`, `defusedxml`, or a parser whose installed version has entities off by default (read it).

**CWE:** deserialization CWE-502; eval CWE-95; code injection CWE-94; XXE CWE-611; prototype pollution CWE-1321.
**Level:** usually Blocker (code execution).

## SSRF

**Real when:**
- Server-side code fetches a URL whose host or scheme the attacker controls: webhooks, URL previews, image fetchers, import from URL, PDF renderers, OAuth discovery, `file://` or `gopher://` schemes.
- An allowlist check and the fetch parse the URL differently, or the check runs before redirects or DNS resolution (rebinding), so `http://allowed.example@169.254.169.254/` or a redirect gets through.
- The response is returned to the attacker, or the request carries the service's credentials, or it reaches cloud metadata or internal admin endpoints.

**Ruled out when:**
- Host and scheme come from config or a constant and the attacker controls only a path or query that can't reach anything new.
- The code runs in a browser or in a CLI on the operator's machine.
- A resolved-IP check blocks private, loopback, link-local and metadata ranges on every hop, including redirects.

**CWE:** SSRF CWE-918.
**Level:** reach to metadata or internal services from an anonymous request → Blocker. Blind, limited reach → Medium.

## File paths, uploads and archives

**Real when:**
- An attacker-chosen name or path is joined to a base dir and opened, served, written or deleted, with no containment check after normalising (`../`, absolute paths, `os.path.join(base, "/etc/passwd")`, URL-encoded or Unicode forms, symlinks).
- Archive extraction writes entries by their stored names (zip slip, tar with `..` or links), or `tarfile.extractall` with no filter.
- An upload is stored under the web root or served with a content type that runs (HTML, SVG, scripts), or its type is checked by extension or client MIME only and the type matters.
- Temp files are created with predictable names in shared dirs, or with world-writable modes.

**Ruled out when:**
- The resolved path is checked to stay inside the base (`realpath` then prefix check with a separator, `Path.is_relative_to`, `filepath.IsLocal`, `os.Root`), or the name is replaced by a generated id.
- The path comes from config or the operator.
- `../` in an outgoing HTTP URL path (not a file path).

**CWE:** path traversal CWE-22; link following CWE-59; unrestricted upload CWE-434; zip bomb CWE-409; insecure temp file CWE-377; wrong permissions CWE-732.
**Level:** read or write of arbitrary files on a server → Blocker. Read inside a narrow dir of low-value files → Medium.

## Web: XSS, CSRF, CORS, open redirect

**Real when:**
- XSS: attacker text reaches HTML without encoding: `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `document.write`, `|safe`, `mark_safe`, `{% autoescape off %}`, `Markup()`, `html/template` bypass types, attacker URLs in `href` or `src` with `javascript:`. Stored (seen by other users) is worse than reflected.
- CSRF: a state-changing route accepts cookie auth and lacks the CSRF token or `SameSite` protection its siblings have; or a `GET` route changes state.
- CORS: the server reflects any `Origin` (or `*` with credentials, or `null`) **and** sends `Access-Control-Allow-Credentials: true` on routes that return private data.
- Open redirect: a redirect target from input with no allowlist, and it carries a token or sits in a login flow. Alone, with no token or login flow, it is not a finding.

**Ruled out when:**
- Auto-escaped output (React `{x}`, Vue `{{ x }}`, Django and Jinja with autoescape on), or a sanitizer you read (DOMPurify, bleach) on that value.
- Token auth in a header (not cookies) for CSRF; `SameSite=Lax` or `Strict` cookies for cross-site POSTs.
- CORS `*` on public, non-credentialed data.

**CWE:** XSS CWE-79; CSRF CWE-352; permissive CORS CWE-942; open redirect CWE-601.
**Level:** stored XSS on shared pages, CORS with credentials on private data → Blocker. Reflected XSS, CSRF on a minor action → Medium. Open redirect with a token or in a login flow → Medium.

## Insecure defaults and fail-open

Read the default, not the flag's name.

**Real when:**
- The unconfigured state is the insecure one: `REQUIRE_AUTH` defaults to `false`, `DEBUG` defaults to `true`, CORS origins default to `*`, TLS verify defaults to off.
- Error paths fail open: an exception in the auth or permission check returns "allowed", a policy service timeout means "allow", a missing claim means "admin".
- Debug output reaches clients: stack traces, SQL, env dumps or config in error responses; debug toolbars or consoles on in shipped config.
- Default credentials ship: `admin/admin`, a default DB password used unless overridden.
- Resources are created world-readable or writable: `0o777`, `0o666`, public buckets, `public-read` ACLs.

**Ruled out when:**
- The setting crashes at startup when unset (`os.environ["K"]`), or defaults to the secure state.
- The insecure default is only in a dev config that the documented deployment doesn't load (read how config is chosen).

**CWE:** insecure default CWE-1188; failing open CWE-636; active debug code CWE-489; stack trace in response CWE-209; default credentials CWE-1392; wrong permissions CWE-732.
**Level:** auth off or fail-open by default in a service → Blocker. Debug details in errors → Medium.

## Config, CI, containers and IaC

**Real when:**
- GitHub Actions: `pull_request_target` or `workflow_run` checks out and runs the PR's code with secrets or a write token; `${{ github.event.* }}` (titles, branch names, comment bodies) is interpolated into `run:`; `permissions:` widened to `write-all` or more than the job needs; a self-hosted runner reachable from forks.
- Third-party actions or images pinned by a moving tag where the repo pins others by SHA or digest; `curl ... | sh` of a remote script in a build step.
- Containers: run as root where siblings don't, `--privileged`, the Docker socket mounted, host network, secrets baked into image layers (`ARG`/`ENV` with a secret, `COPY .env`).
- IaC: security groups open to `0.0.0.0/0` on admin ports, public buckets, IAM `"*"` actions or resources, encryption or logging switched off, a database made public.
- A scanner, linter or branch rule turned off, or an ignore rule added for a real finding.

**Ruled out when:**
- The workflow runs only on `push` to protected branches or on `pull_request` without secrets.
- Interpolated values are passed through `env:` and quoted, not inlined in the script.
- The resource is meant to be public (a static site bucket) and holds only public data.

**CWE:** CI script injection CWE-78 or CWE-94; untrusted code in a trusted context CWE-829; excess privilege CWE-250; permissive IAM or ACL CWE-732; secret in image CWE-798.
**Level:** fork PR gets secrets or a write token → Blocker. Wider-than-needed permissions with no untrusted trigger → not a finding (hardening with no crossed boundary).

## One-request DoS

Only one request (or one file, one message) that crashes or hangs a shared service. Volume, rate limits and slow code are out of scope.

**Real when:**
- A regex with nested or overlapping quantifiers (`(a+)+`, `(\w+\s?)*$`, `(.*,)*`) runs on attacker text in a backtracking engine (Python `re`, JS, Java, PCRE). Test it: a 30-character crafted string in a five-line script.
- A parser has no limit on size, depth or count, and one input blows up memory or CPU: XML entity expansion, deeply nested JSON on a recursive parser, decompression with no output limit (zip or gzip bomb), image decoders with no pixel limit.
- The blow-up happens after parsing, when code walks or stringifies the parsed result. YAML anchors and aliases or XML entities can expand a small document into a huge object graph on `str()`, `json.dumps`, a recursive walk or a re-serialisation.
- Attacker input sets a loop bound, an allocation size or a recursion depth with no cap.
- One malformed input raises an exception that kills the worker or process, not just the request.

**Ruled out when:**
- The engine doesn't backtrack (Go `regexp`, RE2, Rust `regex`), or input length is capped before the regex at a size you tested.
- The framework or proxy caps body size (read the setting) below the size that hurts.
- The crash ends only that request and the server recovers.

**CWE:** ReDoS CWE-1333; entity expansion CWE-776; decompression bomb CWE-409; uncontrolled recursion CWE-674; allocation without limits CWE-770.
**Level:** Blocker only when an anonymous (any-visitor) request takes down or hangs the shared service. Medium when it needs an account, hits only one worker, or the platform restarts it quickly.

## LLM and agent tool use

User text in a prompt is not a finding by itself. Neither is "the model could be tricked". A finding needs a code-level boundary failure.

**Real when:**
- Model output reaches a sink with no handler-side check: a shell, SQL, `eval`, a file path, a URL fetch, HTML rendered for another user.
- A tool runs with a service identity or broad credential and doesn't re-check that the requesting user may do this action on this resource.
- Content another party wrote (a document, email, web page, issue body, retrieved chunk, tool result) enters a victim's model context, and the model can then call tools with the victim's authority without the victim approving that exact call.
- Retrieval, memory or prompt caches are keyed without the tenant or user, so one user's data enters another's context.
- An approval step shows one action, but execution uses changed arguments or a later model turn.

**Ruled out when:**
- The user's own text drives tools with only the user's own authority, on the user's own resources.
- The tool validates arguments like any request input (allowlists, ownership checks, path containment) before acting.
- A system prompt or guardrail prompt is not a control; don't count it either way.

**CWE:** model output to a sink: the sink's CWE (CWE-78, CWE-89, CWE-79); prompt injection that drives an action CWE-1427; missing authz in a tool handler CWE-862.
**Level:** shell or SQL from model output reachable by outside content → Blocker. A tool that leaks the requester's own-tenant data to a third party through injected content → Medium.
