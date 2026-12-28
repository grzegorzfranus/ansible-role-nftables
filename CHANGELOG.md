# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.1.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v4.1.1...v4.1.2) (2026-12-28)


### Dependencies

* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.2 in the minor-and-patch group ([#130](https://github.com/grzegorzfranus/ansible-role-nftables/issues/130)) ([0542756](https://github.com/grzegorzfranus/ansible-role-nftables/commit/05427561b255ef60cfd454e23561a7da5334840a))

## [4.1.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v4.1.0...v4.1.1) (2026-12-25)


### Bug Fixes

* **rules:** accept interface names with their own quotes ([#128](https://github.com/grzegorzfranus/ansible-role-nftables/issues/128)) ([7c7e6fb](https://github.com/grzegorzfranus/ansible-role-nftables/commit/7c7e6fb931c524ec59c2c5062c222e2b9128311e))

## [4.1.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v4.0.2...v4.1.0) (2026-12-25)


### Features

* **reboot:** add a switch for the automatic reboot ([#125](https://github.com/grzegorzfranus/ansible-role-nftables/issues/125)) ([e16e415](https://github.com/grzegorzfranus/ansible-role-nftables/commit/e16e4150becbe13b62b03f1dc1de92aa31a5ebe4))

## [4.0.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v4.0.1...v4.0.2) (2026-12-25)


### Bug Fixes

* **nftables:** confirm every host on its own and support Amazon Linux 2023 ([#119](https://github.com/grzegorzfranus/ansible-role-nftables/issues/119)) ([03955a2](https://github.com/grzegorzfranus/ansible-role-nftables/commit/03955a2be38243a767674292a0c0cc59f141d535))

## [4.0.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v4.0.0...v4.0.1) (2026-12-25)


### Dependencies

* **deps:** bump raven-actions/actionlint from 2.2.0 to 2.3.0 in the minor-and-patch group ([#114](https://github.com/grzegorzfranus/ansible-role-nftables/issues/114)) ([b42df75](https://github.com/grzegorzfranus/ansible-role-nftables/commit/b42df75cce05f8a4c9d78b85f14813dca4788f61))

## [4.0.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.3.3...v4.0.0) (2026-12-25)


### ⚠ BREAKING CHANGES

* **nftables:** load rulesets reliably, roll back lockouts and support EL 10 ([#116](https://github.com/grzegorzfranus/ansible-role-nftables/issues/116))

### Features

* **nftables:** load rulesets reliably, roll back lockouts and support EL 10 ([#116](https://github.com/grzegorzfranus/ansible-role-nftables/issues/116)) ([279ab99](https://github.com/grzegorzfranus/ansible-role-nftables/commit/279ab9989703d2e60c8303d3d0859d96a565c27c))

## [3.3.3](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.3.2...v3.3.3) (2026-10-19)


### CI/CD

* **release:** delete the release PR's CI run before the Merge Check Gate status ([#111](https://github.com/grzegorzfranus/ansible-role-nftables/issues/111)) ([#112](https://github.com/grzegorzfranus/ansible-role-nftables/issues/112)) ([8352b68](https://github.com/grzegorzfranus/ansible-role-nftables/commit/8352b68b1cfecaec5474d312960ca48a29c6d1d3))

## [3.3.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.3.1...v3.3.2) (2026-10-18)


### Documentation

* **readme:** describe the current CI and release pipelines ([#108](https://github.com/grzegorzfranus/ansible-role-nftables/issues/108)) ([#109](https://github.com/grzegorzfranus/ansible-role-nftables/issues/109)) ([5ad3668](https://github.com/grzegorzfranus/ansible-role-nftables/commit/5ad3668196755713d2e79663c2a0a060415371c4))

## [3.3.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.3.0...v3.3.1) (2026-10-18)


### CI/CD

* **workflows:** align Dependabot, release and CI workflows with github-workflows ([#105](https://github.com/grzegorzfranus/ansible-role-nftables/issues/105)) ([#106](https://github.com/grzegorzfranus/ansible-role-nftables/issues/106)) ([2f3712a](https://github.com/grzegorzfranus/ansible-role-nftables/commit/2f3712a752f0342e5e319cb180b98075a1baf047))

## [3.3.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.2.0...v3.3.0) (2026-10-14)


### Features

* **nftables:** evaluate user-defined forward rules before Docker-aware bridge accepts ([#103](https://github.com/grzegorzfranus/ansible-role-nftables/issues/103)) ([dcf76b7](https://github.com/grzegorzfranus/ansible-role-nftables/commit/dcf76b7a512848d7ed3e8f5e71a00c181805fa96))

## [3.2.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.1.1...v3.2.0) (2026-09-29)


### Features

* **nftables:** preserve foreign tables on service stop and reload ([#97](https://github.com/grzegorzfranus/ansible-role-nftables/issues/97)) ([e7249df](https://github.com/grzegorzfranus/ansible-role-nftables/commit/e7249df1a3b1cc961b4fcf01f3a6f1ca3bf98653))

## [3.1.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.1.0...v3.1.1) (2026-09-29)


### Miscellaneous

* **platforms:** drop Debian 11 (end of LTS 2026-08-31) ([#99](https://github.com/grzegorzfranus/ansible-role-nftables/issues/99)) ([2b8429f](https://github.com/grzegorzfranus/ansible-role-nftables/commit/2b8429f8dc2c7d2e3419a6840b364b9d85e49275))

## [3.1.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.0.1...v3.1.0) (2026-09-01)


### Features

* **nftables:** make config file backups configurable ([#93](https://github.com/grzegorzfranus/ansible-role-nftables/issues/93)) ([#94](https://github.com/grzegorzfranus/ansible-role-nftables/issues/94)) ([52ee37b](https://github.com/grzegorzfranus/ansible-role-nftables/commit/52ee37b8ac76c3d19943eb4b2a5779e9fa66d30e))

## [3.0.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v3.0.0...v3.0.1) (2026-08-28)


### Miscellaneous

* **role:** align variable comments, template layout and fact gathering with role standard ([#91](https://github.com/grzegorzfranus/ansible-role-nftables/issues/91)) ([1766259](https://github.com/grzegorzfranus/ansible-role-nftables/commit/17662591bb1e6a0df460d18ca2f90fb561890d94))

## [3.0.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.4.2...v3.0.0) (2026-08-28)


### ⚠ BREAKING CHANGES

* **validation:** specify rule element fields and enforce port ranges ([#88](https://github.com/grzegorzfranus/ansible-role-nftables/issues/88))

### Features

* **validation:** specify rule element fields and enforce port ranges ([#88](https://github.com/grzegorzfranus/ansible-role-nftables/issues/88)) ([427a100](https://github.com/grzegorzfranus/ansible-role-nftables/commit/427a100b67d510ebef7cc95fee33490c94c8bd23))

## [2.4.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.4.1...v2.4.2) (2026-08-28)


### Miscellaneous

* **repo:** align repository scaffolding and README structure with the role standard ([#84](https://github.com/grzegorzfranus/ansible-role-nftables/issues/84)) ([61bf1b7](https://github.com/grzegorzfranus/ansible-role-nftables/commit/61bf1b723214097b4f8d273d3a87fbb5c1f876ae))

## [2.4.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.4.0...v2.4.1) (2026-08-27)


### Bug Fixes

* block IPv6 when nftables_ipv6_enabled is false and log the real chain policy ([#81](https://github.com/grzegorzfranus/ansible-role-nftables/issues/81)) ([448a0d7](https://github.com/grzegorzfranus/ansible-role-nftables/commit/448a0d748c2ef620b8e6501f78005516c394f14e))

## [2.4.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.3.0...v2.4.0) (2026-08-18)


### Features

* **logrotate:** make dateformat configurable ([#78](https://github.com/grzegorzfranus/ansible-role-nftables/issues/78)) ([a147724](https://github.com/grzegorzfranus/ansible-role-nftables/commit/a1477247fd203f5da83bc70850e89db50b1b1c0b))

## [2.3.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.2.3...v2.3.0) (2026-08-17)


### Features

* **nat:** add nat output chain, optional IPv6 rules, and standardize reboot ([#74](https://github.com/grzegorzfranus/ansible-role-nftables/issues/74)) ([#75](https://github.com/grzegorzfranus/ansible-role-nftables/issues/75)) ([b5deda4](https://github.com/grzegorzfranus/ansible-role-nftables/commit/b5deda43faa794f15cd07519094e486ecf959f1c))

## [2.2.3](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.2.2...v2.2.3) (2026-08-16)


### Documentation

* **readme:** correct variable types, defaults and clean task comments ([#71](https://github.com/grzegorzfranus/ansible-role-nftables/issues/71)) ([#72](https://github.com/grzegorzfranus/ansible-role-nftables/issues/72)) ([f63cb06](https://github.com/grzegorzfranus/ansible-role-nftables/commit/f63cb0643dbb97db541943bd6572a839ab16f607))

## [2.2.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.2.1...v2.2.2) (2026-08-16)


### Bug Fixes

* **assert:** empty example rule defaults and close validation gaps ([#68](https://github.com/grzegorzfranus/ansible-role-nftables/issues/68)) ([#69](https://github.com/grzegorzfranus/ansible-role-nftables/issues/69)) ([5684351](https://github.com/grzegorzfranus/ansible-role-nftables/commit/5684351c8c5adfa2022258cf18eec0658676a8d7))

## [2.2.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.2.0...v2.2.1) (2026-08-16)


### Bug Fixes

* **tasks:** apply bool filters, rename internal registers and remove dead retries ([#65](https://github.com/grzegorzfranus/ansible-role-nftables/issues/65)) ([#66](https://github.com/grzegorzfranus/ansible-role-nftables/issues/66)) ([2723fd3](https://github.com/grzegorzfranus/ansible-role-nftables/commit/2723fd36e554285dc2b418b416352b66bc9d0e26))

## [2.2.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.12...v2.2.0) (2026-08-16)


### Features

* **platforms:** add Ubuntu 26.04 and Debian 13 support ([#62](https://github.com/grzegorzfranus/ansible-role-nftables/issues/62)) ([#63](https://github.com/grzegorzfranus/ansible-role-nftables/issues/63)) ([fac685c](https://github.com/grzegorzfranus/ansible-role-nftables/commit/fac685c8da7896bc47d974126d93b5af99dcf65e))

## [2.1.12](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.11...v2.1.12) (2026-08-16)


### Code Refactoring

* finalize metadata, defaults documentation and template parameters ([#59](https://github.com/grzegorzfranus/ansible-role-nftables/issues/59)) ([#60](https://github.com/grzegorzfranus/ansible-role-nftables/issues/60)) ([7ef371e](https://github.com/grzegorzfranus/ansible-role-nftables/commit/7ef371e2a3a85eedafbdb146ca6048ffe26f67a6))

## [2.1.11](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.10...v2.1.11) (2026-08-16)


### Code Refactoring

* **tasks:** align file headers and assertion messages with role conventions ([#56](https://github.com/grzegorzfranus/ansible-role-nftables/issues/56)) ([#57](https://github.com/grzegorzfranus/ansible-role-nftables/issues/57)) ([4f8114a](https://github.com/grzegorzfranus/ansible-role-nftables/commit/4f8114a4fe97938aba7bde64b28422af2cb4ba43))

## [2.1.10](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.9...v2.1.10) (2026-08-16)


### Bug Fixes

* **assert:** validate rule fields, redirect targets and document reboot variables ([#53](https://github.com/grzegorzfranus/ansible-role-nftables/issues/53)) ([#54](https://github.com/grzegorzfranus/ansible-role-nftables/issues/54)) ([863d22e](https://github.com/grzegorzfranus/ansible-role-nftables/commit/863d22ede8af47af0bcc03be61c59dc4de303e32))

## [2.1.9](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.8...v2.1.9) (2026-08-16)


### Bug Fixes

* **rules:** allow mandatory ICMPv6 control messages and repair cluster rule rendering ([#50](https://github.com/grzegorzfranus/ansible-role-nftables/issues/50)) ([#51](https://github.com/grzegorzfranus/ansible-role-nftables/issues/51)) ([c4faa95](https://github.com/grzegorzfranus/ansible-role-nftables/commit/c4faa955922076a66c9493cb33e178ded7a858fe))

## [2.1.8](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.7...v2.1.8) (2026-08-16)


### Tests

* **molecule:** add cluster and security-rules scenario ([#47](https://github.com/grzegorzfranus/ansible-role-nftables/issues/47)) ([#48](https://github.com/grzegorzfranus/ansible-role-nftables/issues/48)) ([2d28b09](https://github.com/grzegorzfranus/ansible-role-nftables/commit/2d28b09dad3b7d00a0c620d1c6135793b05cb056))

## [2.1.7](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.6...v2.1.7) (2026-08-16)


### Documentation

* sync README and Galaxy metadata with role behaviour ([#44](https://github.com/grzegorzfranus/ansible-role-nftables/issues/44)) ([#45](https://github.com/grzegorzfranus/ansible-role-nftables/issues/45)) ([dff7157](https://github.com/grzegorzfranus/ansible-role-nftables/commit/dff7157f7135c390bcebfccbd13137fb56a607a4))

## [2.1.6](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.5...v2.1.6) (2026-08-16)


### Documentation

* **templates:** correct misleading inline comments in base rules template ([#41](https://github.com/grzegorzfranus/ansible-role-nftables/issues/41)) ([#42](https://github.com/grzegorzfranus/ansible-role-nftables/issues/42)) ([9d28063](https://github.com/grzegorzfranus/ansible-role-nftables/commit/9d2806314226ed2254f9416ce99827ca47cdff5d))

## [2.1.5](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.4...v2.1.5) (2026-08-16)


### Bug Fixes

* **defaults:** use RFC 5737 documentation addresses in examples ([#38](https://github.com/grzegorzfranus/ansible-role-nftables/issues/38)) ([#39](https://github.com/grzegorzfranus/ansible-role-nftables/issues/39)) ([55d71bd](https://github.com/grzegorzfranus/ansible-role-nftables/commit/55d71bdf7abac456df3d394944e5fb0ea7cffebf))

## [2.1.4](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.3...v2.1.4) (2026-08-16)


### Code Refactoring

* **vars:** prefix internal variables with double underscore ([#35](https://github.com/grzegorzfranus/ansible-role-nftables/issues/35)) ([#36](https://github.com/grzegorzfranus/ansible-role-nftables/issues/36)) ([e5210d3](https://github.com/grzegorzfranus/ansible-role-nftables/commit/e5210d3efa51c6c03340ee105f5fe21544e8a9fd))

## [2.1.3](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.2...v2.1.3) (2026-08-16)


### Bug Fixes

* **tasks:** add explicit states, template backups and logrotate validation ([#32](https://github.com/grzegorzfranus/ansible-role-nftables/issues/32)) ([#33](https://github.com/grzegorzfranus/ansible-role-nftables/issues/33)) ([7604609](https://github.com/grzegorzfranus/ansible-role-nftables/commit/7604609562bb5fd67e2143b386dc6b8b4ce5931e))

## [2.1.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.1...v2.1.2) (2026-08-16)


### Bug Fixes

* **templates:** render valid matchers for protocol-only and NAT rules ([#29](https://github.com/grzegorzfranus/ansible-role-nftables/issues/29)) ([#30](https://github.com/grzegorzfranus/ansible-role-nftables/issues/30)) ([41fb172](https://github.com/grzegorzfranus/ansible-role-nftables/commit/41fb17290b12451c8205b3651426115795ca5d65))

## [2.1.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.1.0...v2.1.1) (2026-08-16)


### Bug Fixes

* **reboot:** remove spurious reboot trigger and namespace reboot variables ([#26](https://github.com/grzegorzfranus/ansible-role-nftables/issues/26)) ([#27](https://github.com/grzegorzfranus/ansible-role-nftables/issues/27)) ([70e0d6f](https://github.com/grzegorzfranus/ansible-role-nftables/commit/70e0d6f7bbd586499d0a43c481b974a8c1a90d9f))

## [2.1.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.0.2...v2.1.0) (2026-08-16)


### Features

* **meta:** add declarative argument specifications ([#23](https://github.com/grzegorzfranus/ansible-role-nftables/issues/23)) ([#24](https://github.com/grzegorzfranus/ansible-role-nftables/issues/24)) ([dae8fdd](https://github.com/grzegorzfranus/ansible-role-nftables/commit/dae8fdd0270f0364533d2f1411dfc4e9817212cf))

## [2.0.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.0.1...v2.0.2) (2026-08-16)


### Bug Fixes

* **rules:** stop dropping IPv6 traffic in inet filter table ([#20](https://github.com/grzegorzfranus/ansible-role-nftables/issues/20)) ([#21](https://github.com/grzegorzfranus/ansible-role-nftables/issues/21)) ([1a06fc4](https://github.com/grzegorzfranus/ansible-role-nftables/commit/1a06fc48d5d64a3dd24e2ca9e80e90e8768d1b8a))

## [2.0.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v2.0.0...v2.0.1) (2026-08-16)


### Bug Fixes

* **assert:** remove always-true guards from variable validation ([#17](https://github.com/grzegorzfranus/ansible-role-nftables/issues/17)) ([#18](https://github.com/grzegorzfranus/ansible-role-nftables/issues/18)) ([56063ac](https://github.com/grzegorzfranus/ansible-role-nftables/commit/56063ac9dd37fcf8c1870c0955d0e1702703560f))

## [2.0.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.7.2...v2.0.0) (2026-08-15)


### ⚠ BREAKING CHANGES

* **tasks:** drive execution with prefixed tags instead of nftables_role_action ([#14](https://github.com/grzegorzfranus/ansible-role-nftables/issues/14)) (#15)

### Code Refactoring

* **tasks:** drive execution with prefixed tags instead of nftables_role_action ([#14](https://github.com/grzegorzfranus/ansible-role-nftables/issues/14)) ([#15](https://github.com/grzegorzfranus/ansible-role-nftables/issues/15)) ([1ca34d5](https://github.com/grzegorzfranus/ansible-role-nftables/commit/1ca34d54880ce286dba2b3818823adc502663769))

## [1.7.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.7.1...v1.7.2) (2026-08-15)


### Bug Fixes

* correct NAT rule rendering for logging and inet tables ([#12](https://github.com/grzegorzfranus/ansible-role-nftables/issues/12)) ([514608e](https://github.com/grzegorzfranus/ansible-role-nftables/commit/514608e124edea0fa91b8f6dc5381e0c81fe7b3f))

## [1.7.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.7.0...v1.7.1) (2026-08-15)


### CI/CD

* restore yamllint settings required by ansible-lint ([#8](https://github.com/grzegorzfranus/ansible-role-nftables/issues/8)) ([0b42565](https://github.com/grzegorzfranus/ansible-role-nftables/commit/0b4256589950df627a766f2c7f9d243f8ff458d5))

## [1.7.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.6.0...v1.7.0) (2026-08-15)


### Features

* support interface matching in user-defined input and output rules ([#7](https://github.com/grzegorzfranus/ansible-role-nftables/issues/7)) ([2a1a045](https://github.com/grzegorzfranus/ansible-role-nftables/commit/2a1a04598b57d9283953a7721b8f6919f42744e7))

## [1.6.0](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.5.2...v1.6.0) (2026-08-15)


### Features

* add docker-aware firewall mode ([#5](https://github.com/grzegorzfranus/ansible-role-nftables/issues/5)) ([3ecd3a5](https://github.com/grzegorzfranus/ansible-role-nftables/commit/3ecd3a56362e05e9324a8cf2e1580066e78703e1))

## [1.5.2](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.5.1...v1.5.2) (2026-08-14)


### Documentation

* restructure README to standard section layout ([#3](https://github.com/grzegorzfranus/ansible-role-nftables/issues/3)) ([3803f0d](https://github.com/grzegorzfranus/ansible-role-nftables/commit/3803f0de15b96042aa43397fed0f00ff9af13c83))

## [1.5.1](https://github.com/grzegorzfranus/ansible-role-nftables/compare/v1.5.0...v1.5.1) (2026-08-14)


### CI/CD

* modernize repository automation and configs ([#1](https://github.com/grzegorzfranus/ansible-role-nftables/issues/1)) ([4a347dc](https://github.com/grzegorzfranus/ansible-role-nftables/commit/4a347dc79abab8f9ee744cdf1c4b249e067fecd8))

## [1.5.0] - 2025-11-30

### Fixed 🔧
- Fix Ansible 2.20 compatibility: assertion for user-defined rules counter field now returns proper boolean instead of string from regex match
- Update conditional logic in `assert.yml` to use `select('equalto', 'bool')` pattern for type validation
- Fix Ansible 2.24 deprecation warnings: replace top-level fact variables with `ansible_facts['...']` format across all task files, handlers, and molecule tests

### Changed 🔄
- Remove emojis from all task and handler names for cleaner output and better log parsing
- Minimum Ansible version bumped to 2.20 compatibility

---

## [1.4.0] - 2025-08-13
### Added ✅
- CHANGELOG introduced and aligned with core rules.

### Changed 🔄
- Replace shell-based reboot with `ansible.builtin.reboot` and `wait_for_connection` using numeric defaults.
- Modernize ACL service restart to `ansible.builtin.service` and shorten pause.
- Fix handler notify name to match existing handler: `Restart nftables service`.
- Add emojis to all task and handler names for consistent, readable task output.
- Update assertion tasks to include clear success/failure messages and emojis, matching house style.
- README: align supported OS list with `meta/main.yml` (remove Oracle Linux).

### Fixed 🔧
- Ensure consistent handler names and Ansible builtins usage across tasks.
- Add listening handler aliases to match notify names after emoji changes.
- Fix nft rules validation when only `port` is provided by defaulting L4 protocol to `tcp` in `user_defined.rules.j2`.

### Removed ❌
- Async shell-based service restart in ACL block.

---

## [1.3.1] - 2024-01-01
### Added ✅
- Previous minor improvements and documentation updates.
