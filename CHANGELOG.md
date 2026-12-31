# Changelog

## [0.7.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.6.3...rendobar-v0.7.0) (2026-12-31)


### Features

* add a client option so packages built on the SDK attribute their own traffic ([#30](https://github.com/rendobar/rendobar-python/issues/30)) ([d4545c0](https://github.com/rendobar/rendobar-python/commit/d4545c01fe63be7bedf7e176d7541ae2f7f2936d))

## [0.6.3](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.6.2...rendobar-v0.6.3) (2026-12-28)


### Bug Fixes

* regenerate from the published spec ([#27](https://github.com/rendobar/rendobar-python/issues/27)) ([1f87acb](https://github.com/rendobar/rendobar-python/commit/1f87acb6b66458cf5318df3dec310974bff6d11a))

## [0.6.2](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.6.1...rendobar-v0.6.2) (2026-12-25)


### Bug Fixes

* regenerate from the published spec ([#25](https://github.com/rendobar/rendobar-python/issues/25)) ([a462f2a](https://github.com/rendobar/rendobar-python/commit/a462f2a0abb83d2cccfc2a29ace6ab85aa02884c))

## [0.6.1](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.6.0...rendobar-v0.6.1) (2026-12-24)


### Bug Fixes

* regenerate from the published spec ([#23](https://github.com/rendobar/rendobar-python/issues/23)) ([4be01d2](https://github.com/rendobar/rendobar-python/commit/4be01d2dba056964015efdb7b7e9e737004171ad))

## [0.6.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.5.0...rendobar-v0.6.0) (2026-12-18)


### Features

* regenerate from the published spec ([#13](https://github.com/rendobar/rendobar-python/issues/13)) ([e36f902](https://github.com/rendobar/rendobar-python/commit/e36f902298aec999e9a06d685c8fc662d497ea8a))

## [0.5.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.4.1...rendobar-v0.5.0) (2026-12-18)


### Features

* add the API's newer error codes ([#18](https://github.com/rendobar/rendobar-python/issues/18)) ([242efce](https://github.com/rendobar/rendobar-python/commit/242efceefdeb97d8d186af26ff4af523836eab96))

## [0.4.1](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.4.0...rendobar-v0.4.1) (2026-12-18)


### Performance Improvements

* let the API hold job wait polls ([#15](https://github.com/rendobar/rendobar-python/issues/15)) ([3b37533](https://github.com/rendobar/rendobar-python/commit/3b37533781953c478cb00db75d9be2630f8a3dac))

## [0.4.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.3.0...rendobar-v0.4.0) (2026-12-07)


### Features

* regenerate from the published spec and add status() ([#9](https://github.com/rendobar/rendobar-python/issues/9)) ([4eb9903](https://github.com/rendobar/rendobar-python/commit/4eb99035cc3d565f19f1292bc1d1ffd3f1d8cdb8))

## [0.3.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.2.0...rendobar-v0.3.0) (2026-11-29)


### Features

* regenerate from the published spec for the CPU core and GPU card limits ([#7](https://github.com/rendobar/rendobar-python/issues/7)) ([74715be](https://github.com/rendobar/rendobar-python/commit/74715bec41b65e56c23e15537606d0d6a52a4003))

## [0.2.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.1.0...rendobar-v0.2.0) (2026-11-29)


### Features

* name the Max plan in PlanName ([#4](https://github.com/rendobar/rendobar-python/issues/4)) ([d45fe05](https://github.com/rendobar/rendobar-python/commit/d45fe050fafbeebc0c225aee15edb8ea1b9e5edc))

## [0.1.0](https://github.com/rendobar/rendobar-python/compare/rendobar-v0.1.0...rendobar-v0.1.0) (2026-11-22)


### Features

* LangChain and CrewAI agent tools, jobs.schema() ([83f0b5e](https://github.com/rendobar/rendobar-python/commit/83f0b5e58a49ba965bc90433508a180560e668a1))
* own retries, one error hierarchy, UnknownJob on every job call ([872bb9d](https://github.com/rendobar/rendobar-python/commit/872bb9dc340dfc3d8aaf2018870cf7d1a87e93d8))
* Rendobar Python SDK ([fec0818](https://github.com/rendobar/rendobar-python/commit/fec0818d513cb91184c5eddbbb1575a8967a67d2))


### Bug Fixes

* a rate-limited submit hands the agent its idempotency key ([5564d8a](https://github.com/rendobar/rendobar-python/commit/5564d8a6e6196aed69620444dbad4dcba1e92735))
* agent run_job never invites a duplicate billed job ([ba89d1c](https://github.com/rendobar/rendobar-python/commit/ba89d1c95753c13d5d0d7d1bff31886bda294140))
* keep the UnknownJob fallback typed for pyright ([76f608c](https://github.com/rendobar/rendobar-python/commit/76f608c27adac3cd9bedd3ab41d9f790634159df))
* refuse a blank webhook secret and never raise on a non-hex signature ([579faba](https://github.com/rendobar/rendobar-python/commit/579fabafbef8ada5cab57bb4f29e2e6f50a9c286))
* typed results, README corrections and clearer errors ([#3](https://github.com/rendobar/rendobar-python/issues/3)) ([e70a1c3](https://github.com/rendobar/rendobar-python/commit/e70a1c36d0607a72571d1428976a182d2fb88ea0))


### Documentation

* README matches the retry policy, error hierarchy, lifecycle and UnknownJob ([35503e7](https://github.com/rendobar/rendobar-python/commit/35503e7170ae3d18eef678827dcd9d3e053c27e2))
* tested FastAPI and Django examples ([c7df263](https://github.com/rendobar/rendobar-python/commit/c7df263bed007371684efc1565ecdfde84eb1c94))
