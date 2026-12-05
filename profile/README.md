# Graphula

Exact geometry for rule engines, piecewise formula graphs, and geometric ML verification.

Graphula parses piecewise rules directly and partitions continuous and categorical input spaces into exact 1D intervals and 2D convex polygons using checked `i128` rational arithmetic, with no grid sampling and no floating-point rounding. `graphula-ml` extends that exact-rational foundation into decoupled 3D/4D geometric kernels and ML diagnostic probes without adding learned models or floats to core `graphula`.

## Repositories and Ecosystem Status

| Layer / Repository | Status | Description |
|---|---|---|
| [`Graphula-io/graphula`](https://github.com/Graphula-io/graphula) | **Shipped (`v0.1.0`)** | Zero-dependency Rust core and CLI (`graphula/v1` IR), stdlib Go SDK (`CGO_ENABLED=0`), C/WebAssembly ABI, and optional Python bindings |
| [`Graphula-io/graphula-ml`](https://github.com/Graphula-io/graphula-ml) | **Alpha (`v0.1.0-alpha.0`)** | Decoupled zero-dependency Rust exact-rational 3D/4D geometric toolkit (`BigInt`/`BigRat`, `gr4ph/v1` IR), stdlib Go SDK (`CGO_ENABLED=0`), and Python Transformer probe harnesses |
| `Gr4ph` *(inside [`graphula-ml`](https://github.com/Graphula-io/graphula-ml))* | **Research** | Dual-track theoretical geometry crossover (Track A: 3D horizon-to-4D worldtube slice; Track B: 3D X/Y plane-lift triangulated solid deduction); stays inside `graphula-ml` until Gate G1 and Phase 3 justify a standalone repository |
| `GraphulAI` *(spike inside [`graphula-ml`](https://github.com/Graphula-io/graphula-ml))* | **Planned** | Structured reasoning application over compiled formulaic geometric knowledge packs; deferred as a standalone repository until `graphula` `v0.2.0` and `graphula-ml` `v0.1.0` stabilize |

## Engineering Defaults

- **Core engines & CLIs**: Rust with zero external dependencies and canonical `--json` / JSONL interfaces.
- **Primary SDK**: Stdlib-only Go (`CGO_ENABLED=0`).
- **Cross-language ABI**: C ABI (`include/graphula.h`) and `wasm32` linear-memory exports.
- **Secondary bindings**: Thin, stdlib-only Python wrappers.
- **Verification**: Every repository defines one runnable gate (`sh hack/ci.sh`) and requires DCO sign-off (`git commit -s`) on all commits.

## Links

- **Live interactive demos**: [graphula-io.github.io/graphula](https://graphula-io.github.io/graphula/)
- **Case study**: [Breaking a Pareto Wall](https://github.com/Graphula-io/graphula/blob/main/docs/case-study-pareto-wall.md)
- **Gr4ph IR specification**: [spec/gr4ph-v1.md](https://github.com/Graphula-io/graphula-ml/blob/main/spec/gr4ph-v1.md)
- **Contributing**: [CONTRIBUTING.md](https://github.com/Graphula-io/graphula/blob/main/CONTRIBUTING.md)
- **Security**: [SECURITY.md](https://github.com/Graphula-io/.github/blob/main/SECURITY.md) (Private Vulnerability Reporting enabled)
- **License**: Apache-2.0
