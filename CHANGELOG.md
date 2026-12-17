# Changelog

## [0.2.2](https://github.com/Flagsmith/flagsmith-sql-flag-engine/compare/v0.2.1...v0.2.2) (2026-12-17)


### CI

* Add explicit GITHUB_TOKEN permissions to workflows ([#32](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/32)) ([66e90da](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/66e90da9d843d9b59a7646fcce94ca3777076e4e))
* Migrate coverage reporting from cobertura-action to Codecov ([#34](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/34)) ([e9f5136](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/e9f5136f41748259cbf7ff7b51849420b873e158))
* Publish from a protected environment and pin actions ([#33](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/33)) ([6d9f41e](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/6d9f41ee06760c2064b4028d13dd552aee2c2ae9))


### Dependency Updates

* Update dependency semver to v3.1.3 [SECURITY] ([#30](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/30)) ([b8df480](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/b8df480de130bc2547440fd338487826d721a4db))
* Update dependency urllib3 to v2.8.0 [SECURITY] ([#31](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/31)) ([24318f0](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/24318f02992e3487a5d74321900329530765cbab))


### Other

* Use the shared Renovate preset ([#28](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/28)) ([c552757](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/c552757821f5263caa0961653fee9d28b7a07eb8))

## [0.2.1](https://github.com/Flagsmith/flagsmith-sql-flag-engine/compare/v0.2.0...v0.2.1) (2026-11-06)


### CI

* track engine-test-data semver tags via Renovate ([#22](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/22)) ([dab0ce0](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/dab0ce0dfa3766ecc47ae8e460ad4cff8e0aa4ea))


### Dependency Updates

* bump certifi and uv to distrust compromised eMudhra CAs ([#27](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/27)) ([40a8fcc](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/40a8fcc40fe63bc561de20dc66677da76701d31f))
* update dependency engine-test-data to v3.10.0 ([#24](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/24)) ([94a0113](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/94a01135072a2be69248f0bc1670711b4fd319e8))

## [0.2.0](https://github.com/Flagsmith/flagsmith-sql-flag-engine/compare/v0.1.3...v0.2.0) (2026-07-02)


### Features

* Bind segment values as query parameters ([#20](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/20)) ([dc5ae0d](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/dc5ae0d3c291ab3fbed16dd433ea9e142812cf54))

## [0.1.3](https://github.com/Flagsmith/flagsmith-sql-flag-engine/compare/v0.1.2...v0.1.3) (2026-07-01)


### Bug Fixes

* **translator:** % Split over a trait folds to FALSE without an identity context ([#18](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/18)) ([31a4958](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/31a4958810f9f0d4d33e5cdfb6dcc848e2208314))

## [0.1.2](https://github.com/Flagsmith/flagsmith-sql-flag-engine/compare/v0.1.1...v0.1.2) (2026-06-30)


### Bug Fixes

* **translator:** % Split without explicitly provided identity context translate to `FALSE` ([#16](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/16)) ([78cbd1a](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/78cbd1a36cc28f8e4c1bdf0b136112c6a257c489))

## [0.1.1](https://github.com/Flagsmith/flagsmith-sql-flag-engine/compare/v0.1.0...v0.1.1) (2026-05-27)


### Bug Fixes

* Segment rule with no conditions or nested rules crashes translation ([#14](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/14)) ([f909d67](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/f909d67e1e20be825dad3921bcaad3c9c100f69f))

## 0.1.0 (2026-05-20)


### Features

* SQL translator with ClickHouse dialect ([#1](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/1)) ([3a6a175](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/3a6a175c99ba284afa2da3a9804c8b130d23e67c))


### CI

* add PyPI publishing workflow and release-please config ([#10](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/10)) ([695717a](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/695717abca640cd32d0240af6c8ea02c511b2b0c))


### Other

* Clear `.release-please-manifest.json` content ([#12](https://github.com/Flagsmith/flagsmith-sql-flag-engine/issues/12)) ([c14267a](https://github.com/Flagsmith/flagsmith-sql-flag-engine/commit/c14267a8bf7243f1d41062bf6a3dc4659551642c))
