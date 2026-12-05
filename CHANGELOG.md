# Changelog

## [0.2.1](https://github.com/dcc-mcp/dcc-mcp-runtime/compare/v0.2.0...v0.2.1) (2026-12-05)


### Bug Fixes

* correct CLI alias and pin Ubuntu runner for Python 3.9 ([cee9c1a](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/cee9c1a79dbc477c691df423e34586b914114739))


### Documentation

* standardize CLI install path and core baseline ([4c0590a](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/4c0590a6788b51a4bc2a9eb1374ddc1a7a235925))

## [0.2.0](https://github.com/dcc-mcp/dcc-mcp-runtime/compare/v0.1.0...v0.2.0) (2026-09-12)


### Features

* route OBS through shared runtime ([42dc3e7](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/42dc3e7950309280edc215662d5793601f68de87))

## 0.1.0

- Initial shared external-adapter runtime contract.
- Added manifest validation, capability handshake, install-plan lifecycle, and
  PyOxidizer packaging scaffold.
- Added migration entrypoints for Adobe, CapCut, and OBS.

This first release is a prerelease scaffold. Runtime and adapter signatures,
wheel hashes, and final PyOxidizer binaries must be populated before a stable
production release.
