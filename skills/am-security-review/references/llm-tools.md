# LLM and agent tool use

User text in a prompt, or "the model could be tricked", is not a finding. A finding needs a code-level boundary failure.

**Real when:**
- Model output reaches a sink with no handler-side check: shell, SQL, `eval`, file path, URL fetch, HTML for another user. Use the sink's CWE.
- A tool runs with a service identity or broad credential and doesn't re-check that the requester may do this action on this resource. CWE-862.
- Content another party wrote (document, email, web page, issue, retrieved chunk, tool result) enters a victim's context, and the model can call tools with the victim's authority without the victim approving that exact call. CWE-1427.
- Retrieval, memory or prompt caches keyed without the tenant or user.
- The approval shows one action; execution uses changed arguments or a later turn.

**Ruled out when:**
- The user's own text drives tools with only their authority, on their own resources.
- The tool validates arguments like request input (allowlists, ownership, path containment).
- A system or guardrail prompt is not a control. Don't count it either way.

**Level:** shell or SQL from model output reachable by outside content → Blocker. A tool that leaks the requester's own-tenant data to a third party through injected content → Medium.
