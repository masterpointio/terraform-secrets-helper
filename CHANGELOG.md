# Changelog

## [3.0.1](https://github.com/masterpointio/terraform-secrets-helper/compare/v3.0.0...v3.0.1) (2026-12-15)


### Bug Fixes

* **ci:** run lint and tf-test on pull_request ([#50](https://github.com/masterpointio/terraform-secrets-helper/issues/50)) ([384f8b9](https://github.com/masterpointio/terraform-secrets-helper/commit/384f8b97c3ae376a72e6c60bb9fa92d2efb5adaf))
* pin GitHub Actions to commit SHAs (INT-326) ([#38](https://github.com/masterpointio/terraform-secrets-helper/issues/38)) ([604aa64](https://github.com/masterpointio/terraform-secrets-helper/commit/604aa64fd2e830c869b4968c8afdb471aa4d2008))

## [3.0.0](https://github.com/masterpointio/terraform-secrets-helper/compare/v2.0.1...v3.0.0) (2026-03-06)


### ⚠ BREAKING CHANGES

* split into provider-specific sub-modules to allow excluding unused providers ([#33](https://github.com/masterpointio/terraform-secrets-helper/issues/33))

### Features

* split into provider-specific sub-modules to allow excluding unused providers ([#33](https://github.com/masterpointio/terraform-secrets-helper/issues/33)) ([2e9a71f](https://github.com/masterpointio/terraform-secrets-helper/commit/2e9a71fe31fca333cc5bd7e22bd1b564019e5f85))

## [2.0.1](https://github.com/masterpointio/terraform-secrets-helper/compare/v2.0.0...v2.0.1) (2026-03-04)


### Bug Fixes

* pin SOPS at 1.3.0 ([#34](https://github.com/masterpointio/terraform-secrets-helper/issues/34)) ([c933b8a](https://github.com/masterpointio/terraform-secrets-helper/commit/c933b8a105cc2e851070203c72736b59540bec5f))

## [2.0.0](https://github.com/masterpointio/terraform-secrets-helper/compare/v1.0.0...v2.0.0) (2025-12-23)


### ⚠ BREAKING CHANGES

* file should be optional + actualize docs ([#28](https://github.com/masterpointio/terraform-secrets-helper/issues/28))

### Bug Fixes

* file should be optional + actualize docs ([#28](https://github.com/masterpointio/terraform-secrets-helper/issues/28)) ([3a4a8e6](https://github.com/masterpointio/terraform-secrets-helper/commit/3a4a8e68d9cb74e69fd982a921ef56facd2d7f80))

## [1.0.0](https://github.com/masterpointio/terraform-secrets-helper/compare/v0.3.0...v1.0.0) (2025-12-08)


### ⚠ BREAKING CHANGES

* **outputs:** breaking change, add sensitive true to outputs + add tests ([#17](https://github.com/masterpointio/terraform-secrets-helper/issues/17))

### Features

* AWS SSM Parameter Store ([#25](https://github.com/masterpointio/terraform-secrets-helper/issues/25)) ([4f065a3](https://github.com/masterpointio/terraform-secrets-helper/commit/4f065a30ab3117ac2dd2aed19cdf2f7ba09db130))
* **outputs:** breaking change, add sensitive true to outputs + add tests ([#17](https://github.com/masterpointio/terraform-secrets-helper/issues/17)) ([9eff666](https://github.com/masterpointio/terraform-secrets-helper/commit/9eff666dfb0ee33ab0f875c974628fa0cf5f1262))


### Bug Fixes

* mock aws data sources in tests ([#26](https://github.com/masterpointio/terraform-secrets-helper/issues/26)) ([48c8563](https://github.com/masterpointio/terraform-secrets-helper/commit/48c8563fb7be4418553a7afd7f9f5a45f4b38ca4))

## [0.3.0](https://github.com/masterpointio/terraform-secrets-helper/compare/0.2.1...v0.3.0) (2024-08-30)


### Features

* use sops secret mapping type by default ([2538ff5](https://github.com/masterpointio/terraform-secrets-helper/commit/2538ff598ee0dabc9ccbc5683251b657d8a7278c))
