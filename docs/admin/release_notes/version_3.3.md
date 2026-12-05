# v3.3 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v3.3.0](https://github.com/nautobot/pynautobot/releases/tag/v3.3.0)

### Added

- [#416](https://github.com/nautobot/pynautobot/issues/416) - Added `Api.rate_limit` and `RequestError.rate_limit` to expose the Nautobot 3.3 rate limit budget, request cost, and `Retry-After` information.
- [#416](https://github.com/nautobot/pynautobot/issues/416) - Added `RetriesExhaustedError`, raised when the configured `retries` are used up, which keeps the final response so its status code and headers can be read.

### Fixed

- [#416](https://github.com/nautobot/pynautobot/issues/416) - Fixed the HTTP status code and headers being lost when the configured `retries` were exhausted, such as on Nautobot 3.3 rate limiting responses.

### Dependencies

- [#416](https://github.com/nautobot/pynautobot/issues/416) - Raised the minimum `urllib3` version to 1.26.0, the first release that supports the `allowed_methods` retry option pynautobot uses.
- [#417](https://github.com/nautobot/pynautobot/issues/417) - Changed the minimum supported Python version to 3.11.

### Housekeeping

- [#410](https://github.com/nautobot/pynautobot/issues/410) - Excluded the condition presets endpoint from the extras app directory test.
- Updated GitHub Actions to their latest versions.
