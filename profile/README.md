<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg"/><img src="./assets/hero.svg" width="100%" alt="Graphula -- Exact geometry for rule engines, decision trees &amp; ML rubrics."/></picture>
</p>

<p align="center">
  <a href="#repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/nav-repositories.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/nav-repositories-light.svg"/><img src="./assets/nav-repositories.svg" alt="Repositories"/></picture></a>&nbsp;
  <a href="#engineering-defaults"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/nav-engineering.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/nav-engineering-light.svg"/><img src="./assets/nav-engineering.svg" alt="Engineering"/></picture></a>&nbsp;
  <a href="#links"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/nav-links.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/nav-links-light.svg"/><img src="./assets/nav-links.svg" alt="Links"/></picture></a>&nbsp;
  <a href="https://graphula-io.github.io/graphula/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/nav-live-demos.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/nav-live-demos-light.svg"/><img src="./assets/nav-live-demos.svg" alt="Live Demos ↗"/></picture></a>&nbsp;
  <a href="https://github.com/Graphula-io/graphula/blob/main/docs/case-study-pareto-wall.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/nav-case-study.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/nav-case-study-light.svg"/><img src="./assets/nav-case-study.svg" alt="Case Study"/></picture></a>
</p>

<p align="center">
  <a href="https://github.com/Graphula-io/graphula"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-graphula.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/card-graphula-light.svg"/><img src="./assets/card-graphula.svg" width="48.8%" alt="Graphula-io/graphula"/></picture></a>&nbsp;
  <a href="https://github.com/Graphula-io/graphula-ml"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-graphula-ml.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/card-graphula-ml-light.svg"/><img src="./assets/card-graphula-ml.svg" width="48.8%" alt="Graphula-io/graphula-ml"/></picture></a>
  <br/>
  <a href="https://github.com/Graphula-io/graphula-examples"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-graphula-examples.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/card-graphula-examples-light.svg"/><img src="./assets/card-graphula-examples.svg" width="48.8%" alt="Graphula-io/graphula-examples"/></picture></a>&nbsp;
  <a href="https://graphula-io.github.io/graphula/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-live-demos.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/card-live-demos-light.svg"/><img src="./assets/card-live-demos.svg" width="48.8%" alt="Interactive Geometry Demos"/></picture></a>
</p>

---
<!-- markframe:end -->

Graphula parses piecewise rules, decision trees, and ML evaluation rubrics directly and partitions continuous and categorical input spaces into exact 1D intervals, 2D convex polygons, and on-demand high-D local cells using checked `i128` rational arithmetic, with no grid sampling and no floating-point rounding.

**Where Graphula fits:** ML and LLMs read raw unstructured text, images, and audio to emit scores and tags; Graphula proves, tunes, and serves the exact policy layer acting on them (including missing/null fields and uncertainty boxes). Explore the **[Interactive Platform & 3D Collapse Showcase](https://graphula-io.github.io/graphula/)** ([Compare Open Core vs. Pro](https://graphula-io.github.io/graphula/#compare)) or jump to the Open Source **[Use Cases](https://graphula-io.github.io/graphula/open-source.html#use-cases)**, **[Two Kinds of Messy Data](https://graphula-io.github.io/graphula/open-source.html#messy-data)**, and **[Problem → Command Cookbook](https://graphula-io.github.io/graphula/open-source.html#cookbook)**.

<!-- markframe:block:sec-repos:start -->
<a id="repositories"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-sec-repos.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/section-sec-repos-light.svg"/><img src="./assets/section-sec-repos.svg" width="100%" alt="01 -- Repositories"/></picture>
</p>
<!-- markframe:block:sec-repos:end -->

| Repository | Description |
|---|---|
| [`Graphula-io/graphula`](https://github.com/Graphula-io/graphula) | Zero-dependency Rust core and CLI (`graphula/v1` IR, 1D/2D exact discretization, continuous tuning, and high-D `local-cell` solid cores), stdlib Go SDK (`CGO_ENABLED=0`), C/WebAssembly ABI, and optional Python bindings (`v0.2.0`) |
| [`Graphula-io/graphula-lookup`](https://github.com/Graphula-io/graphula-lookup) | Exact rational 2D/conditional-3D lookup, cliff-band ranking, uncertainty-box/hull skipping, and `O(1)` KV-indexed multi-D `molecule-eval` cache built over `graphula/v1` (`v0.1.0-alpha.0`) |
| [`Graphula-io/graphula-ml`](https://github.com/Graphula-io/graphula-ml) | Exact ML/RLVR reward-cliff auditing, decision-tree/ensemble compilation, zero-Monte-Carlo uncertainty propagation, conformal prediction, boundary mining, and continuous calibration built on public `graphula/v1` (`v0.1.0-alpha.0`) |
| [`Graphula-io/graphula-examples`](https://github.com/Graphula-io/graphula-examples) | Clean-room synthetic domain packs, CLI walkthroughs, and reproducible showcases built on public `graphula/v1` |

<!-- markframe:block:sec-defaults:start -->
<a id="engineering-defaults"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-sec-defaults.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/section-sec-defaults-light.svg"/><img src="./assets/section-sec-defaults.svg" width="100%" alt="02 -- Engineering Defaults"/></picture>
</p>
<!-- markframe:block:sec-defaults:end -->

- **Core engines & CLIs**: Rust with zero external dependencies and canonical `--json` / JSONL interfaces.
- **Primary SDK**: Stdlib-only Go (`CGO_ENABLED=0`).
- **Cross-language ABI**: C ABI (`include/graphula.h`) and `wasm32` linear-memory exports.
- **Secondary bindings**: Thin, stdlib-only Python wrappers.
- **Verification**: Every repository defines one runnable gate (`sh hack/ci.sh`) and requires DCO sign-off (`git commit -s`) on all commits.

<!-- markframe:block:sec-links:start -->
<a id="links"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-sec-links.svg"/><source media="(prefers-color-scheme: light)" srcset="./assets/section-sec-links-light.svg"/><img src="./assets/section-sec-links.svg" width="100%" alt="03 -- Links"/></picture>
</p>
<!-- markframe:block:sec-links:end -->

- **Main Website & 3D Platform Showcase**: [graphula-io.github.io/graphula](https://graphula-io.github.io/graphula/) (`3D → 2D → 1D → 0D` live collapse, flying-bat platform map, and [Open Core vs. Pro Comparison](https://graphula-io.github.io/graphula/#compare))
- **Open Source Docs, Demos & Cookbook**: [graphula-io.github.io/graphula/open-source.html](https://graphula-io.github.io/graphula/open-source.html) ([Use Cases](https://graphula-io.github.io/graphula/open-source.html#use-cases) · [Messy Data Boundary](https://graphula-io.github.io/graphula/open-source.html#messy-data) · [Cookbook](https://graphula-io.github.io/graphula/open-source.html#cookbook) · [Live Maps](https://graphula-io.github.io/graphula/open-source.html#live-demos))
- **Case study**: [Breaking a Pareto Wall](https://github.com/Graphula-io/graphula/blob/main/docs/case-study-pareto-wall.md)
- **Graphula-ML design**: [docs/DESIGN.md](https://github.com/Graphula-io/graphula-ml/blob/main/docs/DESIGN.md)
- **Contributing**: [CONTRIBUTING.md](https://github.com/Graphula-io/graphula/blob/main/CONTRIBUTING.md)
- **Security**: [SECURITY.md](https://github.com/Graphula-io/graphula/blob/main/SECURITY.md) (Private Vulnerability Reporting enabled)
- **License**: Apache-2.0

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
