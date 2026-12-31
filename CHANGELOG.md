# Changelog

## [1.8.6](https://github.com/zackwag/homebridge-somneo/compare/v1.8.5...v1.8.6) (2026-12-31)


### Miscellaneous Chores

* **deps:** bump axios from 1.22.0 to 1.23.0 in the production group ([#96](https://github.com/zackwag/homebridge-somneo/issues/96)) ([33f7ae6](https://github.com/zackwag/homebridge-somneo/commit/33f7ae6bdb12f89b6abe137f4c550fa73a926d86))
* **deps:** bump js-yaml from 3.15.2 to 3.15.3 ([#99](https://github.com/zackwag/homebridge-somneo/issues/99)) ([111ce98](https://github.com/zackwag/homebridge-somneo/commit/111ce988d92a39c95553f530576e19ad86281261))

## [1.8.5](https://github.com/zackwag/homebridge-somneo/compare/v1.8.4...v1.8.5) (2026-12-10)


### Miscellaneous Chores

* **deps:** bump axios from 1.20.0 to 1.22.0 in the production group ([#84](https://github.com/zackwag/homebridge-somneo/issues/84)) ([568e8fd](https://github.com/zackwag/homebridge-somneo/commit/568e8fd6cb503623856b18f85b3ecdef1187a0be))

## [1.8.4](https://github.com/zackwag/homebridge-somneo/compare/v1.8.3...v1.8.4) (2026-12-05)


### Miscellaneous Chores

* **deps-dev:** bump cross-spawn from 7.0.6 to 7.1.2 ([#77](https://github.com/zackwag/homebridge-somneo/issues/77)) ([4aba558](https://github.com/zackwag/homebridge-somneo/commit/4aba5580bd075219e4d16dc394bbd405f4d3f389))
* **deps:** bump follow-redirects from 1.16.1 to 1.16.3 ([#79](https://github.com/zackwag/homebridge-somneo/issues/79)) ([bcc831b](https://github.com/zackwag/homebridge-somneo/commit/bcc831b86ecbbc5f6e83734784f2697bb3bd8740))

## [1.8.3](https://github.com/zackwag/homebridge-somneo/compare/v1.8.2...v1.8.3) (2026-10-20)


### Miscellaneous Chores

* **deps:** bump follow-redirects from 1.16.0 to 1.16.1 ([#75](https://github.com/zackwag/homebridge-somneo/issues/75)) ([224d0cf](https://github.com/zackwag/homebridge-somneo/commit/224d0cf2000572e357d6aa1f6d9ec4dc9ab1f298))

## [1.8.2](https://github.com/zackwag/homebridge-somneo/compare/v1.8.1...v1.8.2) (2026-10-10)


### Miscellaneous Chores

* **deps-dev:** bump handlebars from 4.7.9 to 4.7.10 ([#73](https://github.com/zackwag/homebridge-somneo/issues/73)) ([a7a97b2](https://github.com/zackwag/homebridge-somneo/commit/a7a97b2f5625f99ec9d317b84579db5a49c83cfb))

## [1.8.1](https://github.com/zackwag/homebridge-somneo/compare/v1.8.0...v1.8.1) (2026-10-10)


### Miscellaneous Chores

* drop package name prefix from release tags/titles ([#69](https://github.com/zackwag/homebridge-somneo/issues/69)) ([1bf714c](https://github.com/zackwag/homebridge-somneo/commit/1bf714cdd9f5047e4ed56d452ba05c1c2ed5ce26))

## [1.8.0](https://github.com/zackwag/homebridge-somneo/compare/homebridge-somneo-v1.7.0...homebridge-somneo-v1.8.0) (2026-09-17)


### Features

* support Homebridge 2.0 ([#64](https://github.com/zackwag/homebridge-somneo/issues/64)) ([2cd3935](https://github.com/zackwag/homebridge-somneo/commit/2cd3935c7a7abe20a9949608c000445bb66199da))

## [1.7.0](https://github.com/zackwag/homebridge-somneo/compare/homebridge-somneo-v1.6.4...homebridge-somneo-v1.7.0) (2026-09-17)


### Features

* add wake alarm enable/disable, snooze, and dismiss switches ([#62](https://github.com/zackwag/homebridge-somneo/issues/62)) ([3dfb47b](https://github.com/zackwag/homebridge-somneo/commit/3dfb47b8f7d961fa00536191d2132e7a8c129261))

## [1.6.4](https://github.com/zackwag/homebridge-somneo/compare/homebridge-somneo-v1.6.3...homebridge-somneo-v1.6.4) (2026-09-17)


### Bug Fixes

* correct engines.homebridge minimum to match .onSet/.onGet usage ([#59](https://github.com/zackwag/homebridge-somneo/issues/59)) ([e765674](https://github.com/zackwag/homebridge-somneo/commit/e76567470aea91dc7af9df82953f1937e05d3eab))
* make Somneo clock name a real config default, not a UI placeholder ([#61](https://github.com/zackwag/homebridge-somneo/issues/61)) ([566dfbe](https://github.com/zackwag/homebridge-somneo/commit/566dfbe41e9514aaab985db12a21611c5b17451c))

## [1.6.3](https://github.com/zackwag/homebridge-somneo/compare/homebridge-somneo-v1.6.2...homebridge-somneo-v1.6.3) (2026-09-17)


### Bug Fixes

* await remaining device writes, fix zero-interval polling, and dead-code cleanup ([#55](https://github.com/zackwag/homebridge-somneo/issues/55)) ([4afea69](https://github.com/zackwag/homebridge-somneo/commit/4afea6906cd15363ed58466927ea43b7ef5e0ebb))

## [1.6.2](https://github.com/zackwag/homebridge-somneo/compare/homebridge-somneo-v1.6.1...homebridge-somneo-v1.6.2) (2026-09-17)


### Bug Fixes

* await device writes, patch axios CVEs, modernize CI ([#40](https://github.com/zackwag/homebridge-somneo/issues/40)) ([143f1a7](https://github.com/zackwag/homebridge-somneo/commit/143f1a7e26c9dd8f380b04e83f237c5bdec8ba20))
