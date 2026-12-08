# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Changed
- The package also targets `netstandard2.0` (version 4.7.2), so .NET
  Framework consumers — ZennoPoster's `net48` projects among them — can
  install it; the client builds on all four targets with the same
  behavior, and the ZennoPoster snippets now serialize with the
  client's own `SimpleJson` instead of `System.Text.Json`.

### Added
- PuppeteerSharp reCAPTCHA v2 sample (`DBC_Examples/PuppeteerRecaptchaV2Example.cs`),
  its integration test, the Puppeteer workflow and `PUPPETEER_TESTS.md`.
- ZennoPoster snippets (`DBC_Examples/ZennoPoster/`) with a live test,
  `ZENNOPOSTER_TESTS.md` and a README.

### Fixed
- Verbose is off by default, so tokens are no longer written to stdout unless
  the caller enables it.
- The Playwright reCAPTCHA v2 sample no longer prints the solved token.
- The example project uses Microsoft.Playwright 1.52.0, the same version as
  the test project.

## 4.7.1 - 2026-03-12

### Fixed

- Fixed NuGet package consumption by removing the broken external `SimpleJson` dependency from the published `DeathByCaptcha` package.
- Updated library packaging so required internal JSON sources are compiled into the main assembly.
- Fixed the NuGet Trusted Publishing workflow login configuration to use the correct nuget.org user value.

### Documentation

- Added and corrected the README section for using `DeathByCaptcha` as a NuGet package.
- Updated install snippets and release references to `4.7.1`.

## 4.7.0 - 2026-03-12

### Added

- Added a dedicated test project with unit tests for the core library.
- Added real integration tests for both HTTP and socket API clients.
- Added `.env.sample` for local integration test credentials.
- Added GitHub Actions workflows for unit tests, basic integration tests, and coverage reporting.
- Added separate CI badges for unit tests on `net6.0`, `net8.0`, and `net10.0`.
- Added a published Shields-compatible coverage badge endpoint payload.

### Changed

- Modernized the main library and examples to SDK-style .NET projects.
- Updated supported target frameworks to `net6.0`, `net8.0`, and `net10.0`.
- Centralized shared build and version properties in `Directory.Build.props`.
- Set the repository version to `4.7.0`.
- Updated the public client version string to `DBC/.NET v4.7.0`.
- Made `dotnet` CLI the canonical build and test workflow.
- Consolidated .NET documentation into the main `README.md`.

### Fixed

- Fixed Linux HTTP response decoding when the API returns the non-standard `charset=utf8` token.
- Fixed multiple example project compilation issues during the modernization work.
- Improved testability of transport code without breaking public signatures.

### Security

- Removed the global certificate validation bypass pattern.
- Added per-instance control for accepting any server certificate in the HTTP client.

### CI and Quality

- Increased automated coverage of the core library beyond the requested threshold.
- Included both HTTP and socket transports in test coverage instead of excluding critical paths.
- Added optional gating for expensive full integration workflows through `DBC_INTEGRATION_FULL=true`.

### Documentation

- Added a structured documentation index to `README.md`.
- Documented local and CI test execution flows.
- Clarified that the old Mono build path is deprecated and removed.
