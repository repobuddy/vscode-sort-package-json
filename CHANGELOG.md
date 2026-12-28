# vscode-sort-package-json

## 1.7.0

### Minor Changes

- 46d5bf6: Update the bundled `sort-package-json` from 3 to 4. It now also sorts the `typescript` field and the keys of `allowScripts`. A workspace that depends on `sort-package-json` still uses its own copy.
- 49cec07: Require VS Code 1.101 or newer. Sorting needs Node 22, which older VS Code versions do not ship.

### Patch Changes

- 46d5bf6: Point the homepage, issue, and repository links at `repobuddy/vscode-sort-package-json`, and leave the repository's workflow and agent folders out of the package.

## 1.6.2 ([compare](https://github.com/unional/vscode-sort-package-json/compare/v1.6.1...v1.6.2)) (2026-05-17)


### Bug Fixes

* migrate ESLint config to flat config for v10 ([0339da9](https://github.com/unional/vscode-sort-package-json/commit/0339da93394ac5f5aa0f93cf377397c95fee39b1))

## [1.6.1](https://github.com/unional/vscode-sort-package-json/compare/v1.6.0...v1.6.1) (2026-05-17)


### Bug Fixes

* **deps:** replace dependency read-pkg-up with read-package-up ^11.0.0 ([766b038](https://github.com/unional/vscode-sort-package-json/commit/766b038518bec33bf4df6d195a365bd58594d8f5))
* update import to use read-package-up API ([4a956e6](https://github.com/unional/vscode-sort-package-json/commit/4a956e6760a60457a1fee764165bdc525ab5f6a8))

# [1.6.0](https://github.com/unional/vscode-sort-package-json/compare/v1.5.4...v1.6.0) (2026-05-17)


### Features

* update sort-package-json to 3.6.1 ([383f6ae](https://github.com/unional/vscode-sort-package-json/commit/383f6ae4e9acca3070c0a2d3f41ab77cf135134e))

## [1.5.4](https://github.com/unional/vscode-sort-package-json/compare/v1.5.3...v1.5.4) (2025-07-14)


### Bug Fixes

* change warning message to console log ([#109](https://github.com/unional/vscode-sort-package-json/issues/109)) ([6ee1633](https://github.com/unional/vscode-sort-package-json/commit/6ee16332b2412e54c26befc584afddf2fbb6c2e4))

## [1.5.3](https://github.com/unional/vscode-sort-package-json/compare/v1.5.2...v1.5.3) (2025-07-13)


### Bug Fixes

* releasing on Open VSX ([aeee435](https://github.com/unional/vscode-sort-package-json/commit/aeee435a5f9fe05ab9b5288872e6a47d5658493a))

## [1.5.2](https://github.com/unional/vscode-sort-package-json/compare/v1.5.1...v1.5.2) (2024-03-29)


### Bug Fixes

* add icon ([43bb8e9](https://github.com/unional/vscode-sort-package-json/commit/43bb8e9a6592992917c24cb40f61b83bc056c38a))

## [1.5.1](https://github.com/unional/vscode-sort-package-json/compare/v1.5.0...v1.5.1) (2024-03-29)


### Bug Fixes

* indent based  on the editor option ([0153110](https://github.com/unional/vscode-sort-package-json/commit/0153110743b1ac99100a59fbaf028d4a2e9343d6))
* main ref ([26b1e67](https://github.com/unional/vscode-sort-package-json/commit/26b1e6736b75f27fcb2695e7c5b34b768d95532c))
* return type of getSortFn ([19e7914](https://github.com/unional/vscode-sort-package-json/commit/19e7914a734370ef4f7bbe73c102c81b82d8807b))
* use tabSize ([bf28ec0](https://github.com/unional/vscode-sort-package-json/commit/bf28ec0cc9ced250faf368e3d5f89dfe0d86d591))

# [1.5.0](https://github.com/unional/vscode-sort-package-json/compare/v1.4.4...v1.5.0) (2023-04-15)


### Features

* show command only for package.json ([e24bb84](https://github.com/unional/vscode-sort-package-json/commit/e24bb8414223b5ae207da74a27a53cd86c315689))

## [1.4.4](https://github.com/unional/vscode-sort-package-json/compare/v1.4.3...v1.4.4) (2023-04-15)


### Bug Fixes

* re-release as 1.4.4 ([cfbac6a](https://github.com/unional/vscode-sort-package-json/commit/cfbac6a386b83696374b659f0b3ae55948f7a8d5))

# Change Log

All notable changes to the "vscode-sort-package-json" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

- Initial release
