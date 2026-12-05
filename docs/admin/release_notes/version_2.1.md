# v2.1 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v2.1.1](https://github.com/nautobot/pynautobot/releases/tag/v2.1.1)

### Fixed

- [#173](https://github.com/nautobot/pynautobot/issues/173) - Fixes for authentication change in Nautobot.

## [v2.1.0](https://github.com/nautobot/pynautobot/releases/tag/v2.1.0)

### Added

- [#163](https://github.com/nautobot/pynautobot/issues/163) - Adds `Endpoint.delete` method for bulk deleting of records
- [#165](https://github.com/nautobot/pynautobot/issues/165) - Adds `Endpoint.update` method for bulk updating of records

### Fixed

- [#162](https://github.com/nautobot/pynautobot/issues/162) - Corrects signature of `RODetailEndpoint.create` to provide a proper error that it is not implemented when using `api_version`
