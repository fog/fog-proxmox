# Changelog

## [1.1.1](https://github.com/fog/fog-proxmox/compare/v1.1.0...v1.1.1) (2026-12-02)


### Bug Fixes

* Fixes NilClass error if nic values are not available ([91ff21c](https://github.com/fog/fog-proxmox/commit/91ff21cf4f27bf4f585bbef1b9297569104f694f))
* Fixes User-token authentication ([#168](https://github.com/fog/fog-proxmox/issues/168)) ([6ee4fe1](https://github.com/fog/fog-proxmox/commit/6ee4fe1a37a8774c2aff89895b2292a0d2729759)), closes [#167](https://github.com/fog/fog-proxmox/issues/167)

## [1.1.0](https://github.com/fog/fog-proxmox/compare/v1.0.0...v1.1.0) (2026-10-21)


### Features

* Add hotplug support ([#158](https://github.com/fog/fog-proxmox/issues/158)) ([0745f60](https://github.com/fog/fog-proxmox/commit/0745f6013003af9d0b1ec7304749a5c52038fa62))
* Add VirtIO RNG device support ([#160](https://github.com/fog/fog-proxmox/issues/160)) ([a31b9d3](https://github.com/fog/fog-proxmox/commit/a31b9d39927d82b2db9da6c1889b9fd556905b5c))


### Bug Fixes

* ISO upload task polling ([3dc3c31](https://github.com/fog/fog-proxmox/commit/3dc3c31fe8cd72fc719954917dad39afa6b08ebd))

## [1.0.0](https://github.com/fog/fog-proxmox/compare/v0.16.2...v1.0.0) (2026-09-14)


### ⚠ BREAKING CHANGES

* Add support for ISO uploads via Proxmox API ([#148](https://github.com/fog/fog-proxmox/issues/148))

### Features

* Add support for ISO uploads via Proxmox API ([#148](https://github.com/fog/fog-proxmox/issues/148)) ([396d08c](https://github.com/fog/fog-proxmox/commit/396d08c573feceda8443072d2c76cffd3c2a4918))


### Bug Fixes

* RuboCop extra spacing offenses ([#149](https://github.com/fog/fog-proxmox/issues/149)) ([9a303bc](https://github.com/fog/fog-proxmox/commit/9a303bc03a3d5049ded43d3ad1fa6ea79febd43e))


### Miscellaneous Chores

* allow major releases before 1.0 ([#156](https://github.com/fog/fog-proxmox/issues/156)) ([0752d55](https://github.com/fog/fog-proxmox/commit/0752d55fcfa0628c452c3bc7d7a137e341c8da4a))

## [0.16.2](https://github.com/fog/fog-proxmox/compare/v0.16.1...v0.16.2) (2026-08-12)


### Bug Fixes

* Use Ruby version 3.0 instead of 3.1 in order to package in foreman-packaging. ([#146](https://github.com/fog/fog-proxmox/issues/146)) ([987ecc8](https://github.com/fog/fog-proxmox/commit/987ecc812402c1174a87dc086dd3e05842204617))

## [0.16.1](https://github.com/fog/fog-proxmox/compare/v0.16.0...v0.16.1) (2026-08-11)


### Bug Fixes

* Replace deprecated Proxmox pool endpoints to support nested pools ([#135](https://github.com/fog/fog-proxmox/issues/135)) ([e2bc584](https://github.com/fog/fog-proxmox/commit/e2bc584cd2b2156282bb7fe1dd41bc66b6fe9c55))

## [0.16.0](https://github.com/fog/fog-proxmox/compare/v0.15.4...v0.16.0) (2026-02-18)


### ⚠ BREAKING CHANGES

* Add query as optional param to request method ([#127](https://github.com/fog/fog-proxmox/issues/127))

### Bug Fixes

* Add query as optional param to request method ([#127](https://github.com/fog/fog-proxmox/issues/127)) ([e1ea7be](https://github.com/fog/fog-proxmox/commit/e1ea7be08d7550676972fa12bc7299af454ee46e))

## [0.15.4](https://github.com/fog/fog-proxmox/compare/v0.15.3...v0.15.4) (2026-02-06)


### Bug Fixes

* Update README ([1854a21](https://github.com/fog/fog-proxmox/commit/1854a215204cd1e42c984b3886206c73bfa3ddf8))

## [0.15.3](https://github.com/fog/fog-proxmox/compare/v0.15.2...v0.15.3) (2026-01-22)


### Bug Fixes

* Add query params instead of body params to support purge option ([dca9c29](https://github.com/fog/fog-proxmox/commit/dca9c294a64d68598436c53172860b72afd3eb89)), closes [#119](https://github.com/fog/fog-proxmox/issues/119)

## [0.15.2](https://github.com/fog/fog-proxmox/compare/v0.15.1...v0.15.2) (2025-08-06)


### Miscellaneous Chores

* release 0.15.2 ([#116](https://github.com/fog/fog-proxmox/issues/116)) ([d460740](https://github.com/fog/fog-proxmox/commit/d46074059cc48e0951109850904b8bc6a030da81))

## [0.15.1](https://github.com/fog/fog-proxmox/compare/v0.15.0...v0.15.1) (2025-02-25)


### Bug Fixes

* Fixes EOF OpenSSL error in Proxmox connection ([#102](https://github.com/fog/fog-proxmox/issues/102)) ([ac8b0e1](https://github.com/fog/fog-proxmox/commit/ac8b0e11a39da6b19703b4f4507edf19486899ba))

## [0.15.0](https://github.com/fog/fog-proxmox/compare/v0.14.0...v0.15.0) (2022-12-01)


### Features

* :sparkles: memory unit is Mb and disk size is Gb ([c5410b5](https://github.com/fog/fog-proxmox/commit/c5410b5c79ed59a89bb4f0f2188613cbcc6a8f11))
