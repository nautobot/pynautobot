# v2.3 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v2.3.0](https://github.com/nautobot/pynautobot/releases/tag/v2.3.0)

### Added

- [#213](https://github.com/nautobot/pynautobot/issues/213) - Added the ability to retrieve App endpoints via `dir`
- [#214](https://github.com/nautobot/pynautobot/issues/214) - Added support for seeing and modifying notes on all models
- [#217](https://github.com/nautobot/pynautobot/issues/217) - Added the ability to provide custom limit and offset parameters
- [#233](https://github.com/nautobot/pynautobot/issues/233) - Added the ability to run saved GraphQL queries

### Documentation Updates

- [#218](https://github.com/nautobot/pynautobot/issues/218) - Fixed documentation examples for working with prefixes

### Changed

- [#224](https://github.com/nautobot/pynautobot/issues/224) - Changed the `Termination.__str__ ` method to return the display field
- [#240](https://github.com/nautobot/pynautobot/issues/240) - Changed the `.all()` method to accept the same kwargs as `.filter()`, essentially making them redundant of each other
- [#243](https://github.com/nautobot/pynautobot/issues/243) - Updated urllib3 dependency to v2

### Housekeeping    

- [#220](https://github.com/nautobot/pynautobot/issues/220) - Added Python 3.12 to test matrix
