# Template

## [<version>] - <yyyy>-<mm>-<dd>
### Added
- Section

### Changed
- Section

### Deprecated
- Section

### Removed
- Section

### Fixed
- Section

### Security
- Section


# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

## [1.3.2] - 2026-02-13
### Fixed
- Existing versions endpoint was accidentally replaced as part of the rename

## [1.3.1] - 2026-02-13
### Fixed
- jackson-databind and jackson-core libs are not compatible, which makes the npm-manipulator crash

## [1.3.0] - 2026-02-05
## Added
- Add pre/post script execution

### Changed
- NCL-9314 Project renaming

## [1.2.0] - 2025-02-27
## Added
- [NCLSUP-1231] Add an option to replace the community version before apllying the incremental suffix

### Changed
- Switch to JDK 11

## [1.1.1] - 2023-05-18
## Added
- [NCL-7444] Add OpenTelemetry Instrumentation

## [1.1.0] - 2021-07-19
### Added
- [NCL-6169][NCL-6610][NCL-6556] Update DA calls to the changed REST API
- Check if /proc/1/cgroup is readable before trying to open

### Changed
- [NCLSUP-209] Prevent using log file in container

## [1.0.6] - 2020-10-20

### Added
- [NCL-5946] Support version incrementing for semver versioning strategy

### Fixed
- [NCL-5946] Enhance the pre-release regexp

## [1.0.0 - 1.0.5] - 2020-08-28
### Added
- [NCL-5919] Introduce scope manipulator and versioning strategies
- [NCL-5595] Add dependency versions manipulation
- [NCL-4196] Add support for NPM version autoincrement
