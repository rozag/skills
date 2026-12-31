# Authz and tenant isolation

**Real when:**
- IDOR: an object loaded by a request id with no owner or tenant check (`Invoice.get(id=id)`). CWE-639.
- The route checks authn but not the role its siblings check. CWE-862; a wrong check CWE-863.
- One operation has two paths (single and bulk, v1 and v2, UI and API, GraphQL and REST) and only one is checked.
- Mass assignment: the body sets `role`, `is_admin`, `tenant_id`, `owner_id`, `price` through `Model(**body)`, `update(req.body)` or an all-writable serializer. CWE-915.
- The tenant comes from the request, not the session, and isn't checked against it.
- A cache, search index or queue key lacks the tenant or user.
- A refactor moved the check after the side effect, or into a branch some callers skip.

**Ruled out when:**
- The query is scoped by the session's user or tenant (read it: base queryset, repository method, row-level security).
- A policy layer you read (decorator, middleware, `get_object` override) covers this route.
- The id is an unguessable random token meant as a capability (a share link). A guessable id is not.

**Level:** cross-user or cross-tenant read or write → Blocker. Low-value metadata of other users → Medium.
