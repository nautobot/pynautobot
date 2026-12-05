# v2.6 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier release notes start -->
## [v2.6.6](https://github.com/nautobot/pynautobot/releases/tag/v2.6.6)

### Changed

- [#336](https://github.com/nautobot/pynautobot/issues/336) - Changed multiple model fields to properly parse as JSON instead of a separate Record object.

### Fixed

- [#335](https://github.com/nautobot/pynautobot/issues/335) - Fixed `local_config_context_data` field parsing for all applicable models.

### Dependencies

- [#334](https://github.com/nautobot/pynautobot/issues/334) - Updated packaging dependency to allow for version 23.2 or later.

### Documentation

- Added documentation for testing locally and overriding values in the development docker-compose.yml file.

## [v2.6.5](https://github.com/nautobot/pynautobot/releases/tag/v2.6.5)

### Fixed

- [#322](https://github.com/nautobot/pynautobot/issues/322) - Fixed the serialization of model fields that are lists of choices to return just the values.

## [v2.6.4](https://github.com/nautobot/pynautobot/releases/tag/v2.6.4)

### Added

- [#304](https://github.com/nautobot/pynautobot/issues/304) - Added job_name kwarg when calling Job.run().

### Fixed

- [#322](https://github.com/nautobot/pynautobot/issues/322) - Fixed parsing choices for fields that are a list of choices.

### Documentation

- [#304](https://github.com/nautobot/pynautobot/issues/304) - Updated documention on Jobs with new examples and v2 syntax.
- [#313](https://github.com/nautobot/pynautobot/issues/313) - Added example to documentation showing how to assign an IP address to an interface.

## [v2.6.3](https://github.com/nautobot/pynautobot/releases/tag/v2.6.3)

### Fixed

- [#302](https://github.com/nautobot/pynautobot/issues/302) - Fixed poetry failing to install pynautobot in the development docker image.
- [#307](https://github.com/nautobot/pynautobot/issues/307) - Fixed documentation for the update() method on Endpoint and added type enforcement.
- [#309](https://github.com/nautobot/pynautobot/issues/309) - Fixed JobsEndpoint.run_and_wait() to properly compare the job status as a string to determine if the job is complete.

### Documentation

- Updated the copyright documentation footer.

### Housekeeping

- [#301](https://github.com/nautobot/pynautobot/issues/301) - Replaced black, bandit, flake8 and pydocstyle with ruff.
- [#303](https://github.com/nautobot/pynautobot/issues/303) - Added Python 3.13 to the CI test matrix.
- Consolidated all release notes into a single page for easier searchability and a more streamlined release process.

## [v2.6.2](https://github.com/nautobot/pynautobot/releases/tag/v2.6.2)

### Fixed

- [#295](https://github.com/nautobot/pynautobot/issues/295) - Fixed `parameters` not being parsed correctly for secrets.

### Housekeeping

- [#276](https://github.com/nautobot/pynautobot/issues/276) - Fixed and enabled pylint.
- [#292](https://github.com/nautobot/pynautobot/issues/292) - Fixed mkdocs auto build for CI.
- [#294](https://github.com/nautobot/pynautobot/issues/294) - Use direct import from stdlib instead of requests re-export.

## [v2.6.1](https://github.com/nautobot/pynautobot/releases/tag/v2.6.1)

### Fixed

- [#287](https://github.com/nautobot/pynautobot/issues/287) - Fixed napalm_args not being parsed correctly for platforms.

### Documentation

- [#285](https://github.com/nautobot/pynautobot/issues/285) - Added compatibility matrix for support with Nautobot.

### Housekeeping

- [#283](https://github.com/nautobot/pynautobot/issues/283) - Fixed the release workflow.

## [v2.6.0](https://github.com/nautobot/pynautobot/releases/tag/v2.6.0)

### Added

- [#32](https://github.com/nautobot/pynautobot/issues/32) - Added a `run_and_wait` method to run a Job and wait for it to complete.
- [#263](https://github.com/nautobot/pynautobot/issues/263) - Added support for the Wireless app and endpoints.

### Housekeeping

- [#273](https://github.com/nautobot/pynautobot/issues/273) - Added the towncrier library to dev dependencies to help generate release notes.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Added support for the `invoke.yml` configuration file.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Updated `invoke tests` to clean up after itself to be able to run idempotently.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Changed the CI matrix to only test the latest stable version of Nautobot for normal PRs.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Disabled CI from running on branch push.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Added a CI workflow to be able to run tests on a branch manually.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Changed the tests to clone the nautobot devicetype-library instead of netbox.
- [#275](https://github.com/nautobot/pynautobot/issues/275) - Changed the clone directory of the devicetype-library to use a temporary directory when running in docker.
- [#278](https://github.com/nautobot/pynautobot/issues/278) - Removed the check for changelog fragments during the Manual Tests workflow.
