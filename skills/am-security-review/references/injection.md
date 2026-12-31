# Injection

**Real when** attacker input reaches a query, command or template through:
- Concatenation or formatting into SQL, GraphQL, LDAP, XPath or a header: `f"... {x}"`, `` `... ${x}` ``, `"..." + x`, `%`, `.format()`. SQL CWE-89, LDAP CWE-90, XPath CWE-643, header CRLF CWE-113.
- An ORM escape hatch with a built string: `.raw()`, `.extra()`, `RawSQL`, `text(f"...")`, `$where`, `knex.raw`, `Sequelize.literal`.
- NoSQL: the request object is the filter, so `{"$ne": null}` slips in (`find({user: req.body.user})`). CWE-943.
- Shell: `shell=True`, `os.system`, `child_process.exec`, backticks, `sh -c`. CWE-78.
- Arguments: text starting with `-` reaches a command (`git`, `tar`, `curl`, `ssh`) with no `--` before it. CWE-88.
- Template: attacker text is the template itself (`render_template_string(user_text)`, `Template(user_text)`, `new Function`), not a value in it. CWE-1336.
- Identifiers (column, sort key, table) with no allowlist. Parameters can't bind them.

**Ruled out when:**
- The value is bound (`%s`, `?`, `$1`, `:name`) or goes through the ORM's normal filters.
- An int, enum or UUID parsed at the edge, failing closed.
- `subprocess.run([...])` with a list and no shell, and no argument can start with `-` or `--` ends the options.

**Level:** anonymous SQL or shell injection → Blocker. Behind login, own-tenant data only → Medium.
