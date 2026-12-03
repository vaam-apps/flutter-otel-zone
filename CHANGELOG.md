# Changelog

## [0.8.3](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.8.2...v0.8.3) (2026-12-03)


### Documentation

* plain-language pass on the site's pages ([#71](https://github.com/vaam-apps/flutter-otel-zone/issues/71)) ([b0ccf67](https://github.com/vaam-apps/flutter-otel-zone/commit/b0ccf6720a1e2c15ef9cdeb6666faf5a67746f32))
* tiny pages, a small arc42 and a short README ([#69](https://github.com/vaam-apps/flutter-otel-zone/issues/69)) ([896d9bc](https://github.com/vaam-apps/flutter-otel-zone/commit/896d9bce690ce66739bca74454c85ae007961931))


### Build System

* pin the local toolchain with mise, checked against CI ([#72](https://github.com/vaam-apps/flutter-otel-zone/issues/72)) ([b9fb17b](https://github.com/vaam-apps/flutter-otel-zone/commit/b9fb17bbade85a47313cfd1719e1caf121c378d0))

## [0.8.2](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.8.1...v0.8.2) (2026-10-21)


### Documentation

* add a VitePress documentation site with the vaam-apps Material 3 theme ([#67](https://github.com/vaam-apps/flutter-otel-zone/issues/67)) ([8b9b29c](https://github.com/vaam-apps/flutter-otel-zone/commit/8b9b29cb2dad7637214d3087b958c8ffe9ba1092))

## [0.8.1](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.8.0...v0.8.1) (2026-10-18)


### Bug Fixes

* queued logs are flushed when the app is hidden, so a web tab sends them ([#66](https://github.com/vaam-apps/flutter-otel-zone/issues/66)) ([dfdc070](https://github.com/vaam-apps/flutter-otel-zone/commit/dfdc070e2fbc1a8bb627193b1e96818608af38bb)), closes [#64](https://github.com/vaam-apps/flutter-otel-zone/issues/64)
* runGuarded runs its body on the web ([#63](https://github.com/vaam-apps/flutter-otel-zone/issues/63)) ([4de651d](https://github.com/vaam-apps/flutter-otel-zone/commit/4de651d53d6b1c759c1e8edc7977a0eb000104c5))

## [0.8.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.7.0...v0.8.0) (2026-10-17)


### Features

* **deps:** go_router 18 through otel_go_router 0.3.1 and the dartastic rc.4 line ([#62](https://github.com/vaam-apps/flutter-otel-zone/issues/62)) ([8a72fc4](https://github.com/vaam-apps/flutter-otel-zone/commit/8a72fc4162f6426951176d40c490389f77385647))


### Documentation

* fespalier names the screen at the commit, before the page is built ([#61](https://github.com/vaam-apps/flutter-otel-zone/issues/61)) ([fd9ec26](https://github.com/vaam-apps/flutter-otel-zone/commit/fd9ec26464a286afe3dd1047055651e9ba9fd7eb))
* onScreen arrives in fespalier 0.19.0, after the page's first frame ([#59](https://github.com/vaam-apps/flutter-otel-zone/issues/59)) ([d8b1e0c](https://github.com/vaam-apps/flutter-otel-zone/commit/d8b1e0cdeb04c45c96542aadd1eaf21200330c14))

## [0.7.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.6.0...v0.7.0) (2026-10-15)


### Features

* setCrashScreen names the screen a native crash or ANR happened on ([#57](https://github.com/vaam-apps/flutter-otel-zone/issues/57)) ([91cf632](https://github.com/vaam-apps/flutter-otel-zone/commit/91cf632b6e4241c918012c1d1881fe617b9d453c))


### Continuous Integration

* keep the crash harness's host records on every run and free its memory first ([#55](https://github.com/vaam-apps/flutter-otel-zone/issues/55)) ([20b8ac6](https://github.com/vaam-apps/flutter-otel-zone/commit/20b8ac69cc8a8c1122fdf3a1c737cad19c28024e))
* pin the Android emulator to 37.1.11 for the crash harness ([#52](https://github.com/vaam-apps/flutter-otel-zone/issues/52)) ([39e6ef6](https://github.com/vaam-apps/flutter-otel-zone/commit/39e6ef60b89288f29fc04023569f63cf2e228df5))
* wait out the uninstall before the crash harness reinstalls ([#54](https://github.com/vaam-apps/flutter-otel-zone/issues/54)) ([c1ec6c6](https://github.com/vaam-apps/flutter-otel-zone/commit/c1ec6c692904572f9f09cd1d666be102cc3db3af))

## [0.6.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.5.0...v0.6.0) (2026-10-08)


### Features

* setEndUser stamps enduser.id on spans and log records ([#51](https://github.com/vaam-apps/flutter-otel-zone/issues/51)) ([ba4bdbd](https://github.com/vaam-apps/flutter-otel-zone/commit/ba4bdbd58425e162e49c6fdee128c91051d1f24f))


### Bug Fixes

* cap dartastic_opentelemetry_api below 1.0.0-rc.4 ([#49](https://github.com/vaam-apps/flutter-otel-zone/issues/49)) ([3269827](https://github.com/vaam-apps/flutter-otel-zone/commit/32698278993253ec034e4a3e8aab3105b5978864))

## [0.5.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.4.0...v0.5.0) (2026-09-30)


### Features

* cap the telemetry spool in bytes with spoolMaxBytes ([#47](https://github.com/vaam-apps/flutter-otel-zone/issues/47)) ([32dd931](https://github.com/vaam-apps/flutter-otel-zone/commit/32dd931f2656856397358ed2c057a625f4df178f))

## [0.4.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.3.1...v0.4.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* spans no longer carry `riverpod.provider.argument` unless `riverpodObserver(recordArguments: true)` is passed.

### Features

* spoolDirectory accepts a Future, so the README's path_provider example compiles ([#39](https://github.com/vaam-apps/flutter-otel-zone/issues/39)) ([cbb0662](https://github.com/vaam-apps/flutter-otel-zone/commit/cbb0662846a43405c853a7d98786d025019fbfc4)), closes [#38](https://github.com/vaam-apps/flutter-otel-zone/issues/38)


### Bug Fixes

* redact covers spans, and riverpodObserver() drops provider arguments by default ([#44](https://github.com/vaam-apps/flutter-otel-zone/issues/44)) ([97c7966](https://github.com/vaam-apps/flutter-otel-zone/commit/97c79664305f635949c54693ead17831451e5dc1))


### Continuous Integration

* scope the crash harness's log reads to a launch, not to a clear ([#43](https://github.com/vaam-apps/flutter-otel-zone/issues/43)) ([05c7d97](https://github.com/vaam-apps/flutter-otel-zone/commit/05c7d97a494526a67085f17c66d3544c2425824d))

## [0.3.1](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.3.0...v0.3.1) (2026-09-29)


### Bug Fixes

* deliver a recovered native crash once when the activity is relaunched ([#37](https://github.com/vaam-apps/flutter-otel-zone/issues/37)) ([c316df7](https://github.com/vaam-apps/flutter-otel-zone/commit/c316df7909cd53c592511b58873c436c2dd904ee))
* skip the native-crash drain on desktop ([#34](https://github.com/vaam-apps/flutter-otel-zone/issues/34)) ([9b2c9f0](https://github.com/vaam-apps/flutter-otel-zone/commit/9b2c9f08b559e21bfba5501e6c38259394e14f08)), closes [#33](https://github.com/vaam-apps/flutter-otel-zone/issues/33)
* tag native crash records with the build that crashed ([#32](https://github.com/vaam-apps/flutter-otel-zone/issues/32)) ([91ea4ec](https://github.com/vaam-apps/flutter-otel-zone/commit/91ea4ec36aee29e639681fbdadb4e3e8269da6b2))

## [0.3.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.2.0...v0.3.0) (2026-09-29)


### Features

* capture iOS crashes and hangs from MetricKit and uncaught NSExceptions ([#25](https://github.com/vaam-apps/flutter-otel-zone/issues/25)) ([5f03183](https://github.com/vaam-apps/flutter-otel-zone/commit/5f031836f634aa37338dbfba9a4b65791d3bb212))
* capture JVM crashes with a chained uncaught-exception handler ([#23](https://github.com/vaam-apps/flutter-otel-zone/issues/23)) ([1bf0060](https://github.com/vaam-apps/flutter-otel-zone/commit/1bf0060dc78f9080ef65fe6a800b6577d58b4f71))
* drain native crash reports into the spool on start ([#22](https://github.com/vaam-apps/flutter-otel-zone/issues/22)) ([0f9d35d](https://github.com/vaam-apps/flutter-otel-zone/commit/0f9d35dc6cfd9d862115059e6afd004d25ebfbcc))
* read ApplicationExitInfo past a watermark on the next launch ([#26](https://github.com/vaam-apps/flutter-otel-zone/issues/26)) ([928a941](https://github.com/vaam-apps/flutter-otel-zone/commit/928a941fb7d36908dd6cbffe48dfde3431eba42c))
* scrub every exported record with OtelZoneConfig.redact ([#19](https://github.com/vaam-apps/flutter-otel-zone/issues/19)) ([ba13ff7](https://github.com/vaam-apps/flutter-otel-zone/commit/ba13ff705f26b4dbd8f311f0100e38afd2ff7bc0))
* spool refused log batches to disk and replay them on start ([#21](https://github.com/vaam-apps/flutter-otel-zone/issues/21)) ([99f79b8](https://github.com/vaam-apps/flutter-otel-zone/commit/99f79b80d3a803d013620d13937fdd5b8dd0fc3f))


### Bug Fixes

* report each uncaught Dart error once and flush before background ([#18](https://github.com/vaam-apps/flutter-otel-zone/issues/18)) ([baa4bbf](https://github.com/vaam-apps/flutter-otel-zone/commit/baa4bbf7debdcf64bdcf7dc2d3daa096902b60ce))
* spool before sending, drain crashes off the start path, and carry OTLP headers everywhere ([#29](https://github.com/vaam-apps/flutter-otel-zone/issues/29)) ([14ef644](https://github.com/vaam-apps/flutter-otel-zone/commit/14ef6444a2b87f459f3c7d32a6478c71f3ecd516))


### Tests

* crash harness and emulator tests for native capture ([#30](https://github.com/vaam-apps/flutter-otel-zone/issues/30)) ([a9a08ba](https://github.com/vaam-apps/flutter-otel-zone/commit/a9a08ba6f16ba172eeb76520c70a2a7387be9b1d))


### Continuous Integration

* compile and test the plugin's Kotlin on every pull request ([#24](https://github.com/vaam-apps/flutter-otel-zone/issues/24)) ([0bd7183](https://github.com/vaam-apps/flutter-otel-zone/commit/0bd7183e8518c59ced33250ee8c6e8c9be2df705))

## [0.2.0](https://github.com/vaam-apps/flutter-otel-zone/compare/v0.1.0...v0.2.0) (2026-09-21)


### Features

* one Talker, one OpenTelemetry SDK, one guarded zone ([77b27b9](https://github.com/vaam-apps/flutter-otel-zone/commit/77b27b9c7f35a933ab3de2898e208093c2904f25))
