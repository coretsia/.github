<!--
  Coretsia

  Project: Coretsia organization profile
  Authors: Vladyslav Mudrichenko and contributors
  Copyright (c) 2026 Vladyslav Mudrichenko

  SPDX-FileCopyrightText: 2026 Vladyslav Mudrichenko
  SPDX-License-Identifier: Apache-2.0

  For contributors list, see git history.
  See LICENSE and NOTICE in this repository for full license information.
-->

<div align="center">

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/coretsia/monorepo/main/docs/assets/branding/lockup/coretsia-lockup-dark.svg"
  >
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/coretsia/monorepo/main/docs/assets/branding/lockup/coretsia-lockup-light.svg"
  >
  <img
    src="https://raw.githubusercontent.com/coretsia/monorepo/main/docs/assets/branding/lockup/coretsia-lockup-dark.svg"
    alt="Coretsia"
    width="820"
  >
</picture>

**Start minimal. Scale to enterprise. Never rewrite.**

[![PHP 8.4+](https://img.shields.io/badge/PHP-8.4%2B-777bb3?logo=php)](https://www.php.net/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/coretsia/monorepo/blob/main/LICENSE)
[![Status: Active development](https://img.shields.io/badge/status-active%20development-2f855a)](https://github.com/coretsia/monorepo)
[![Release: Not stable](https://img.shields.io/badge/release-not%20stable-E41E29)](https://github.com/coretsia/monorepo/blob/main/SECURITY.md)
[![Roadmap](https://img.shields.io/badge/roadmap-public-important)](https://github.com/coretsia/monorepo/blob/main/docs/roadmap/ROADMAP.md)
[![Website](https://img.shields.io/badge/site-coretsia.dev-6f42c1)](https://coretsia.dev)

</div>

# Coretsia

**/kɔˈrɛtsjɑ/** (ko-RET-si-ya) — from Ukrainian *серцевина* (*core, foundation*)

## The Adaptive PHP Framework

Coretsia is an actively developed modular, deterministic-by-default PHP framework designed to grow with a project — from a minimal service to a larger enterprise-grade system — without forcing a rewrite of the codebase.

It is built around strict architectural boundaries, compile-time rules, and a single-source-of-truth approach to framework structure and behavior.

---

## Why Coretsia?

### Roadmap modes that scale with the system

Coretsia is designed around progressive capability growth. The roadmap goal is simple: start with only what you need, then expand without rebuilding the foundation.

| Mode           | What it emphasizes                                                        | Best fit                                                                |
|----------------|---------------------------------------------------------------------------|-------------------------------------------------------------------------|
| **Micro**      | Minimal runtime surface for focused services and APIs                     | Small services, APIs, CLI-oriented workloads                            |
| **Express**    | Web application capabilities, validation, persistence, and HTTP workflows | Traditional web applications                                            |
| **Hybrid**     | Asynchronous and event-driven patterns                                    | Background processing, queues, more complex business flows              |
| **Enterprise** | Advanced operational and platform concerns                                | Larger systems with stricter architectural and operational requirements |

These modes describe the planned framework capability levels, not stable production releases yet.

### Deterministic by default

- same inputs should produce the same outputs
- reproducibility and rerun-no-diff behavior are treated as baseline engineering goals
- generated and compiled artifacts are expected to remain stable and verifiable

### Strict boundaries and SSoT

- framework contracts, config roots, package structure, and artifact shapes are governed by explicit source-of-truth documents
- compile-time boundaries are treated as part of the architecture, not as optional convention
- tooling and runtime concerns are intentionally separated

### Security-conscious design

- sensitive values are expected to be redacted rather than leaked into logs or diagnostics
- path handling and deterministic normalization are treated as first-class concerns
- operational safety is built into the framework direction from the start

---

## Current status

Coretsia is in **active development**.

The public monorepo contains the implemented bootstrap/prototype baseline, public split-package publishing rails, and active Core work. There is no stable production release yet.

For the canonical implementation plan, see:

- [Roadmap](https://github.com/coretsia/monorepo/blob/main/docs/roadmap/ROADMAP.md)
- [Repository](https://github.com/coretsia/monorepo)
- [Website](https://coretsia.dev)

---

## Quick start

```bash
git clone https://github.com/coretsia/monorepo.git
cd monorepo

composer setup
composer test
```

For the full local CI-style verification, run:

```bash
composer ci
```

This gives you the monorepo baseline with workspace synchronization, hooks, dependencies, and the current test suite.

---

## Explore

- [Website](https://coretsia.dev)
- [Roadmap](https://github.com/coretsia/monorepo/blob/main/docs/roadmap/ROADMAP.md)
- [Branding](https://github.com/coretsia/monorepo/blob/main/docs/architecture/BRANDING.md)
- [Website Design RFC](https://github.com/coretsia/monorepo/discussions/51)
- [Repository](https://github.com/coretsia/monorepo)
- [Issues](https://github.com/coretsia/monorepo/issues)
- [Pull requests](https://github.com/coretsia/monorepo/pulls)
- [Code of Conduct](https://github.com/coretsia/.github/blob/main/CODE_OF_CONDUCT.md)

---

## Contributing

Coretsia is being built in the open and contributions are welcome.

Start here:

- [Contribution guide](https://github.com/coretsia/monorepo/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/coretsia/monorepo/blob/main/SECURITY.md)
- [Repository discussions](https://github.com/coretsia/monorepo/discussions)
- [Code of Conduct](https://github.com/coretsia/.github/blob/main/CODE_OF_CONDUCT.md)

---

## License

Coretsia is open-source software licensed under the [Apache License 2.0](https://github.com/coretsia/monorepo/blob/main/LICENSE).  
See [NOTICE](https://github.com/coretsia/monorepo/blob/main/NOTICE) for attribution and notices.

---

<div align="center">
  <strong>СЕРЦЕВИНА · <span lang="en">THE CORE THAT LASTS</span></strong><br>
  <sub>Built in Ukraine · © 2026 Vladyslav Mudrichenko and contributors</sub>
</div>
