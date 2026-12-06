<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg"/><img src="./assets/hero.svg" width="100%" alt="Exact geometry for rule engines, decision trees, and ML rubrics."/></picture>
</p>

<p align="center">
  <a href="https://github.com/Graphula-io/graphula"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-graphula.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/card-graphula-light.svg"/><img src="./assets/card-graphula.svg" width="48.8%" alt="Graphula-io/graphula"/></picture></a>&nbsp;
  <a href="https://github.com/Graphula-io/graphula-ml"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-graphula-ml.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/card-graphula-ml-light.svg"/><img src="./assets/card-graphula-ml.svg" width="48.8%" alt="Graphula-io/graphula-ml"/></picture></a>
</p>

---
<!-- markframe:end -->

Graphula parses piecewise rules, decision trees, and ML evaluation rubrics directly and partitions continuous and categorical input spaces into exact 1D intervals and 2D convex polygons using checked `i128` rational arithmetic, with no grid sampling and no floating-point rounding.

## Repositories

| Repository | Description |
|---|---|
| [`Graphula-io/graphula`](https://github.com/Graphula-io/graphula) | Zero-dependency Rust core and CLI (`graphula/v1` IR), stdlib Go SDK (`CGO_ENABLED=0`), C/WebAssembly ABI, and optional Python bindings (`v0.1.0`) |
| [`Graphula-io/graphula-ml`](https://github.com/Graphula-io/graphula-ml) | Exact ML/RLVR reward-cliff auditing, axis-aligned decision-tree compilation, boundary mining, and continuous calibration built on public `graphula/v1` (`v0.1.0-alpha.0`) |
| [`Graphula-io/graphula-examples`](https://github.com/Graphula-io/graphula-examples) | Clean-room synthetic domain packs, CLI walkthroughs, and reproducible showcases built on public `graphula/v1` |

## Engineering Defaults

- **Core engines & CLIs**: Rust with zero external dependencies and canonical `--json` / JSONL interfaces.
- **Primary SDK**: Stdlib-only Go (`CGO_ENABLED=0`).
- **Cross-language ABI**: C ABI (`include/graphula.h`) and `wasm32` linear-memory exports.
- **Secondary bindings**: Thin, stdlib-only Python wrappers.
- **Verification**: Every repository defines one runnable gate (`sh hack/ci.sh`) and requires DCO sign-off (`git commit -s`) on all commits.

## Links

- **Live interactive demos**: [graphula-io.github.io/graphula](https://graphula-io.github.io/graphula/)
- **Case study**: [Breaking a Pareto Wall](https://github.com/Graphula-io/graphula/blob/main/docs/case-study-pareto-wall.md)
- **Graphula-ML design**: [docs/DESIGN.md](https://github.com/Graphula-io/graphula-ml/blob/main/docs/DESIGN.md)
- **Contributing**: [CONTRIBUTING.md](https://github.com/Graphula-io/graphula/blob/main/CONTRIBUTING.md)
- **Security**: [SECURITY.md](https://github.com/Graphula-io/graphula/blob/main/SECURITY.md) (Private Vulnerability Reporting enabled)
- **License**: Apache-2.0
