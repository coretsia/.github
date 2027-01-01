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
    srcset="https://raw.githubusercontent.com/coretsia/monorepo/main/docs/assets/branding/wordmark/coretsia-wordmark-dark.svg"
  >
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/coretsia/monorepo/main/docs/assets/branding/wordmark/coretsia-wordmark-light.svg"
  >
  <img
    src="https://raw.githubusercontent.com/coretsia/monorepo/main/docs/assets/branding/wordmark/coretsia-wordmark-light.svg"
    alt="Coretsia"
    width="820"
  >
</picture>

**Start minimal. Add capabilities as the application grows. Keep the same foundation.**

[![PHP 8.4+](https://img.shields.io/badge/PHP-8.4%2B-777bb3?logo=php)](https://www.php.net/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/coretsia/monorepo/blob/main/LICENSE)
[![Status: Micro testing](https://img.shields.io/badge/status-Micro%20testing-e6a23c)](https://github.com/coretsia/monorepo)
[![Release: 0.x](https://img.shields.io/badge/release-0.x-2f855a)](https://github.com/coretsia/monorepo/releases)
[![Roadmap](https://img.shields.io/badge/roadmap-public-important)](https://github.com/coretsia/monorepo/blob/main/docs/roadmap/ROADMAP.md)
[![Website](https://img.shields.io/badge/site-coretsia.dev-6f42c1)](https://coretsia.dev)

</div>

# Coretsia

**/kɔˈrɛtsjɑ/** (ko-RET-si-ya) — from Ukrainian *серцевина* (*core, foundation*)

Coretsia is an open-source deterministic PHP 8.4+ application framework built around explicit capability composition, reproducible artifacts, runtime lifecycle safety, and machine-enforced architecture.

It is designed for applications that may begin with a small runtime surface and later add web, worker, asynchronous, integration, and operational capabilities while keeping the same application foundation.

The consumer entry point is [Coretsia Skeleton](https://github.com/coretsia/skeleton), a Composer-installable application template with Web, API, and Console targets configured by default on the same framework foundation.

> [!WARNING]
> **Coretsia is in the testing phase and is not yet production-ready.**
>
> The Micro runtime profile is implemented. Release `v0.17.0` marks the beginning of public testing, focused on real-world evaluation, stability, and reliability.
>
> Express is under active development. The full Hybrid and Enterprise capability profiles remain planned.
>
> Long-term backward-compatibility and stable-upgrade guarantees are not yet provided.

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

Coretsia provides a shared Unit-of-Work lifecycle for HTTP requests, CLI invocations, and worker tasks, with transport-neutral lifecycle contracts supporting additional execution models such as queue processing and scheduled workloads.

Runtime-local state is explicitly managed and reset so long-running processes do not silently retain state between operations.

### Machine-enforced architecture

Package boundaries and framework invariants are backed by repository tooling and CI.

Enforcement covers dependency boundaries, package structure, runtime/tooling separation, deterministic generated outputs, public API and DTO policy, security checks, and publishing safety.

---

## Progressive capability model

Coretsia defines four canonical framework modes:

| Mode           | Capability profile                                                                                |
|----------------|---------------------------------------------------------------------------------------------------|
| **Micro**      | Minimal runtime surface for focused Web/API applications, services, and lightweight CLI workloads |
| **Express**    | Conventional HTTP/web capabilities, validation, persistence, and application IO                   |
| **Hybrid**     | Synchronous and asynchronous workloads, queues, events, and background processing                 |
| **Enterprise** | Broader infrastructure, observability, governance, and operational requirements                   |

Modes are capability profiles, not prescribed application architectures.

They do not require MVC, DDD, Clean Architecture, Vertical Slice Architecture, or another application architecture style.

The application architecture remains an owner decision.

---

## Current status

Coretsia has reached its first implemented application profile: **Micro**.

Release `v0.17.0` marks the beginning of public Micro testing. The current focus is real-world application evaluation, reliability, and stabilization, alongside the development of Express capabilities.

Current capability tracks:

- **Bootstrap & architecture governance — implemented.** Managed Composer workspace, deterministic generators, package compliance, dependency-boundary enforcement, CI, and publishing-safety gates.
- **Core runtime — implemented.** Contracts, Foundation, Kernel, deterministic module planning and artifacts, configuration composition, dependency synchronization, and shared Unit-of-Work lifecycle.
- **HTTP application baseline — implemented.** Web/API entrypoints, PSR-15 middleware, deterministic routing and action dispatch, configurable maintenance mode and CORS, bounded JSON parsing, target-configurable URL-encoded form parsing, canonical error responses, and classic PHP SAPI readiness.
- **Logging & observability baseline — implemented.** Structured PSR-3 logging, sensitive-data redaction, canonical metrics label validation, and W3C trace context propagation.
- **Worker runtime — implemented.** Supervised long-running processes, transport-neutral task-source orchestration, readiness and shutdown handling, recycling, generation fencing, and child-process bootstrap.
- **Micro — implemented; public testing.** Composer-based application installation, explicit runtime composition, Web/API execution, and Console applications are available for practical evaluation.
- **Express — active development.**
- **Hybrid — planned.**
- **Enterprise extensions — planned.**

The project does not yet provide long-term backward-compatibility guarantees, stable upgrade guarantees, or a mature third-party package ecosystem.

---

## Public package repositories

Coretsia packages are developed in the monorepo and published through dedicated split repositories.

All framework packages follow one shared monorepo release train rather than independent package version streams.

### Core

- [`coretsia/core-contracts`](https://github.com/coretsia/core-contracts) — public interfaces, ports, SPIs, and cross-package abstractions.
- [`coretsia/core-dto-attribute`](https://github.com/coretsia/core-dto-attribute) — canonical DTO marker attribute.
- [`coretsia/core-foundation`](https://github.com/coretsia/core-foundation) — shared runtime primitives, dependency injection, and reset orchestration.
- [`coretsia/core-kernel`](https://github.com/coretsia/core-kernel) — boot, module planning, configuration, artifacts, and Unit-of-Work lifecycle.

### Platform

- [`coretsia/platform-cli`](https://github.com/coretsia/platform-cli) — command discovery, Kernel operations, and deterministic CLI execution.
- [`coretsia/platform-errors`](https://github.com/coretsia/platform-errors) — deterministic exception mapping and safe error normalization.
- [`coretsia/platform-http`](https://github.com/coretsia/platform-http) — HTTP middleware pipeline and request lifecycle.
- [`coretsia/platform-http-app`](https://github.com/coretsia/platform-http-app) — routing integration, middleware execution, and application action dispatch.
- [`coretsia/platform-logging`](https://github.com/coretsia/platform-logging) — PSR-3 logging and structured output.
- [`coretsia/platform-metrics`](https://github.com/coretsia/platform-metrics) — stateless metrics baseline and deterministic label validation.
- [`coretsia/platform-problem-details`](https://github.com/coretsia/platform-problem-details) — RFC 9457 HTTP Problem Details responses.
- [`coretsia/platform-redaction`](https://github.com/coretsia/platform-redaction) — sensitive-data classification and redaction.
- [`coretsia/platform-routing`](https://github.com/coretsia/platform-routing) — deterministic route compilation and artifact-backed matching.
- [`coretsia/platform-tracing`](https://github.com/coretsia/platform-tracing) — W3C trace context propagation.
- [`coretsia/platform-worker`](https://github.com/coretsia/platform-worker) — supervised long-running workers and process lifecycle safety.

### Distributions

- [`coretsia/framework`](https://github.com/coretsia/framework) — minimal Composer framework distribution with Kernel bootstrap.
- [`coretsia/skeleton`](https://github.com/coretsia/skeleton) — Composer-installable application template with target-aware Web, API, Console, and Worker composition.

### Development tooling

- [`coretsia/devtools-internal-toolkit`](https://github.com/coretsia/devtools-internal-toolkit) — deterministic helpers for development and repository tooling.

---

## Evaluate Coretsia

There are two ways to evaluate Coretsia: run the current consumer application or set up the framework monorepo for development.

Requirements:

- PHP 8.4 or later;
- Composer 2.x.

### Try the Skeleton application

Create a new application:

```bash
composer create-project coretsia/skeleton my-site
cd my-site
```

Install the runtime packages selected by application configuration:

```bash
php coretsia plan
php coretsia review
php coretsia apply
```

The initial Composer installation provides the Kernel-only framework bootstrap and application-owned Composer dependencies.

Explicit DependencySync operations install the runtime package requirements selected by application configuration, including the mandatory Console CLI dependency closure independently of explicit Console membership.

Prepare, start, and verify the application:

| Target | Prepare                                 | Start                            | Smoke check                           |
|--------|-----------------------------------------|----------------------------------|---------------------------------------|
| Web    | `php coretsia workflow:run prepare-web` | `composer serve -- --target=web` | `composer smoke:http -- --target=web` |
| API    | `php coretsia workflow:run prepare-api` | `composer serve -- --target=api` | `composer smoke:http -- --target=api` |

Both targets use `http://127.0.0.1:8080/`.

Run one server at a time. Execute the optional smoke check from another terminal while the server is running.

The smoke check verifies the expected `/_alive` liveness response. It does not authenticate the application target serving the endpoint or verify application-route dispatch.

See the [Skeleton README](https://github.com/coretsia/skeleton) for the complete consumer installation and configuration workflow.

### Develop the framework

Clone the monorepo:

```bash
git clone https://github.com/coretsia/monorepo.git
cd monorepo

composer setup
composer ci
```

- `composer setup` prepares the managed development workspace.
- `composer ci` runs the canonical verification pipeline, including tests, architecture rules, deterministic tooling checks, and publishing safety gates.

This workflow is intended for framework contributors and architecture evaluation.

---

## Explore

- [Monorepo](https://github.com/coretsia/monorepo)
- [Framework distribution](https://github.com/coretsia/framework)
- [Application Skeleton](https://github.com/coretsia/skeleton)
- [Versioned documentation](https://github.com/coretsia/docs)
- [Quickstart for framework contributors and application developers](https://github.com/coretsia/monorepo/blob/main/docs/guides/quickstart.md)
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

During Micro public testing, practical feedback and technical review are especially useful around:

- application installation, configuration, and runtime startup;
- real-world behavior, reliability, and reproducible failure reports;
- architecture and package boundaries;
- consistency between SSoT, implementation, tests, and tooling;
- deterministic behavior;
- runtime lifecycle safety;
- package ownership;
- unclear documentation;
- unnecessary architectural complexity.

The project is not currently seeking production adoption claims or positioning as a replacement for established PHP frameworks.

Start here:

- [Developer onboarding](https://github.com/coretsia/monorepo/blob/main/docs/guides/onboarding.md)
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
