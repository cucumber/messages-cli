# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- Upgrade to Java 25.

### Fixed
- Don't generate Choco templates for GitHub Actions.

## [0.4.0] - 2026-12-07
### Added
- Add `pretty` command to write a rich formatting of Cucumber and results.

### Changed
- Strip debug symbols to optimize distribution size ([#41](https://github.com/cucumber/messages-cli/pull/65))

### Fixed
- Tag Chocolatey releases with package name and version.

## [0.3.5] - 2026-09-23
### Changed
- Update dependency `tools.jackson:jackson-bom` to v3.2.2

### Fixed
- Add missing iconUrl for Chocolatey
- Add list of THIRD-PARTY licenses

## [0.3.4] - 2026-04-06
### Fixed
- Fix (more(more(more))) bash completion with Snap

## [0.3.3] - 2026-04-06
### Fixed
- Fix (more(more)) bash completion with Snap

## [0.3.2] - 2026-04-06
### Fixed
- Fix (more) bash completion with Snap

## [0.3.1] - 2026-04-06
### Fixed
- Fix bash completion with Snap

## [0.3.0] - 2026-04-06
### Added
- Support bash completion with Snap

## [0.2.14] - 2026-04-06
### Fixed
- Don't generate Chocolatey release scripts

## [0.2.13] - 2026-04-05
### Fixed
- Fix Chocolatey configuration

## [0.2.12] - 2026-04-05
### Added
- Publish to Chocolatey

## [0.2.11] - 2026-04-05
### Fixed
- Build Snap on ARM64 and AMD64

## [0.2.10] - 2026-04-05
### Fixed
- Fix duplicate Snapcraft file

## [0.2.9] - 2026-04-05
### Added
- Publish ARM64 Snap

## [0.2.8] - 2026-04-05
### Fixed
- Locate Java when launcher script is called through a symlink on OSX

## [0.2.7] - 2026-04-05
### Fixed
- Locate Java when launcher script is called through a symlink on Linux

## [0.2.6] - 2026-04-03
### Fixed
- Fixed publishing to Snap

## [0.2.5] - 2026-04-03
### Added
- Publish to Homebrew

### Fixed
- Add missing debug symbols required for deserialization

## [0.2.4] - 2026-04-03
### Fixed
- Fix Snap command name

## [0.2.3] - 2026-04-03
### Fixed
- Fix release process

## [0.2.2] - 2026-04-03
### Fixed
- Fix Snap distribution base

## [0.2.1] - 2026-04-03
### Changed
- Refactor release process

## [0.2.0] - 2026-04-03
### Added
- Publish as Snap package

### Changed
- Set release version to Java 17 ([#41](https://github.com/cucumber/messages-cli/pull/41))

## [0.1.0] - 2025-12-11
### Changed
- Initial release

[Unreleased]: https://github.com/cucumber/messages-cli/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/cucumber/messages-cli/compare/v0.3.5...v0.4.0
[0.3.5]: https://github.com/cucumber/messages-cli/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/cucumber/messages-cli/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/cucumber/messages-cli/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/cucumber/messages-cli/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/cucumber/messages-cli/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/cucumber/messages-cli/compare/v0.2.14...v0.3.0
[0.2.14]: https://github.com/cucumber/messages-cli/compare/v0.2.13...v0.2.14
[0.2.13]: https://github.com/cucumber/messages-cli/compare/v0.2.12...v0.2.13
[0.2.12]: https://github.com/cucumber/messages-cli/compare/v0.2.11...v0.2.12
[0.2.11]: https://github.com/cucumber/messages-cli/compare/v0.2.10...v0.2.11
[0.2.10]: https://github.com/cucumber/messages-cli/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/cucumber/messages-cli/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/cucumber/messages-cli/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/cucumber/messages-cli/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/cucumber/messages-cli/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/cucumber/messages-cli/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/cucumber/messages-cli/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/cucumber/messages-cli/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/cucumber/messages-cli/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/cucumber/messages-cli/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/cucumber/messages-cli/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/cucumber/messages-cli/compare/1c14a4838e49c7c0b02c09d884b9c783790070f0...v0.1.0
