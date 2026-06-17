# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Restructure the README into a user guide and technical reference.

## [0.1.0] - 2026-05-23

### Added
- Initial release.
- npm package metadata and installation docs for `pi install npm:@mjakl/pi-kagi-api`.
- `kagi_search` tool using the official Kagi Search API.
- `kagi_extract` tool using the official Kagi Extract API for markdown page extraction.
- API key configuration via `KAGI_API_KEY`.
- API key configuration file at Pi's agent config directory: `kagi-api.json`.
- `/kagi-api-login` command for interactive API key setup.
