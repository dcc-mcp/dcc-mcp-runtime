# Changelog

## [0.3.1](https://github.com/dcc-mcp/dcc-mcp-runtime/compare/v0.3.0...v0.3.1) (2026-12-29)


### Bug Fixes

* **ci:** update vx-just-toolchain reusable workflow to vx-org/vx ([#12](https://github.com/dcc-mcp/dcc-mcp-runtime/issues/12)) ([f4407bb](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/f4407bbcaa44b91dc0f21e151bcb63227f80e22a)), closes [#13](https://github.com/dcc-mcp/dcc-mcp-runtime/issues/13)

## [0.3.0](https://github.com/dcc-mcp/dcc-mcp-runtime/compare/v0.2.1...v0.3.0) (2026-12-18)


### Features

* verify staged runtime bundles before launch planning ([f9186c5](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/f9186c5d64e58e9cde58fc2b2908667e02faf73d))


### Bug Fixes

* align Figma adapter fixture with Core 0.22.2 baseline ([8478aea](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/8478aea618555106a1191be7f574c553493bdef9))
* align Figma fixture core range with runtime baseline ([71ccb06](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/71ccb06ce0acfebc65679df8078ff21abb7457d5))
* keep Figma example manifest faithful to its pinned wheel ([05f46c5](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/05f46c5e702dca164ed8c74c8d54ae3a5622449d))


### Documentation

* clarify bundled runtime distribution evidence ([414f9e0](https://github.com/dcc-mcp/dcc-mcp-runtime/commit/414f9e0b7edfe0a5354888859bfe5cf3bed61f53))

## [0.2.1](https://github.com/dcc-mcp/dcc-mcp-runtime/compare/v0.2.0...v0.2.1) (2026-12-15)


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
