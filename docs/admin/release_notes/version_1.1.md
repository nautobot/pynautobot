# v1.1 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v1.1.2](https://github.com/nautobot/pynautobot/releases/tag/v1.1.2)

### Fixed

- [#57](https://github.com/nautobot/pynautobot/issues/57) - Revert wide spread changes introduced in (#41) to resolve `__str__` method for **nat_inside** and **nat_outside** objects. Updated primary `Record.__str__` to use **display** and fallback to previous method.

## [v1.1.1](https://github.com/nautobot/pynautobot/releases/tag/v1.1.1)

### Fixed

- [#43](https://github.com/nautobot/pynautobot/issues/43) - Incorrect attribute (**display_name**) set for VirtualChassis in `__str__` method of record. Changed to **display**.

## [v1.1.0](https://github.com/nautobot/pynautobot/releases/tag/v1.1.0)

### Added

- [#36](https://github.com/nautobot/pynautobot/issues/36) - Add api_version argument [@timizuoebideri1](https://github.com/timizuoebideri1)
