# Changelog

All notable changes to the ANTICREDITS desktop application will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.9] - 2026-08-23

### Added
- Auto-scroll to active account on load.
- Re-link and retry logic directly from generic error states.
- 3-step visual guide for Onboarding empty state.
- Dynamic Pro License badge connecting to the license validation route.

### Changed
- Display relative time (e.g. "2 min ago") for last synced prominence on Account Details.
- Enforced branch protection rules and CI/CD pipelines in `gemini-prototype`.
- Refactored `CoolingDownChart` component and strict prop typing.

### Fixed
- Replaced `.filter().length > 0` with `.some()` in Accounts list for cleaner arrays.
- Handled Next.js `middleware` to `proxy` deprecation warning.
