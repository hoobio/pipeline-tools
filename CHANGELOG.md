# Changelog

## [2.4.1](https://github.com/hoobio/pipeline-tools/compare/v2.4.0...v2.4.1) (2026-12-29)


### Miscellaneous Chores

* **deps:** pin dependencies ([#45](https://github.com/hoobio/pipeline-tools/issues/45)) ([d38461c](https://github.com/hoobio/pipeline-tools/commit/d38461c4763cf817743dd0ec6eb313e7afab1254))
* **deps:** update all major dependencies (major) ([#46](https://github.com/hoobio/pipeline-tools/issues/46)) ([5223c83](https://github.com/hoobio/pipeline-tools/commit/5223c838861d23000d5fa52f6e5dbe1873407a80))
* **deps:** update all non-major dependencies ([#50](https://github.com/hoobio/pipeline-tools/issues/50)) ([045aed5](https://github.com/hoobio/pipeline-tools/commit/045aed5971b5c337231390d4f91f52db849143a1))
* **deps:** update all non-major dependencies ([#51](https://github.com/hoobio/pipeline-tools/issues/51)) ([8bf4d8b](https://github.com/hoobio/pipeline-tools/commit/8bf4d8b003f97431e3508faf753d28fe09af32dd))
* **deps:** update amannn/action-semantic-pull-request digest to 2252a14 ([#49](https://github.com/hoobio/pipeline-tools/issues/49)) ([06d051f](https://github.com/hoobio/pipeline-tools/commit/06d051f7ca09e2fe38123137868e4ef07c86c61a))
* **deps:** update amannn/action-semantic-pull-request digest to b0fd9c2 ([#52](https://github.com/hoobio/pipeline-tools/issues/52)) ([10b107c](https://github.com/hoobio/pipeline-tools/commit/10b107c1011eb4f63866a9279bc139f52453ff19))
* enable Renovate and retire Dependabot version updates ([#39](https://github.com/hoobio/pipeline-tools/issues/39)) ([eb0aa4e](https://github.com/hoobio/pipeline-tools/commit/eb0aa4e730e430c46c06a4c5df4662d92497776b))

## [2.4.0](https://github.com/hoobio/pipeline-tools/compare/v2.3.2...v2.4.0) (2026-10-16)


### Features

* **release-please:** add Azure DevOps step ([#37](https://github.com/hoobio/pipeline-tools/issues/37)) ([668109c](https://github.com/hoobio/pipeline-tools/commit/668109cd373f2eaea410b5afef10a3180cdd23ef))

## [2.3.2](https://github.com/hoobio/pipeline-tools/compare/v2.3.1...v2.3.2) (2026-09-26)


### Bug Fixes

* pass client-id instead of deprecated app-id to create-github-app-token ([19c496b](https://github.com/hoobio/pipeline-tools/commit/19c496bd70b29d99f3b78f5d757266c8d0bf9f07))

## [2.3.1](https://github.com/hoobio/pipeline-tools/compare/v2.3.0...v2.3.1) (2026-06-11)


### Bug Fixes

* **sbom:** keep Windows single-input generation working and pin DT-upload sub-step refs ([41094b2](https://github.com/hoobio/pipeline-tools/commit/41094b2d60a1568961469dd6bbfb38c6b9591cfe))

## [2.3.0](https://github.com/hoobio/pipeline-tools/compare/v2.2.1...v2.3.0) (2026-05-23)


### Features

* **sbom:** scope catalogers + add optional GitHub Actions scan ([#30](https://github.com/hoobio/pipeline-tools/issues/30)) ([7fa1923](https://github.com/hoobio/pipeline-tools/commit/7fa19239bf5d3050b0b72f57fa2c2651af841de0))

## [2.2.1](https://github.com/hoobio/pipeline-tools/compare/v2.2.0...v2.2.1) (2026-05-23)


### Bug Fixes

* **sbom:** chmod + chown output after docker scans (fix Access denied downstream) ([#28](https://github.com/hoobio/pipeline-tools/issues/28)) ([6353ded](https://github.com/hoobio/pipeline-tools/commit/6353ded02f566c3e407be97e6b4f5fd18109e588))

## [2.2.0](https://github.com/hoobio/pipeline-tools/compare/v2.1.0...v2.2.0) (2026-05-23)


### Features

* bun lockfile SBOM support + DT findings PR gate (GH + ADO) ([#26](https://github.com/hoobio/pipeline-tools/issues/26)) ([f9e3a35](https://github.com/hoobio/pipeline-tools/commit/f9e3a35630796013c451b2191c9a429aa2c58ad0))

## [2.1.0](https://github.com/hoobio/pipeline-tools/compare/v2.0.0...v2.1.0) (2026-05-21)


### Features

* **dt:** auto-migrate v1 ci/&lt;X&gt; legacies + channel-aware prune defaults ([#23](https://github.com/hoobio/pipeline-tools/issues/23)) ([90002c8](https://github.com/hoobio/pipeline-tools/commit/90002c80d80faecfe433c23f7d4aca0b0a69386c))

## [2.0.0](https://github.com/hoobio/pipeline-tools/compare/v1.6.0...v2.0.0) (2026-05-21)


### ⚠ BREAKING CHANGES

* consolidate SBOM build behind Build-CycloneDxSbom.ps1 and enforce hierarchy ([#21](https://github.com/hoobio/pipeline-tools/issues/21))

### Features

* consolidate SBOM build behind Build-CycloneDxSbom.ps1 and enforce hierarchy ([#21](https://github.com/hoobio/pipeline-tools/issues/21)) ([c2c1996](https://github.com/hoobio/pipeline-tools/commit/c2c1996f6c656ed22fa6cefae4cc864bda4dcc15))

## [1.6.0](https://github.com/hoobio/pipeline-tools/compare/v1.5.0...v1.6.0) (2026-05-03)


### Features

* **ado:** add SBOM upload templates for Azure DevOps ([#19](https://github.com/hoobio/pipeline-tools/issues/19)) ([282f044](https://github.com/hoobio/pipeline-tools/commit/282f044c651c55044bb6265c7a60b3a3a1715535))

## [1.5.0](https://github.com/hoobio/pipeline-tools/compare/v1.4.0...v1.5.0) (2026-04-30)


### Features

* **dt:** add Backstage hierarchy bootstrap and channel routing ([#17](https://github.com/hoobio/pipeline-tools/issues/17)) ([3381c73](https://github.com/hoobio/pipeline-tools/commit/3381c73359b59cb6f0cbcab428fcc8545096f28d))

## [1.4.0](https://github.com/hoobio/pipeline-tools/compare/v1.3.1...v1.4.0) (2026-04-27)


### Features

* **run-wack:** add optional PR comment upsert and report-count outputs ([#14](https://github.com/hoobio/pipeline-tools/issues/14)) ([2464e5a](https://github.com/hoobio/pipeline-tools/commit/2464e5a999d28a115ad22d99178b46a6eb8f364a))


### Bug Fixes

* **run-wack:** remove template expressions from descriptions ([#16](https://github.com/hoobio/pipeline-tools/issues/16)) ([39bc336](https://github.com/hoobio/pipeline-tools/commit/39bc3369b013280d31b7efb380b77b4fb715beff))

## [1.3.1](https://github.com/hoobio/pipeline-tools/compare/v1.3.0...v1.3.1) (2026-04-26)


### Bug Fixes

* **release-please:** pre-create version tag to avoid duplicate next-release PR ([#12](https://github.com/hoobio/pipeline-tools/issues/12)) ([549437d](https://github.com/hoobio/pipeline-tools/commit/549437dcf6f20cd8d064eedc5780687ead9ac8a7))

## [1.3.0](https://github.com/hoobio/pipeline-tools/compare/v1.2.0...v1.3.0) (2026-04-26)


### Features

* WiX 5 MSI build and sign helpers ([#10](https://github.com/hoobio/pipeline-tools/issues/10)) ([92facc7](https://github.com/hoobio/pipeline-tools/commit/92facc7a33ce037c5e6ded0bfc2dd3869d8cfbba))

## [1.2.0](https://github.com/hoobio/pipeline-tools/compare/v1.1.0...v1.2.0) (2026-04-26)


### Features

* **run-wack:** add fail-on-error input as preferred name ([#8](https://github.com/hoobio/pipeline-tools/issues/8)) ([2e49f24](https://github.com/hoobio/pipeline-tools/commit/2e49f24297bb793d3f923ff9432e2892006772a7))

## [1.1.0](https://github.com/hoobio/pipeline-tools/compare/v1.0.2...v1.1.0) (2026-04-26)


### Features

* release-please, MSIX build/sign, WACK, and publish-github-release helpers ([#6](https://github.com/hoobio/pipeline-tools/issues/6)) ([d3da483](https://github.com/hoobio/pipeline-tools/commit/d3da483d1b8349ecde672b6208d9e2854ecbba7c))

## [1.0.2](https://github.com/hoobio/pipeline-tools/compare/v1.0.1...v1.0.2) (2026-04-26)


### Bug Fixes

* **actions:** scrub `github` context references from upload-to-github-release manifest ([a0b9487](https://github.com/hoobio/pipeline-tools/commit/a0b94878da0f8adf88d6fd9ddc50f8d2bab70a1c))

## [1.0.1](https://github.com/hoobio/pipeline-tools/compare/v1.0.0...v1.0.1) (2026-04-26)


### Bug Fixes

* **actions:** require explicit github-token input on upload-to-github-release ([e299794](https://github.com/hoobio/pipeline-tools/commit/e299794181ca471e936ec737fbf66cd3ac9fca56))

## 1.0.0 (2026-04-26)


### Features

* expose masked DT upload-token, optional BOM-processing wait, generic github-release step ([4c117dc](https://github.com/hoobio/pipeline-tools/commit/4c117dc5829242250ae47946f2de9a85709e0e0f))
* initial scaffold with Dependency-Track upload templates and scripts ([5083056](https://github.com/hoobio/pipeline-tools/commit/5083056e6d2960ddf46ec17bf6c201d4504f9dbd))


### Bug Fixes

* **scripts:** replace empty catch block in DT REST helper ([413aae3](https://github.com/hoobio/pipeline-tools/commit/413aae3cf5866cd943582e41042f0e06a42a764a))


### Code Refactoring

* **actions:** drop SBOM generation from the upload-sbom job action ([6bb1b35](https://github.com/hoobio/pipeline-tools/commit/6bb1b35d5110adc6b3f6946ec06310e0233c4e37))


### Continuous Integration

* configure release-please and Conventional-Commits PR title enforcement ([408d556](https://github.com/hoobio/pipeline-tools/commit/408d556add5f056b2e0defb7180e239199ac172e))


### Miscellaneous Chores

* **deps:** bump actions/checkout from 5 to 6 ([#1](https://github.com/hoobio/pipeline-tools/issues/1)) ([f4a99bd](https://github.com/hoobio/pipeline-tools/commit/f4a99bde97b0ff15aa130778f8740aab83fb3f46))
* **deps:** bump actions/upload-artifact from 5 to 7 in /pipeline/github/job/upload-sbom-to-dependency-track ([#2](https://github.com/hoobio/pipeline-tools/issues/2)) ([c8a4ad7](https://github.com/hoobio/pipeline-tools/commit/c8a4ad792a1aa4043378ba7521c5befde9c0da34))
