# Deserialization and code execution

**Real when:**
- Attacker bytes reach `pickle.loads`, `yaml.load` with an unsafe loader, `marshal`, `shelve`, `ObjectInputStream`, `BinaryFormatter`, PHP `unserialize`, Ruby `Marshal.load`, `node-serialize`. CWE-502.
- Attacker text reaches `eval`, `exec`, `Function`, `vm.runInContext`, `compile`, `setTimeout(string)`, or a dynamic `import`/`require` of a path they choose. CWE-95 or CWE-94.
- A parser with external entities on (`resolve_entities=True`, default Java `DocumentBuilderFactory`) parses attacker XML. CWE-611.
- A deep merge (`_.merge`, recursive assign) takes attacker JSON with `__proto__` or `constructor`, and a polluted key later changes a security decision. CWE-1321.

**Ruled out when:**
- The data is signed and checked before loading, with a key the attacker lacks.
- `yaml.safe_load`, `json.loads`, `defusedxml`, or an installed parser with entities off by default (read it).

**Level:** usually Blocker (code execution).
