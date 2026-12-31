# File paths, uploads and archives

**Real when:**
- An attacker name or path is joined to a base dir and opened, served, written or deleted with no containment check after normalising: `../`, absolute paths (`os.path.join(base, "/etc/passwd")`), encoded or Unicode forms. CWE-22. Symlinks CWE-59.
- Archive entries written by stored names (zip slip, tar with `..` or links), or `tarfile.extractall` with no filter. CWE-22.
- An upload stored under the web root or served with a type that runs (HTML, SVG, scripts), or typed only by extension or client MIME when type matters. CWE-434.
- Decompression with no output limit. CWE-409.
- Temp files with predictable names in shared dirs CWE-377, or world-writable modes CWE-732.

**Ruled out when:**
- The resolved path is checked to stay inside the base (`realpath` plus a prefix check with a separator, `Path.is_relative_to`, `filepath.IsLocal`, `os.Root`), or the name is replaced by a generated id.
- `../` is in an outgoing URL path, not a file path.

**Level:** arbitrary file read or write on a server → Blocker. Read inside a narrow dir of low-value files → Medium.
