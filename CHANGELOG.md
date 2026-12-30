# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

- Dependency updates
  - Upgrade `jenkins-shared-library` to `1.3.0`
  - Upgrade the `debian` image from `734a72b` to `8fc2319`.

### Fixed

## [0.1.0] - 2026-11-08

### Added

- Add a custom source-built Redis image with baked startup scripts and a non-root runtime ([DEVSECOPS-190](https://raulstechtips.atlassian.net/browse/DEVSECOPS-190)).
- Add a Helm chart for standalone and Sentinel deployments, including dependency-chart use, persistence, credential sources, internal-CA TLS, restricted pod security, NetworkPolicy, and optional TCP ingress ([DEVSECOPS-190](https://raulstechtips.atlassian.net/browse/DEVSECOPS-190)).
- Add custom unit tests, Helm tests, operating documentation, and a Jenkins pipeline that builds, publishes, and deploys Redis ([DEVSECOPS-190](https://raulstechtips.atlassian.net/browse/DEVSECOPS-190)).

[Unreleased]: https://github.com/raulstechtips/redis/compare/0.1.0...HEAD
[0.1.0]: https://github.com/raulstechtips/redis/releases/tag/0.1.0
