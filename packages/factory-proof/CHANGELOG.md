# Changelog

## [0.4.1](https://github.com/os-factory/factory-commits/compare/factory-proof-v0.4.0...factory-proof-v0.4.1) (2026-12-15)

### Features

* **spec:** proof stores other than git notes, and what a signature proves ([#20](https://github.com/os-factory/factory-commits/issues/20)) ([c62f7fe](https://github.com/os-factory/factory-commits/commit/c62f7fe13f7d5abac04fe054387b5d9437f79ab1))

### Bug Fixes

* a statement for another tree or commit no longer fails verify ([#22](https://github.com/os-factory/factory-commits/issues/22)) ([3a951d3](https://github.com/os-factory/factory-commits/commit/3a951d378967d608e189e5e884d00990c4094358)), closes [#21](https://github.com/os-factory/factory-commits/issues/21)

## [0.4.0](https://github.com/os-factory/factory-commits/compare/factory-proof-v0.3.0...factory-proof-v0.4.0) (2026-12-03)

### Features

* git factory sync, and setup fetches notes into a tracking ref ([#19](https://github.com/os-factory/factory-commits/issues/19)) ([635a83e](https://github.com/os-factory/factory-commits/commit/635a83e331daae72c1bd6e810f855b09e38b2887)), closes [#18](https://github.com/os-factory/factory-commits/issues/18)

## [0.3.0](https://github.com/os-factory/factory-commits/compare/factory-proof-v0.2.0...factory-proof-v0.3.0) (2026-12-02)

### Features

* carried proofs across patch-identical rebases ([#17](https://github.com/os-factory/factory-commits/issues/17)) ([a355dcd](https://github.com/os-factory/factory-commits/commit/a355dcdf50ec1717ef6f0c95f5bb5309504454f0)), closes [os-factory/har#575](https://github.com/os-factory/har/issues/575)

## [0.2.0](https://github.com/os-factory/factory-commits/compare/factory-proof-v0.1.0...factory-proof-v0.2.0) (2026-11-23)

### ⚠ BREAKING CHANGES

* statements with environment.trust "local" or "ci" no longer
validate. Producers must write "self-reported" or "independent".

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### Features

* rename trust values to self-reported/independent and document limitations ([#13](https://github.com/os-factory/factory-commits/issues/13)) ([e20bb0e](https://github.com/os-factory/factory-commits/commit/e20bb0effb6d73662ee803dfe1a8541839572f24))

## 0.1.0

- First release of `@osfactory/factory-proof`, the reference implementation of Factory Commits v0.1: the library and the `git factory` command (published manually; later versions are cut by semantic-release).
