# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] - 2026-12-04

### Changed

- `t.Skip` inside `allure.Step` now propagates, skipping the parent test.

## [1.5.0] - 2026-10-04

### Added

- `Layer` method added to specify a test layer.

### Changed

- Updated testo to the latest version.
- Go version bumped to `1.25`.

## [1.4.0] - 2026-07-15

### Changed

- Automatically set package name as `package` label.

### Fixed

- Fixed a bug when `WithExcluded` option would not affect generation of `Before & After All` pseudo-tests.

## [1.3.0] - 2026-06-22

### Added

- Reports for timed-out tests and hooks enabled with `WithTimeout` option.
- Option `WithGroupHooks` to configure `BeforeAll` & `AfterAll` hooks groupping in reports.

## [1.2.2] - 2026-06-18

### Fixed

- Fixed a bug when trimmed attachments could produce side-effects for passed slices.

## [1.2.1] - 2026-06-03

### Fixed

- Fixed failed statuses not showing for `BeforeAll` & `AfterAll` hooks.

## [1.2.0] - 2026-05-28

### Added

- Expose `MaxAttachmentSize` for reflection.

### Fixed

- Defer setting parameters for assertions to avoid side-effects.

## [1.1.0] - 2026-05-26

### Added

- An option `WithMaxAttachmentSize` to limit a size of large attachments by trimming them.

## [1.0.3] - 2026-05-26

### Fixed

- Fixed incorrect timings for tests when other plugins would call `Parallel()` in `BeforeEach` hook.

## [1.0.2] - 2026-05-21

### Added

- Support for sub-suites.

## [1.0.1] - 2026-05-20

### Fixed

- Fixed data race when running parallel tests.
- Correctly trim `#00`-like suffixes from full name.

## [1.0.0] - 2026-05-13

### Added

- Initial stable version.

[1.6.0]: https://github.com/ozontech/testo-allure/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/ozontech/testo-allure/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/ozontech/testo-allure/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/ozontech/testo-allure/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/ozontech/testo-allure/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/ozontech/testo-allure/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/ozontech/testo-allure/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ozontech/testo-allure/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/ozontech/testo-allure/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/ozontech/testo-allure/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/ozontech/testo-allure/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/ozontech/testo-allure/releases/tag/v1.0.0
