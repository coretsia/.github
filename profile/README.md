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

**Start minimal. Add capabilities as the application grows. Keep the same foundation.**

[![PHP 8.4+](https://img.shields.io/badge/PHP-8.4%2B-777bb3?logo=php)](https://www.php.net/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/coretsia/monorepo/blob/main/LICENSE)
[![Status: Active development](https://img.shields.io/badge/status-active%20development-2f855a)](https://github.com/coretsia/monorepo)
[![Release: Pre-release](https://img.shields.io/badge/release-pre--release-E41E29)](https://github.com/coretsia/monorepo)
[![Roadmap](https://img.shields.io/badge/roadmap-public-important)](https://github.com/coretsia/monorepo/blob/main/docs/roadmap/ROADMAP.md)
[![Website](https://img.shields.io/badge/site-coretsia.dev-6f42c1)](https://coretsia.dev)

</div>

# Coretsia

**/kɔˈrɛtsjɑ/** (ko-RET-si-ya) — from Ukrainian *серцевина* (*core, foundation*)

Coretsia is an open-source deterministic PHP 8.4+ application framework built around explicit capability composition, reproducible artifacts, runtime lifecycle safety, and machine-enforced architecture.

It is designed for applications that may begin with a small runtime surface and later add web, worker, asynchronous, integration, and operational capabilities while keeping the same application foundation.

> [!WARNING]
> **Coretsia is pre-release and is not production-ready.**
>
> The project is currently suitable for architecture review, framework development, and experimental evaluation. Stable Micro, Express, Hybrid, and Enterprise application releases are not available yet.

---

## Why Coretsia?

Coretsia treats framework composition and architectural governance as framework responsibilities rather than undocumented conventions.

### Explicit, deterministic composition

Application capabilities are selected through mode presets and canonical package metadata.

Those inputs resolve into an explicit deterministic module plan rather than relying on incidental registration order, filesystem scanning, or hidden bootstrap behavior.

### Reproducible artifacts

Generated framework artifacts are designed to be stable and verifiable:

- deterministic serialization and fingerprints;
- explicit schema identities;
- no timestamps or local absolute paths;
- rerun-no-diff generation;
- validation of artifact structure and semantics.

### Explicit runtime lifecycles

Coretsia uses a shared Unit-of-Work lifecycle across runtime operations such as HTTP requests, CLI invocations, worker jobs, queue messages, and scheduler ticks.

Runtime-local state is explicitly managed and reset so long-running processes do not silently retain state between operations.

### Machine-enforced architecture

Package boundaries and framework invariants are backed by repository tooling and CI.

Enforcement covers dependency boundaries, package structure, runtime/tooling separation, deterministic generated outputs, public API and DTO policy, security checks, and publishing safety.

---

## Progressive capability model

Coretsia defines four canonical framework modes:

| Mode           | Capability profile                                                                |
| -------------- | --------------------------------------------------------------------------------- |
| **Micro**      | Minimal runtime surface for focused APIs, services, and lightweight CLI workloads |
| **Express**    | Conventional HTTP/web capabilities, validation, persistence, and application IO   |
| **Hybrid**     | Synchronous and asynchronous workloads, queues, events, and background processing |
| **Enterprise** | Broader infrastructure, observability, governance, and operational requirements   |

Modes are capability profiles, not prescribed application architectures.

They do not require MVC, DDD, Clean Architecture, Vertical Slice Architecture, or another application architecture style.

The application architecture remains an owner decision.

---

## Current status

Coretsia is in **active development**.

Current capability tracks:

- **Bootstrap & prototypes — implemented.** Repository foundations, package tooling, CI and architecture verification, deterministic tooling primitives, and initial CLI foundations are in place.
- **Core — implemented.** Contracts, Foundation, Kernel, the baseline persistent Worker runtime, and their supporting composition and lifecycle infrastructure are implemented.
- **Micro release track — active development.** Current work is focused on the remaining infrastructure required for the first complete `micro` application release.
- **Express — planned.**
- **Hybrid — planned.**
- **Enterprise extensions — planned.**

Coretsia does not yet provide long-term backward compatibility guarantees, stable upgrade guarantees, or a mature third-party package ecosystem.

---

## Public framework packages

Coretsia framework packages are developed in the monorepo and published through dedicated split repositories.

Current public package repositories include:

- [`coretsia/core-contracts`](https://github.com/coretsia/core-contracts) — public interfaces, ports, SPIs, and cross-package abstractions;
- [`coretsia/core-dto-attribute`](https://github.com/coretsia/core-dto-attribute) — canonical DTO marker attribute;
- [`coretsia/core-foundation`](https://github.com/coretsia/core-foundation) — shared runtime primitives and Foundation services;
- [`coretsia/core-kernel`](https://github.com/coretsia/core-kernel) — boot, module planning, configuration, artifacts, Unit-of-Work lifecycle, and runtime safety;
- [`coretsia/platform-worker`](https://github.com/coretsia/platform-worker) — long-running worker runtime, supervision, task-source execution, and process lifecycle safety.

Framework packages follow one shared release train rather than independent package version streams.

---

## Evaluate Coretsia

The current evaluation path is the framework monorepo.

Requirements:

- PHP 8.4 or later;
- Composer 2.x.

```bash
git clone https://github.com/coretsia/monorepo.git
cd monorepo

composer setup
composer ci
```

`composer setup` prepares the managed development workspace.

`composer ci` runs the canonical verification pipeline, including tests, architecture rules, deterministic tooling checks, and publishing safety gates.

This is currently a framework-development and architecture-evaluation workflow, not an end-user application installation flow.

---

## Explore

- [Monorepo](https://github.com/coretsia/monorepo)
- [Website](https://coretsia.dev)
- [Roadmap](https://github.com/coretsia/monorepo/blob/main/docs/roadmap/ROADMAP.md)
- [SSoT index](https://github.com/coretsia/monorepo/blob/main/docs/ssot/INDEX.md)
- [Repository structure](https://github.com/coretsia/monorepo/blob/main/docs/architecture/STRUCTURE.md)
- [Packaging strategy](https://github.com/coretsia/monorepo/blob/main/docs/architecture/PACKAGING.md)
- [Branding](https://github.com/coretsia/monorepo/blob/main/docs/architecture/BRANDING.md)
- [GitHub Discussions](https://github.com/coretsia/monorepo/discussions)

---

## Contributing and review

Coretsia is being built in the open.

At the current stage, technical review is especially useful around:

- architecture and package boundaries;
- consistency between SSoT, implementation, tests, and tooling;
- deterministic behavior;
- runtime lifecycle safety;
- package ownership;
- unclear documentation;
- unnecessary architectural complexity.

The project is not currently seeking production adoption claims or positioning as a replacement for established PHP frameworks.

Start here:

- [Contribution guide](https://github.com/coretsia/monorepo/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/coretsia/monorepo/blob/main/SECURITY.md)
- [Repository discussions](https://github.com/coretsia/monorepo/discussions)
- [Code of Conduct](https://github.com/coretsia/.github/blob/main/CODE_OF_CONDUCT.md)

---

## License

Coretsia is open-source software licensed under the [Apache License 2.0](https://github.com/coretsia/monorepo/blob/main/LICENSE). \
See [NOTICE](https://github.com/coretsia/monorepo/blob/main/NOTICE) for attribution and notices.

---

<div align="center">
  <strong>СЕРЦЕВИНА · <span lang="en">THE CORE THAT LASTS</span></strong><br>
  <sub>Built in Ukraine · © 2026 Vladyslav Mudrichenko and contributors</sub>
</div>
