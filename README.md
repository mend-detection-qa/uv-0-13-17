# uv probe: source-index-override (uv 0.13.17)

## Probe metadata

| Field | Value |
|-------|-------|
| PM | uv |
| Pattern | `source-index-override` (catalog) |
| PM version targeted | 0.13.17 |
| Release categories | install_command, registry_source |
| Generated | 2026-12-16 22:00:51 |
| Target | local |

Release features this probe leans on:

- `--tls-ca-store` (uv PR #23895): select bundled roots, system
  roots, or both for TLS to indexes.
- PEP 832 `.venv` redirect files (uv PRs #23813, #23814): followed
  without a preview flag.
- Explicit index pins with markers in metadata-free locks
  (uv PR #23782).

## Layout

| File | Purpose |
|------|---------|
| `pyproject.toml` | PEP 621 deps + `[tool.uv.sources]` pin |
| `uv.toml` | `tls-ca-store` + `[[index]]` (explicit) |
| `uv.lock` | Hand-authored lock (see caveats) |
| `.python-version` | `3.12.8` |
| `.venv` | PEP 832 redirect FILE -> `.venvs/probe` |
| `src/uv_tls_index_probe/` | Stub |

Direct dependencies:

- `requests>=2.32,<3` from default PyPI, with transitives
  `certifi`, `charset-normalizer`, `idna`, `urllib3`.
- `markupsafe>=3.0,<4` pinned via
  `{ index = "pytorch-cpu" }` to
  `https://download.pytorch.org/whl/cpu` (explicit = true).

## What is expressed, and where

- `tls-ca-store` is documented ONLY for `uv.toml` (the uv settings
  reference shows a single `uv.toml` tab). It is NOT placed in
  `[tool.uv]`.
- uv ignores `[tool.uv]` settings in a `pyproject.toml` that sits
  beside a `uv.toml`. So the index lives in `uv.toml` as
  `[[index]]`. `[tool.uv.sources]` stays in `pyproject.toml`
  (project-level). uv may print a warning about both files being
  present; this is expected for this probe.
- The `.venv` file is a single-line, UTF-8, relative path per
  PEP 832, resolved relative to the file's directory. The target
  `.venvs/probe` is not created (no venv is committed).

## Not expressible statically

- `--tls-ca-store` as a CLI flag: only the equivalent `uv.toml`
  key can be shipped. The flag itself is an install-time
  invocation. Mend's own index transport uses its own CA bundle
  settings, so this key does not affect Mend's fetches.
- No live behavior of the `.venv` redirect (env creation/reuse)
  can be captured in files; only the redirect file exists.
- Nothing else was faked: no invented config keys.

## Lockfile caveats

The lock is hand-authored with no registry access. It records
name, version, source and dependency edges, the parts a
lockfile-driven resolver consumes. `sdist`/`wheels` artifact
URLs and hashes are intentionally omitted because they cannot be
derived offline. Package versions are real releases known when
authored but were not re-verified against either index (notably
`markupsafe 3.0.2` on the PyTorch CPU index). `uv lock` would
regenerate and fill these in. The lock passes
`shared/scripts/validate_lockfile.py` (inline dependency arrays,
no `[package.dependencies]` tables).

## Python version detection

- Highest-precedence file: `.python-version` -> `3.12.8`
- Also present (lower precedence): `pyproject.toml`
  `[project] requires-python = ">=3.12,<3.13"`
- Mend will use: `3.12.8` from `.python-version`
- Cross-tool agreement: yes (`>=3.12,<3.13` covers `3.12.8`)

## Mend config

Bucket B -- no .whitesource (dynamic Python detection covers it;
uv tool itself not pinnable).

## What Mend must detect / failure modes

- `markupsafe` attributed to the PyTorch CPU index
  (`private-index`), not PyPI.
- Index defined only in `uv.toml` (not `[[tool.uv.index]]`): a
  resolver that reads only `pyproject.toml` loses the index URL.
- `.venv` as a regular FILE, not a directory: UA logic that
  filters `.venv` folders (see `MEND_SCA_UV_PROJECTS` handling)
  must not crash or mis-scan on a file.
- Unknown `uv.toml` keys (`tls-ca-store`) must not break parsing.

## Resolver knowledge note

The upstream python resolver file covers uv only via
`### UV Project Filtering` and the pip path (`python.indexUrl`,
CA bundle, trusted hosts). It does NOT mention `uv.toml`,
`[tool.uv.sources]`, `tls-ca-store`, or PEP 832 redirect files,
so this probe is exploratory for those aspects, not
regression-bound.
