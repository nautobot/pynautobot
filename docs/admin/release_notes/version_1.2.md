# v1.2 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v1.2.2](https://github.com/nautobot/pynautobot/releases/tag/v1.2.2)

### Fixed

- [#84](https://github.com/nautobot/pynautobot/issues/84) - Fixes URLs for plugins with nested endpoints (i.e. /api/plugins/app_name/endpoint/nested_endpoint)

## [v1.2.1](https://github.com/nautobot/pynautobot/releases/tag/v1.2.1)

### Added

- [#76](https://github.com/nautobot/pynautobot/issues/76) - Feature: Removing the restriction on `id` for filter
  > It is now allowed to filter per id. (switch = devices.get(id="..."))

- [#81](https://github.com/nautobot/pynautobot/issues/81) - Development: Added two invoke tasks:
  - `debug` to get the logs for Nautobot to the screen
  - `stop` to execute `docker-compose down` for started containers

## [v1.2.0](https://github.com/nautobot/pynautobot/releases/tag/v1.2.0)

### Updated

- [#71](https://github.com/nautobot/pynautobot/issues/71) - Drops support for Python3.6 and updates package dependencies.

### Fixed

- [#75](https://github.com/nautobot/pynautobot/issues/75) - Fixes child prefixes for the **available-prefixes/ips** endpoint.
- [#72](https://github.com/nautobot/pynautobot/issues/72) - Updates to account for JSON Custom Field type introduced by Nautobot Custom Fields.
