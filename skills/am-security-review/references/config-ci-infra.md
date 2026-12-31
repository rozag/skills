# Config, CI, containers and IaC

**Real when:**
- `pull_request_target` or `workflow_run` runs the PR's code with secrets or a write token CWE-829; `${{ github.event.* }}` (titles, branch names, comments) inlined in `run:` CWE-78 or CWE-94; `permissions:` wider than the job needs; a self-hosted runner reachable from forks.
- Actions or images downgraded, or pinned by a moving tag where the repo pins others by SHA or digest; `curl ... | sh` in a build. CWE-829.
- Containers: root where siblings aren't, `--privileged`, the Docker socket mounted, host network CWE-250; secrets in layers (`ARG`/`ENV` with a secret, `COPY .env`) CWE-798.
- IaC: `0.0.0.0/0` on admin ports, public buckets or databases, IAM `"*"`, encryption or logging off. CWE-732.
- A scanner, linter or branch rule off, or an ignore rule added for a real finding (`reopened`).

**Ruled out when:**
- The workflow runs only on `push` to protected branches, or `pull_request` without secrets.
- Values go through `env:` and are quoted, not inlined.
- The resource is meant to be public and holds only public data.

**Level:** a fork PR gets secrets or a write token → Blocker. Wider permissions with no untrusted trigger → not a finding.
