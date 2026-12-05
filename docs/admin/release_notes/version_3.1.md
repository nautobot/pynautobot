# v3.1 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v3.1.1](https://github.com/nautobot/pynautobot/releases/tag/v3.1.1)

### Fixed

- [#381](https://github.com/nautobot/pynautobot/issues/381) - Fixed broken links in the documentation.
- [#389](https://github.com/nautobot/pynautobot/issues/389) - Fixed `get_custom_fields()` and `get_custom_field_choices()` ignoring the `filters` argument.
- [#394](https://github.com/nautobot/pynautobot/issues/394) - Fixed cable terminations serialization for Nautobot v3.2.

### Documentation

- [#392](https://github.com/nautobot/pynautobot/issues/392) - Added an example showing how to add a VLAN ID to a VLAN Group's range.

### Housekeeping

- Added Nautobot v3.1 explicitly to the CI test matrix.
- Fixed rack integration tests to properly handle new interface ordering in Nautobot v3.2.

## [v3.1.0](https://github.com/nautobot/pynautobot/releases/tag/v3.1.0)

### Added

- [#223](https://github.com/nautobot/pynautobot/issues/223) - Added the ability to access nested attributes for related objects without the need to call `print()` or `full_details()` on the related object first.

### Housekeeping

- [#344](https://github.com/nautobot/pynautobot/issues/344) - Updated all documentation links to use the new docs page.
- [#351](https://github.com/nautobot/pynautobot/issues/351) - Added Python 3.14 to the CI test matrix.
- [#366](https://github.com/nautobot/pynautobot/issues/366) - Updated CI to use Poetry v2.
- [#375](https://github.com/nautobot/pynautobot/issues/375) - Added a favicon to the docs.
- Updated CI matrix to test Nautobot 3.0 instead of the develop branch.
- Removed unit tests as a requirement for the release workflow.
- Updated CI to use `ubuntu-latest` as the default OS.
- Updated the changelog CI branch name requirements.
- Updated the upstream testing workflow to use the latest matrix from the Nautobot repository.
- Updated the version of PostgreSQL used in for testing to 17-alpine.
