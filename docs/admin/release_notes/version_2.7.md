# v2.7 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v2.7.2](https://github.com/nautobot/pynautobot/releases/tag/v2.7.2)

### Changed

- [#356](https://github.com/nautobot/pynautobot/issues/356) - Added back compatibility with urllib3 1.x versions.

## [v2.7.1](https://github.com/nautobot/pynautobot/releases/tag/v2.7.1)

### Added

- [#348](https://github.com/nautobot/pynautobot/issues/348) - Added sending the default filter params to create and update endpoints so that the returned objects include any applicable requested fields.

## [v2.7.0](https://github.com/nautobot/pynautobot/releases/tag/v2.7.0)

### Added

- [#70](https://github.com/nautobot/pynautobot/issues/70) - Added the ability to include additional fields by default in all retrieve operations (e.g., `all()`, `filter()`, `get()`) by setting the `include_default` parameter when instantiating the `Api` object.
- [#343](https://github.com/nautobot/pynautobot/issues/343) - Added `exclude_m2m` parameter to `api` constructor to allow for automatic exclusion/inclusion of many-to-many relationships for get/filter/all requests.

### Documentation

- [#340](https://github.com/nautobot/pynautobot/issues/340) - Added example to documentation showing how to gather config context data.
