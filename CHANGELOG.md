## [3.1.7](https://github.com/mivek/MetarParser/compare/v3.1.6...v3.1.7) (2026-12-15)

## [3.1.6](https://github.com/mivek/MetarParser/compare/v3.1.5...v3.1.6) (2026-12-15)

## [3.1.5](https://github.com/mivek/MetarParser/compare/v3.1.4...v3.1.5) (2026-12-15)

## [3.1.4](https://github.com/mivek/MetarParser/compare/v3.1.3...v3.1.4) (2026-10-27)


### Bug Fixes

* **parser:** accept report modifiers before the delivery time ([#833](https://github.com/mivek/MetarParser/issues/833)) ([c9e0af0](https://github.com/mivek/MetarParser/commit/c9e0af0b59ff9393a13bd8d32113f8dec3a9b291))

## [3.1.3](https://github.com/mivek/MetarParser/compare/v3.1.2...v3.1.3) (2026-10-22)

## [3.1.2](https://github.com/mivek/MetarParser/compare/v3.1.1...v3.1.2) (2026-09-19)


### Bug Fixes

* **build:** restore Java 17 compatibility ([9fc88ec](https://github.com/mivek/MetarParser/commit/9fc88ec1292a95d7e738f32d496218cec0b33940))

## [3.1.1](https://github.com/mivek/MetarParser/compare/v3.1.0...v3.1.1) (2026-08-21)

# [3.1.0](https://github.com/mivek/MetarParser/compare/v3.0.6...v3.1.0) (2026-07-22)


### Features

* **parser:** add structured token-level error metadata to ParseException ([bbf974c](https://github.com/mivek/MetarParser/commit/bbf974c648d1b1d9781557789277f6dfabc067e1))

## [3.0.6](https://github.com/mivek/MetarParser/compare/v3.0.5...v3.0.6) (2026-07-14)

## [3.0.5](https://github.com/mivek/MetarParser/compare/v3.0.4...v3.0.5) (2026-07-09)

## [3.0.4](https://github.com/mivek/MetarParser/compare/v3.0.3...v3.0.4) (2026-07-09)


### Reverts

* Revert "fix(entities): remove Objects.requireNonNull from AbstractTrend constructor" ([b5a7f2e](https://github.com/mivek/MetarParser/commit/b5a7f2e98283d1677dbe44b91fc75c7f2002f274))

## [3.0.3](https://github.com/mivek/MetarParser/compare/v3.0.2...v3.0.3) (2026-07-08)


### Bug Fixes

* **entities:** remove Objects.requireNonNull from AbstractTrend constructor ([71fd80e](https://github.com/mivek/MetarParser/commit/71fd80e0bc2fd006a59fdc90f539485b959f9bed))

## [3.0.2](https://github.com/mivek/MetarParser/compare/v3.0.1...v3.0.2) (2026-07-08)

## [3.0.1](https://github.com/mivek/MetarParser/compare/v3.0.0...v3.0.1) (2026-07-08)

# [3.0.0](https://github.com/mivek/MetarParser/compare/v2.26.6...v3.0.0) (2026-06-15)


* refactor!: remove deprecated methods ([08e8306](https://github.com/mivek/MetarParser/commit/08e8306391f46aa63e519050ab41082a6a59c3c5))


### Bug Fixes

* **commons:** add cleanup method for ThreadLocal to prevent memory leak ([042f0a3](https://github.com/mivek/MetarParser/commit/042f0a3efe3fd495cbf6b219d263bd129cf2d17f))


### BREAKING CHANGES

* Removed all deprecated methods:
- Messages.setLocale(Locale) (since 2.17.0)
- Messages.clearLocale() (since 2.17.0)
- MetarParser.getInstance() (since 2.19.0)
- TAFParser.getInstance() (since 2.19.0)
- RemarkParser.getInstance() (since 2.19.0)
- FMTrendParser.getInstance() (since 2.19.0)
- ProbTrendParser.getInstance() (since 2.19.0)
- TrendValididyParser.getInstance() (since 2.19.0)

Use the constructor directly for parsers. For locale-aware
string lookup, use Messages.getString(Locale, String).

## [2.26.6](https://github.com/mivek/MetarParser/compare/v2.26.5...v2.26.6) (2026-06-01)

## [2.26.5](https://github.com/mivek/MetarParser/compare/v2.26.4...v2.26.5) (2026-05-31)


### Bug Fixes

* **sonar:** fix security issues and correct S5738 suppression ([aa81fff](https://github.com/mivek/MetarParser/commit/aa81fffa96d155a9a8c140226d817421c4e5bcbb))

## [2.26.4](https://github.com/mivek/MetarParser/compare/v2.26.3...v2.26.4) (2026-05-31)


### Bug Fixes

* **sonar:** address SonarCloud code quality issues ([6a356a6](https://github.com/mivek/MetarParser/commit/6a356a6528c4bd251bb6a13ec48894e58054bb75))

## [2.26.3](https://github.com/mivek/MetarParser/compare/v2.26.2...v2.26.3) (2026-05-30)

## [2.26.2](https://github.com/mivek/MetarParser/compare/v2.26.1...v2.26.2) (2026-05-30)

## [2.26.1](https://github.com/mivek/MetarParser/compare/v2.26.0...v2.26.1) (2026-05-30)


### Bug Fixes

* **ci:** add actions:read permission for cross-workflow artifact download ([8d9c5ec](https://github.com/mivek/MetarParser/commit/8d9c5ec403c99f0092f61408163474860beea8bf))
* **ci:** restrict generate-docs to push events and remove dead jacoco path ([125262d](https://github.com/mivek/MetarParser/commit/125262dfe48b47295cecb731b6ebed0c187d1e0c))

# [2.26.0](https://github.com/mivek/MetarParser/compare/v2.25.0...v2.26.0) (2026-05-29)


### Features

* **i18n:** add locale-aware toString() and stateless Messages API ([9c43603](https://github.com/mivek/MetarParser/commit/9c43603c3b11926d4e30cc05bc304f893337b22d))

# [2.25.0](https://github.com/mivek/MetarParser/compare/v2.24.0...v2.25.0) (2026-05-27)


### Features

* add custom user agents when calling external services ([cf0d347](https://github.com/mivek/MetarParser/commit/cf0d34790a67c12308756fa92f6f1dc919c0c698))

# [2.24.0](https://github.com/mivek/MetarParser/compare/v2.23.0...v2.24.0) (2026-04-24)


### Features

* **entities:** add LengthUnit to entities ([c99d57c](https://github.com/mivek/MetarParser/commit/c99d57c2c915a4deb6409d78cbb4c70439fc2924))

# [2.23.0](https://github.com/mivek/MetarParser/compare/v2.22.0...v2.23.0) (2026-04-24)


### Features

* **services:** add WeatherProvider pattern with NOAA and AviationWeather providers ([dba7656](https://github.com/mivek/MetarParser/commit/dba7656c397ff38aad424f76359d4700f12adfcb))

# [2.22.0](https://github.com/mivek/MetarParser/compare/v2.21.2...v2.22.0) (2026-04-23)


### Features

* add missing implementations to parser ([14189a0](https://github.com/mivek/MetarParser/commit/14189a0ebdd3b9d2b62530369ca00e7635c884e6))

## [2.21.2](https://github.com/mivek/MetarParser/compare/v2.21.1...v2.21.2) (2026-04-22)


### Bug Fixes

* **security:** prevent script injection by assigning inputs.commit_hash to env var ([e2fe222](https://github.com/mivek/MetarParser/commit/e2fe22228b5dd6f3dd893ae13d5ce9396b00ea71))

## [2.21.1](https://github.com/mivek/MetarParser/compare/v2.21.0...v2.21.1) (2026-04-22)


### Bug Fixes

* french translation ([9520638](https://github.com/mivek/MetarParser/commit/9520638ca444f9b455f4b0b856f10bf095479919))

# [2.21.0](https://github.com/mivek/MetarParser/compare/v2.20.13...v2.21.0) (2026-04-20)


### Features

* add length unit to RunwayInfo ([45f15fb](https://github.com/mivek/MetarParser/commit/45f15fbe3691dbbfdd1903e57904f5079be779a4))

## [2.20.13](https://github.com/mivek/MetarParser/compare/v2.20.12...v2.20.13) (2026-04-08)


### Bug Fixes

* **parser:** improve runway parsing to properly handle cases when data is only partially provided ([9856a56](https://github.com/mivek/MetarParser/commit/9856a5607dbda3d877779033a96be3ed8b19f20a))

## [2.20.12](https://github.com/mivek/MetarParser/compare/v2.20.11...v2.20.12) (2026-04-06)

## [2.20.11](https://github.com/mivek/MetarParser/compare/v2.20.10...v2.20.11) (2026-04-06)

## [2.20.10](https://github.com/mivek/MetarParser/compare/v2.20.9...v2.20.10) (2026-03-29)

## [2.20.9](https://github.com/mivek/MetarParser/compare/v2.20.8...v2.20.9) (2026-03-29)

## [2.20.8](https://github.com/mivek/MetarParser/compare/v2.20.7...v2.20.8) (2026-03-14)

## [2.20.7](https://github.com/mivek/MetarParser/compare/v2.20.6...v2.20.7) (2026-03-14)

## [2.20.6](https://github.com/mivek/MetarParser/compare/v2.20.5...v2.20.6) (2026-02-22)

## [2.20.5](https://github.com/mivek/MetarParser/compare/v2.20.4...v2.20.5) (2026-02-15)

## [2.20.4](https://github.com/mivek/MetarParser/compare/v2.20.3...v2.20.4) (2026-02-01)

## [2.20.3](https://github.com/mivek/MetarParser/compare/v2.20.2...v2.20.3) (2026-01-04)

## [2.20.2](https://github.com/mivek/MetarParser/compare/v2.20.1...v2.20.2) (2026-01-03)

## [2.20.1](https://github.com/mivek/MetarParser/compare/v2.20.0...v2.20.1) (2025-11-29)


### Bug Fixes

* handle cloud quantity CLR the same way as SKC ([6f54567](https://github.com/mivek/MetarParser/commit/6f5456724a1def58abd34d699af2cadccab239b3))

# [2.20.0](https://github.com/mivek/MetarParser/compare/v2.19.0...v2.20.0) (2025-07-19)


### Features

* deprecate usage of singleton pattern ([86f8f51](https://github.com/mivek/MetarParser/commit/86f8f513055532ac14b55c901aa62e06ff9441f5))

# [2.19.0](https://github.com/mivek/MetarParser/compare/v2.18.1...v2.19.0) (2025-07-11)


### Features

* parse TAF messages without delivery time ([b5ca5c0](https://github.com/mivek/MetarParser/commit/b5ca5c0cc60ca080576f44dbb9ba96d08869df2c))

## [2.18.1](https://github.com/mivek/MetarParser/compare/v2.18.0...v2.18.1) (2025-06-30)


### Bug Fixes

* made the runway visibility ranges integer ([49ba715](https://github.com/mivek/MetarParser/commit/49ba71535d6dc5bfad7f7e6818293153a1b5e944))

# [2.18.0](https://github.com/mivek/MetarParser/compare/v2.17.2...v2.18.0) (2025-06-12)


### Features

* improve performance in AirportSupplier by resolving the provider once in the constructor ([97374b4](https://github.com/mivek/MetarParser/commit/97374b411905efa9f47aac26e17627fc8e79d340))

## [2.17.2](https://github.com/mivek/MetarParser/compare/v2.17.1...v2.17.2) (2025-04-06)


### Bug Fixes

* **WeatherCategoryService:** prevent NPE when the height of a cloud is not set ([dbf3bf8](https://github.com/mivek/MetarParser/commit/dbf3bf84808da80ea09dec14530078300b5cd4ab))

## [2.17.2](https://github.com/mivek/MetarParser/compare/v2.17.1...v2.17.2) (2025-04-06)


### Bug Fixes

* **WeatherCategoryService:** prevent NPE when the height of a cloud is not set ([dbf3bf8](https://github.com/mivek/MetarParser/commit/dbf3bf84808da80ea09dec14530078300b5cd4ab))
