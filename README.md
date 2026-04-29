<!--
  Coretsia

  Project: Coretsia organization community health files
  Authors: Vladyslav Mudrichenko and contributors
  Copyright (c) 2026 Vladyslav Mudrichenko

  SPDX-FileCopyrightText: 2026 Vladyslav Mudrichenko
  SPDX-License-Identifier: Apache-2.0

  For contributors list, see git history.
  See LICENSE and NOTICE in this repository for full license information.
-->

# Coretsia `.github`

This repository contains organization-level GitHub profile and community health files for the [Coretsia](https://github.com/coretsia) organization.

## Contents

- [`profile/README.md`](profile/README.md) — public organization profile displayed on the Coretsia GitHub organization landing page.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — organization-level Code of Conduct used as the default community health file where a repository does not provide its own file.

## Repository-specific files

The primary framework repository keeps workflow-specific templates locally because they are tied to the monorepo rails, SSoT policy, gates, deterministic output, and package workflow:

- [Coretsia monorepo](https://github.com/coretsia/monorepo)
- [Monorepo issue templates](https://github.com/coretsia/monorepo/tree/main/.github/ISSUE_TEMPLATE)
- [Monorepo pull request template](https://github.com/coretsia/monorepo/blob/main/.github/pull_request_template.md)

## Notes

GitHub uses this public `.github` repository for supported default community health files when a repository in the organization does not provide its own equivalent file.

Repository-local files take precedence when present.

## License

This repository is licensed under the [Apache License 2.0](LICENSE).  
See [NOTICE](NOTICE) for attribution and notices.
