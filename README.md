# KLaw (`klaw-lean4/klaw`)

Main orchestrator and Lean 4 formalization repository for Korean statutory law verification.

## Quick Start

```bash
# Install pinned feature binaries into .klaw-bin/
bash scripts/install-deps.sh
export PATH="$PWD/.klaw-bin/bin:$PATH"

# Run full local verification gate
bash scripts/check.sh
```

## Repository Layout

- `crates/klaw-build`: Pipeline orchestrator
- `crates/klaw-emit`: Lean 4 module emitter
- `crates/klaw-tools`: Local CLI & release/governance helpers
- `lean/`: `KLawC` Lean 4 kernel (`leanprover/lean4:v4.35.0`)
- `pilot/`: `KLaw` pilot Lean 4 package (`leanprover/lean4:v4.35.0`)
- `repos.lock.json`: Pinned feature repositories (`klaw-spec`, `klaw-ingest`, `klaw-parser`, `klaw-verify`, `klaw-store`, `klaw-web`)
- `AGENTS.md`, `docs/agents/`: Canonical engineering & governance rules

## Documentation

- [SPEC.md](SPEC.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [MIGRATION.md](MIGRATION.md)
- [AGENTS.md](AGENTS.md)
