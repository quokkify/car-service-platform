# Changelog

## [1.4.3](https://github.com/quokkify/car-service-platform/compare/v1.4.2...v1.4.3) (2026-12-15)

<!-- project-toolkit:release-notes v2 source=88371f22d5968adc75500c1edfe0b49d4df1a331 -->
**At a glance:** 6 fixed · 49 internal

### 🐛 Fixed

- **ci:** name the module in each Allure job fragment ([#280](https://github.com/quokkify/car-service-platform/pull/280))
- **ci:** restore rendered validate.yml contract ([#275](https://github.com/quokkify/car-service-platform/pull/275))
- **gradle:** update com.fasterxml.jackson.core:jackson-databind to v2.22.3 [security] ([#301](https://github.com/quokkify/car-service-platform/pull/301))
- **security:** harden staff-supplied input handling — Hardened staff-facing input handling: - Invoice uploads accept only document and image files whose content matches the extension; HTML files are no longer accepted. - Invoice links must point to an uploaded file or an https:// address. - Names containing `<` or `&` no longer break purchase order and completion PDF export. - Invoice-parse patterns and texts have size and time limits. - Invite passwords must pass the standard password strength checks. ([#297](https://github.com/quokkify/car-service-platform/pull/297))
- **template:** align release helper with selected ref ([#260](https://github.com/quokkify/car-service-platform/pull/260))
- vitest 4.1.10 → 4.1.11 ([#250](https://github.com/quokkify/car-service-platform/pull/250))

<details><summary>Internal changes (49 PRs)</summary>

**Dependencies**

- @playwright/test 1.61.1 → 1.63.0 ([#251](https://github.com/quokkify/car-service-platform/pull/251))

**Maintenance**

- **ci-kit:** hand off base, security, release, allure, renovate to modules ([#288](https://github.com/quokkify/car-service-platform/pull/288))
- **ci-kit:** hand off validate to core module ([#276](https://github.com/quokkify/car-service-platform/pull/276))
- **ci-kit:** prepare for the legacy template exit ([#287](https://github.com/quokkify/car-service-platform/pull/287))
- **ci:** refresh test pyramid snapshot ([#252](https://github.com/quokkify/car-service-platform/pull/252))
- **gradle-wrapper:** update gradle to v9.9.4 [security] ([#308](https://github.com/quokkify/car-service-platform/pull/308))
- **npm:** update axios to v1.20.0 [security] ([#302](https://github.com/quokkify/car-service-platform/pull/302))
- **npm:** update vite to v8.1.6 [security] ([#300](https://github.com/quokkify/car-service-platform/pull/300))
- **pr-title:** allow deps type and underscores in scope ([#269](https://github.com/quokkify/car-service-platform/pull/269))
- **release:** switch to the dev → main release flow ([#312](https://github.com/quokkify/car-service-platform/pull/312))
- **renovate:** adopt the supply-chain hardening and stack grouping presets ([#299](https://github.com/quokkify/car-service-platform/pull/299))
- **template:** align shared automation ([#256](https://github.com/quokkify/car-service-platform/pull/256))
- **template:** update project template to v2.23.1 ([#258](https://github.com/quokkify/car-service-platform/pull/258))
- **template:** update shared project template (30 PRs, [#259](https://github.com/quokkify/car-service-platform/pull/259)–[#311](https://github.com/quokkify/car-service-platform/pull/311))
- **template:** update shared project template to ci-kit v3.0.0 ([#265](https://github.com/quokkify/car-service-platform/pull/265))
- **testing:** reference renamed ci-kit in test pyramid guide ([#266](https://github.com/quokkify/car-service-platform/pull/266))
- **tooling:** activate Copier template automation ([#248](https://github.com/quokkify/car-service-platform/pull/248))
- **tooling:** adopt project-toolkit automation ([#247](https://github.com/quokkify/car-service-platform/pull/247))
- **workflows:** run pull request checks for dev as well as main ([#307](https://github.com/quokkify/car-service-platform/pull/307))
- **template:** update shared project template

</details>

## [1.4.2](https://github.com/quokkify/car-service-platform/compare/v1.4.1...v1.4.2) (2026-09-19)


### 🐛 Bug Fixes

* **ci:** mount PostgreSQL 18 data directory ([#240](https://github.com/quokkify/car-service-platform/issues/240)) ([0c1a63e](https://github.com/quokkify/car-service-platform/commit/0c1a63ec84911190250d21780be7c73db948d8f9))
* **ci:** pin secure Allure reporter ([#244](https://github.com/quokkify/car-service-platform/issues/244)) ([1ac52ce](https://github.com/quokkify/car-service-platform/commit/1ac52ce115d65da46f7e672675904aa6aec081a8))
* **ci:** restore Allure report comments ([#245](https://github.com/quokkify/car-service-platform/issues/245)) ([69c9d2a](https://github.com/quokkify/car-service-platform/commit/69c9d2afaad37a26625c4897582fdb607000b4da))
* **report:** use authenticated pages deploy action ([#238](https://github.com/quokkify/car-service-platform/issues/238)) ([e7a010f](https://github.com/quokkify/car-service-platform/commit/e7a010f59f8faa76c609c37e5b08b56663e5999d))
* **report:** use toolkit v2.5.2 deploy action ([#239](https://github.com/quokkify/car-service-platform/issues/239)) ([6f73e44](https://github.com/quokkify/car-service-platform/commit/6f73e44476e00fee15a967ecbe0a6afb89d5b7e7))
* **report:** use toolkit v2.5.3 askpass auth ([#241](https://github.com/quokkify/car-service-platform/issues/241)) ([9a9eff7](https://github.com/quokkify/car-service-platform/commit/9a9eff7a3d1a6767000ddee1a7fa54a0b4107102))
* **report:** use toolkit v2.6.0 pages wrapper ([#242](https://github.com/quokkify/car-service-platform/issues/242)) ([04ed209](https://github.com/quokkify/car-service-platform/commit/04ed2090693e476fb660abef73baeaf4a988b71a))


### 📚 Documentation

* **architecture:** document tech quality roadmap ([#219](https://github.com/quokkify/car-service-platform/issues/219)) ([9e6ae27](https://github.com/quokkify/car-service-platform/commit/9e6ae2741a418845eb4d1cb5dba804811b869ada))
* **readme:** add visual product showcase ([#227](https://github.com/quokkify/car-service-platform/issues/227)) ([8b6da76](https://github.com/quokkify/car-service-platform/commit/8b6da76894eb4dd336dadc9f80177439b7853637))
* **release:** polish changelog notes ([#221](https://github.com/quokkify/car-service-platform/issues/221)) ([ed77199](https://github.com/quokkify/car-service-platform/commit/ed77199da3421ec3dbcb94ce048bcb9730a158cd))


### ⚙️ CI

* **actions:** pilot project-toolkit compose-up ([d1dde3f](https://github.com/quokkify/car-service-platform/commit/d1dde3fe7636048bdbe65453c122f77368457a36))
* **actions:** pilot project-toolkit setup-java-gradle ([#230](https://github.com/quokkify/car-service-platform/issues/230)) ([42644ee](https://github.com/quokkify/car-service-platform/commit/42644ee01f7bacc5922c97fca1cb5974213639e0))
* **actions:** pilot project-toolkit setup-node ([#228](https://github.com/quokkify/car-service-platform/issues/228)) ([2c1c319](https://github.com/quokkify/car-service-platform/commit/2c1c3191e58d381d5ee28b84a6ac5df58a708aef))
* **actions:** pilot project-toolkit setup-python ([#229](https://github.com/quokkify/car-service-platform/issues/229)) ([cc28d08](https://github.com/quokkify/car-service-platform/commit/cc28d0893cf20cee64cc04e3fe53d600a1dbbc66))
* **actions:** remove migrated composite actions ([#233](https://github.com/quokkify/car-service-platform/issues/233)) ([f3c7f4b](https://github.com/quokkify/car-service-platform/commit/f3c7f4b3552bfaeee75c5901eda88153d02693cf))
* **actions:** use quokkify project-toolkit ([#232](https://github.com/quokkify/car-service-platform/issues/232)) ([0532cae](https://github.com/quokkify/car-service-platform/commit/0532cae4d6ee8be918d1c86a90f671d37f4e714b))
* **release:** add emoji headings in release changelog ([#223](https://github.com/quokkify/car-service-platform/issues/223)) ([9c797d5](https://github.com/quokkify/car-service-platform/commit/9c797d51c2e88cbdc98e94d08a333e68c415e360))
* **report:** retain latest Allure reports ([#237](https://github.com/quokkify/car-service-platform/issues/237)) ([046eb8b](https://github.com/quokkify/car-service-platform/commit/046eb8b94dc0024287ce9559cbd27eebd5c73109))
* **report:** use released gh-pages deploy action ([#236](https://github.com/quokkify/car-service-platform/issues/236)) ([5400aef](https://github.com/quokkify/car-service-platform/commit/5400aef92b12a24e200e6e9a19db1443d44d09fa))
* **report:** use toolkit Allure action ([#243](https://github.com/quokkify/car-service-platform/issues/243)) ([a193547](https://github.com/quokkify/car-service-platform/commit/a19354759b074c05de1e56cea44a50be3b0a70c8))
* **test:** use toolkit JUnit summary action ([#234](https://github.com/quokkify/car-service-platform/issues/234)) ([5b3daef](https://github.com/quokkify/car-service-platform/commit/5b3daef5cb3e3ffb4887b1fa92d3321581344cf8))


### 🧹 Chores

* **deps:** lock file maintenance ([#215](https://github.com/quokkify/car-service-platform/issues/215)) ([03898d2](https://github.com/quokkify/car-service-platform/commit/03898d2129c83918015481028f500852a67befc1))
* **deps:** update actions/setup-node action to v7 ([#226](https://github.com/quokkify/car-service-platform/issues/226)) ([638bb57](https://github.com/quokkify/car-service-platform/commit/638bb57fc440fa15edd047dffee683a9f5403c93))
* **deps:** update allure-cli to v3.14.2 ([#220](https://github.com/quokkify/car-service-platform/issues/220)) ([3ba6270](https://github.com/quokkify/car-service-platform/commit/3ba62705f95a6c2e193b00288c522919e745d1d4))
* **deps:** update quokkify/project-toolkit action to v2 ([#235](https://github.com/quokkify/car-service-platform/issues/235)) ([30e431a](https://github.com/quokkify/car-service-platform/commit/30e431a97946c62282be8b7507bae5bd87506ead))
* **deps:** update typescript to v7 ([#214](https://github.com/quokkify/car-service-platform/issues/214)) ([7feeb77](https://github.com/quokkify/car-service-platform/commit/7feeb7768f0cb6eebc08351375b7050f66ff8350))
* **deps:** update vite to v8.0.16 [security] ([#217](https://github.com/quokkify/car-service-platform/issues/217)) ([94efb04](https://github.com/quokkify/car-service-platform/commit/94efb0487669c4d6380f27ee1620be506b0f1e78))
* **deps:** update vite to v8.1.3 ([#218](https://github.com/quokkify/car-service-platform/issues/218)) ([ceb77f7](https://github.com/quokkify/car-service-platform/commit/ceb77f70e533702d80f28cbd7cbf28edccec60e9))
* **metadata:** standardize project metadata and showcase links ([ad9768c](https://github.com/quokkify/car-service-platform/commit/ad9768cca911894e0635e983dd0e08ff239af9cb))

## [1.4.1](https://github.com/ylazakovich/car-service-platform/compare/v1.4.0...v1.4.1) (2026-07-11)

### Bug Fixes

- Fixed Renovate package-rule matching so grouped dependency updates are detected correctly.
- Updated the dependency baseline through the current minor and patch set.

## [1.4.0](https://github.com/ylazakovich/car-service-platform/compare/v1.3.0...v1.4.0) (2026-06-01)

### Features

- Shipped the redesigned client portal with the new visual shell, status stepper, and responsive polish.

### Bug Fixes

- Registered repairs models and invite tokens in Django admin.
- Stabilized Django admin coverage and portal display behavior around picked-up repairs.
- Updated Checkstyle and dependency baselines used by the quality toolchain.

## [1.3.0](https://github.com/ylazakovich/car-service-platform/compare/v1.2.0...v1.3.0) (2026-05-31)

### Features

- Added the Datafaker demo-data generator with Docker support and richer demo repair scenarios.
- Added prebuilt repair acts and a packaged Datafaker CLI image for repeatable demo workflows.

### Bug Fixes

- Addressed demo-data review feedback and arm64 Docker build compatibility.
- Enabled Gradle wrapper updates and refreshed dependency baselines.

## [1.2.0](https://github.com/ylazakovich/car-service-platform/compare/v1.1.0...v1.2.0) (2026-05-29)

### Features

- Added required-field gating for repair, purchase, and vehicle create/update flows.
- Replaced footer helper text with compact required-field chips and disabled-button affordances.

### Bug Fixes

- Aligned mobile modal/footer layouts across Vehicles, Purchases, and Repairs.
- Stabilized disabled-state E2E coverage and mobile interaction handling.
- Polished completed-repair card visibility and Today Summary density on smaller laptops.

## [1.1.0](https://github.com/ylazakovich/car-service-platform/compare/v1.0.2...v1.1.0) (2026-05-29)

### Features

- Integrated Sentry error monitoring across frontend and backend deployments.

### Bug Fixes

- Updated the Sentry React dependency and adjusted browser tracing integration.
- Addressed monitoring review feedback before release.

## [1.0.2](https://github.com/ylazakovich/car-service-platform/compare/v1.0.1...v1.0.2) (2026-05-28)

### Bug Fixes

- Improved CI report generation, Allure publishing, and test pyramid rendering.
- Stabilized dashboard, repair, purchase, and vehicle UI behavior across desktop and mobile.
- Hardened Railway deployment settings, Docker compatibility, and frontend nginx configuration.
- Fixed repair PDF buffering, portal status edge cases, invoice parsing error handling, and image URL sanitization.
- Stabilized Playwright smoke/E2E coverage for Registers, Repairs, consumables, mobile navigation, and service-line flows.

## [1.0.1](https://github.com/ylazakovich/car-service-platform/compare/v1.0.0...v1.0.1) (2026-05-28)

### Bug Fixes

- Closed repair modals on Escape.

## 1.0.0 (2026-05-27)

### Features

- Added the initial staff-facing car service workspace: repairs Kanban, vehicles, purchases, users, registers, dashboard analytics, and mobile-first staff shell.
- Added secure client portal flows with tokenized access, 3D login flip, status tracker, portal link management, and copy/regeneration controls.
- Added repair lifecycle support including picked-up completion, assignee filtering, service-line handoff, PDF certificates of completion, and versioned financial snapshots.
- Added purchases and inventory foundations: delivered flags, bulk purchase flows, invoice OCR/templates, supplier previews, units of measure, and service catalog management.
- Added demo and developer foundations including demo staff seed data, Docker dev stack, LAN/phone access helpers, and MCP profiles for agent workflows.
- Added production deployment preparation for Railway and Sentry-ready monitoring hooks.

### Bug Fixes

- Polished repair, purchase, auth, dashboard, and mobile layouts across the first release cycle.
- Hardened CI, Allure reporting, Playwright E2E setup, test-pyramid snapshots, and workflow report publishing.
- Fixed Railway networking/runtime issues, PDF export handling, migration graph stability, and frontend security hardening.
- Stabilized mobile staff modals, kanban scrolling, vehicle repair history, Registers UX, and consumables table layouts.

### CI

- Added desktop and mobile Playwright projects, smoke tests, Allure report merging, GitHub Pages report deployment, and advisory test-pyramid quality gates.
