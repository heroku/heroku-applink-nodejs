# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [2.0.0](https://github.com/heroku/heroku-applink-nodejs/compare/applink-v1.1.1...applink-v2.0.0) (2026-12-11)


### ⚠ BREAKING CHANGES

* Drop Node.js 18/20 support, add Node.js 26 ([#102](https://github.com/heroku/heroku-applink-nodejs/issues/102))

### Features

* Drop Node.js 18/20 support, add Node.js 26 ([#102](https://github.com/heroku/heroku-applink-nodejs/issues/102)) ([f925c76](https://github.com/heroku/heroku-applink-nodejs/commit/f925c76ea6167db7bc427f832bf7359b4a2d8585))
* expose Org.accessTokenExpiration from getAuthorization ([#182](https://github.com/heroku/heroku-applink-nodejs/issues/182)) ([55f65fe](https://github.com/heroku/heroku-applink-nodejs/commit/55f65fef1d09e5e0f4d2529bf4e7ff22b9894d45))


### Bug Fixes

* bump shell-quote to 1.12.0 to fix critical Dependabot alert (GHSA-pqg4-j6r4-53mv) ([#192](https://github.com/heroku/heroku-applink-nodejs/issues/192)) ([1b93637](https://github.com/heroku/heroku-applink-nodejs/commit/1b936372b0ee3217d85fcb5814d7647617b0a958))
* **deps:** bump cross-spawn resolution to ^7.1.2 ([#207](https://github.com/heroku/heroku-applink-nodejs/issues/207)) ([d3fb9c9](https://github.com/heroku/heroku-applink-nodejs/commit/d3fb9c9d8a08644aa1b8ef3cc398574bd6ef82c5))
* force js-yaml resolution to 4.3.2 to fix CPU DoS (CVE-2026-84375) ([#179](https://github.com/heroku/heroku-applink-nodejs/issues/179)) ([a9fe1f0](https://github.com/heroku/heroku-applink-nodejs/commit/a9fe1f0dc25b8b9cde4b7b600590fb3666b60b16))


### Dependency Updates

* bump @babel/core from 7.29.0 to 7.29.7 ([#125](https://github.com/heroku/heroku-applink-nodejs/issues/125)) ([b185972](https://github.com/heroku/heroku-applink-nodejs/commit/b18597224f34a6e6eb424f61388155903e5a6f5a))
* bump @salesforce/core ([#114](https://github.com/heroku/heroku-applink-nodejs/issues/114)) ([adc1fc3](https://github.com/heroku/heroku-applink-nodejs/commit/adc1fc306a91fc1108314701e6541e25b4f5e4e1))
* bump @salesforce/core in the production-dependencies group ([#132](https://github.com/heroku/heroku-applink-nodejs/issues/132)) ([2858dbb](https://github.com/heroku/heroku-applink-nodejs/commit/2858dbb5f213abd4342fd6ecf9106835c8a63a49))
* bump @types/chai from 4.3.20 to 5.2.3 ([#167](https://github.com/heroku/heroku-applink-nodejs/issues/167)) ([fb01cc3](https://github.com/heroku/heroku-applink-nodejs/commit/fb01cc31f56be5d0df8bdd303680c2dc008525df))
* bump @types/node from 22.19.19 to 25.9.3 ([#119](https://github.com/heroku/heroku-applink-nodejs/issues/119)) ([dac2ddb](https://github.com/heroku/heroku-applink-nodejs/commit/dac2ddb773406ea1dc5d0e9f60395b1aac7c7c49))
* bump @types/node from 25.9.3 to 26.0.1 ([#147](https://github.com/heroku/heroku-applink-nodejs/issues/147)) ([7e5ed7d](https://github.com/heroku/heroku-applink-nodejs/commit/7e5ed7d2d8ea2cacbabb3ef95c4f9d87b641e7b4))
* bump @types/node from 26.1.2 to 26.2.0 in the dev-dependencies group ([#166](https://github.com/heroku/heroku-applink-nodejs/issues/166)) ([e709557](https://github.com/heroku/heroku-applink-nodejs/commit/e70955779eb7678ad1a561df132c33c0ab8fc742))
* bump @types/node from 26.6.5 to 26.6.6 in the dev-dependencies group ([#200](https://github.com/heroku/heroku-applink-nodejs/issues/200)) ([c83862a](https://github.com/heroku/heroku-applink-nodejs/commit/c83862ab6ec20993d4d40b4826947d93c4d004a8))
* bump @types/sinon from 22.0.1 to 22.0.2 in the dev-dependencies group ([#199](https://github.com/heroku/heroku-applink-nodejs/issues/199)) ([60e9bdd](https://github.com/heroku/heroku-applink-nodejs/commit/60e9bdd1b895557ef83d3e2cb325fe6a49ac531a))
* bump actions/checkout from 6 to 7 ([#137](https://github.com/heroku/heroku-applink-nodejs/issues/137)) ([934455c](https://github.com/heroku/heroku-applink-nodejs/commit/934455cec921da274b31573165a6339db4d9a9fb))
* bump actions/github-script from 7 to 9 ([#152](https://github.com/heroku/heroku-applink-nodejs/issues/152)) ([cb8e99a](https://github.com/heroku/heroku-applink-nodejs/commit/cb8e99a6804fe18cd9d21e58f9381b322180238b))
* bump actions/setup-java from 5 to 6 ([#170](https://github.com/heroku/heroku-applink-nodejs/issues/170)) ([c0e4da4](https://github.com/heroku/heroku-applink-nodejs/commit/c0e4da44e95c8b4e93ed9016ef332065b3431ebb))
* bump actions/setup-node from 6 to 7 ([#151](https://github.com/heroku/heroku-applink-nodejs/issues/151)) ([9b1f868](https://github.com/heroku/heroku-applink-nodejs/commit/9b1f868822664e6a05ad423f5131ffb75f782267))
* bump amannn/action-semantic-pull-request from 5 to 6 ([#112](https://github.com/heroku/heroku-applink-nodejs/issues/112)) ([bd57b58](https://github.com/heroku/heroku-applink-nodejs/commit/bd57b58d305f1f061ac7d089c08059a5e56671b8))
* bump brace-expansion from 1.1.16 to 1.1.21 ([#201](https://github.com/heroku/heroku-applink-nodejs/issues/201)) ([e990fa7](https://github.com/heroku/heroku-applink-nodejs/commit/e990fa7b5ad5875b51f31a38dcc51ac8e6f2f796))
* bump browserslist from 4.28.1 to 4.28.8 ([#172](https://github.com/heroku/heroku-applink-nodejs/issues/172)) ([a969ed0](https://github.com/heroku/heroku-applink-nodejs/commit/a969ed06a298870b974785f59f7c13243f2425e1))
* bump chai from 4.5.0 to 6.2.2 ([#136](https://github.com/heroku/heroku-applink-nodejs/issues/136)) ([e4637a0](https://github.com/heroku/heroku-applink-nodejs/commit/e4637a07c2ef117a837968fc13fd5cecc4d4e059))
* bump concurrently from 10.0.4 to 10.0.5 in the dev-dependencies group ([#169](https://github.com/heroku/heroku-applink-nodejs/issues/169)) ([6b26640](https://github.com/heroku/heroku-applink-nodejs/commit/6b26640395926b179d4e8547c9e9da78f2e6bca3))
* bump concurrently from 9.2.1 to 10.0.3 ([#134](https://github.com/heroku/heroku-applink-nodejs/issues/134)) ([dd85991](https://github.com/heroku/heroku-applink-nodejs/commit/dd85991327a5cb255525f2b6bd9cd052ae718845))
* bump cross-env from 7.0.3 to 10.1.0 ([#122](https://github.com/heroku/heroku-applink-nodejs/issues/122)) ([6ed0441](https://github.com/heroku/heroku-applink-nodejs/commit/6ed04413a0a487ec5b1c42b343b0b7f98727889c))
* bump csv-parse from 5.6.0 to 6.2.1 ([#90](https://github.com/heroku/heroku-applink-nodejs/issues/90)) ([25536a8](https://github.com/heroku/heroku-applink-nodejs/commit/25536a845e19b0b4b5b6115538e98a90d43e8746))
* bump csv-parse from 6.2.1 to 7.0.0 ([#120](https://github.com/heroku/heroku-applink-nodejs/issues/120)) ([2b9c93d](https://github.com/heroku/heroku-applink-nodejs/commit/2b9c93d40b4697b28d9fbad0f05d1b899fa57c44))
* bump csv-parse from 7.0.0 to 7.0.2 ([#176](https://github.com/heroku/heroku-applink-nodejs/issues/176)) ([7100ceb](https://github.com/heroku/heroku-applink-nodejs/commit/7100ceb88b9d4b4e4998fe5dc236055ca59590ac))
* bump fast-copy from 3.0.2 to 3.1.0 ([#190](https://github.com/heroku/heroku-applink-nodejs/issues/190)) ([3dfd9d1](https://github.com/heroku/heroku-applink-nodejs/commit/3dfd9d1d6f622c94246b73ba5effadc52b839558))
* bump fast-uri from 3.1.2 to 3.1.4 ([#156](https://github.com/heroku/heroku-applink-nodejs/issues/156)) ([2bf5ec1](https://github.com/heroku/heroku-applink-nodejs/commit/2bf5ec1cae90d5cd1b83915507e08138ce586b80))
* bump fast-uri from 3.1.4 to 3.1.5 ([#162](https://github.com/heroku/heroku-applink-nodejs/issues/162)) ([45e5e36](https://github.com/heroku/heroku-applink-nodejs/commit/45e5e367f99098069476bbaedc6ae8e66908fefe))
* bump fast-uri from 3.1.5 to 3.1.7 ([#173](https://github.com/heroku/heroku-applink-nodejs/issues/173)) ([e08c789](https://github.com/heroku/heroku-applink-nodejs/commit/e08c78905748b2323f3fe1e28d5ec62ed4e9ca1d))
* bump fast-uri from 3.1.7 to 3.1.8 ([#186](https://github.com/heroku/heroku-applink-nodejs/issues/186)) ([ec973e1](https://github.com/heroku/heroku-applink-nodejs/commit/ec973e1beb52c703e0422d4bd0a6b8d9dfca5274))
* bump fast-uri from 3.1.8 to 3.1.9 ([#198](https://github.com/heroku/heroku-applink-nodejs/issues/198)) ([8ba7bdd](https://github.com/heroku/heroku-applink-nodejs/commit/8ba7bdda9ed9a606545ad20ffceb975f332c5bb3))
* bump form-data from 4.0.5 to 4.0.6 ([#124](https://github.com/heroku/heroku-applink-nodejs/issues/124)) ([70d11c6](https://github.com/heroku/heroku-applink-nodejs/commit/70d11c6203a2d5df9b0aaca31fed0f33476e4f19))
* bump googleapis/release-please-action from 4 to 5 ([#109](https://github.com/heroku/heroku-applink-nodejs/issues/109)) ([3c8864d](https://github.com/heroku/heroku-applink-nodejs/commit/3c8864d1f47e9e8efb2a13374168f95c03d56a81))
* bump js-yaml to fix high Dependabot alert [#79](https://github.com/heroku/heroku-applink-nodejs/issues/79) (GHSA-5p4m-2wfm-xmqj) ([#168](https://github.com/heroku/heroku-applink-nodejs/issues/168)) ([511252b](https://github.com/heroku/heroku-applink-nodejs/commit/511252b9ba6f8a4b5a59ef42249c4312d65f04e3))
* bump linkify-it from 5.0.1 to 5.0.2 ([#155](https://github.com/heroku/heroku-applink-nodejs/issues/155)) ([7c8c95e](https://github.com/heroku/heroku-applink-nodejs/commit/7c8c95ee0dffae74908b7edc88d233934bcc8b0d))
* bump markdown-it from 14.3.0 to 14.3.2 ([#185](https://github.com/heroku/heroku-applink-nodejs/issues/185)) ([61d00f6](https://github.com/heroku/heroku-applink-nodejs/commit/61d00f6462c81df82c8ceb9d95c17e8145840d3b))
* bump markdown-it from 14.3.2 to 14.3.3 ([#195](https://github.com/heroku/heroku-applink-nodejs/issues/195)) ([15cb568](https://github.com/heroku/heroku-applink-nodejs/commit/15cb568a6a3678aa8b454ba278393bbcad6a5749))
* bump mocha from 11.8.0 to 12.0.3 ([#189](https://github.com/heroku/heroku-applink-nodejs/issues/189)) ([d333297](https://github.com/heroku/heroku-applink-nodejs/commit/d33329778684389e2574677eae2b55c1feb9c92e))
* bump nyc from 17.1.0 to 18.0.0 ([#91](https://github.com/heroku/heroku-applink-nodejs/issues/91)) ([16456ed](https://github.com/heroku/heroku-applink-nodejs/commit/16456ed7a97337527098d72726d991c85d00842b))
* bump picomatch from 2.3.1 to 2.3.2 ([#92](https://github.com/heroku/heroku-applink-nodejs/issues/92)) ([5a68e68](https://github.com/heroku/heroku-applink-nodejs/commit/5a68e6873971bb3260ac78e43e579f0b8e203f2c))
* bump prettier from 3.9.9 to 3.9.10 in the dev-dependencies group ([#193](https://github.com/heroku/heroku-applink-nodejs/issues/193)) ([8d299c0](https://github.com/heroku/heroku-applink-nodejs/commit/8d299c00ac0ab1bdbd11f60c2253aedc4b644e34))
* bump shell-quote, brace-expansion, js-yaml to fix high Dependabot alerts ([#163](https://github.com/heroku/heroku-applink-nodejs/issues/163)) ([4d5f15b](https://github.com/heroku/heroku-applink-nodejs/commit/4d5f15b949e22028d7c9fc742d943bb0c05705ba))
* bump sinon from 21.0.3 to 22.0.0 ([#121](https://github.com/heroku/heroku-applink-nodejs/issues/121)) ([139ccc8](https://github.com/heroku/heroku-applink-nodejs/commit/139ccc81655d777b7ec0454e95f4dd8f636bf0b3))
* bump the dev-dependencies group across 1 directory with 3 updates ([#138](https://github.com/heroku/heroku-applink-nodejs/issues/138)) ([4d26aa6](https://github.com/heroku/heroku-applink-nodejs/commit/4d26aa6707497ab0bd2639a77dd3dd6fc7c88351))
* bump the dev-dependencies group across 1 directory with 3 updates ([#178](https://github.com/heroku/heroku-applink-nodejs/issues/178)) ([fc679e6](https://github.com/heroku/heroku-applink-nodejs/commit/fc679e6afa1add6b1811b10c42a6b72bcad35509))
* bump the dev-dependencies group across 1 directory with 3 updates ([#187](https://github.com/heroku/heroku-applink-nodejs/issues/187)) ([ecc7611](https://github.com/heroku/heroku-applink-nodejs/commit/ecc761138bc5168da9902a3693fa3a68cc0fb4d2))
* bump the dev-dependencies group across 1 directory with 5 updates ([#204](https://github.com/heroku/heroku-applink-nodejs/issues/204)) ([827c93f](https://github.com/heroku/heroku-applink-nodejs/commit/827c93f071b4ba7b4bf291b40978ad4b7cdd9d6a))
* bump the dev-dependencies group across 1 directory with 7 updates ([#101](https://github.com/heroku/heroku-applink-nodejs/issues/101)) ([cf15b7c](https://github.com/heroku/heroku-applink-nodejs/commit/cf15b7ce1b568640a2ae16be809911cbfda94fa8))
* bump the dev-dependencies group across 1 directory with 7 updates ([#165](https://github.com/heroku/heroku-applink-nodejs/issues/165)) ([90e422a](https://github.com/heroku/heroku-applink-nodejs/commit/90e422a3314a566b6c94f470ea4e468ac3cd30cb))
* bump the dev-dependencies group with 2 updates ([#171](https://github.com/heroku/heroku-applink-nodejs/issues/171)) ([e30ccd7](https://github.com/heroku/heroku-applink-nodejs/commit/e30ccd796987bf294c4c98ce6acec2a207e5cabf))
* bump the dev-dependencies group with 2 updates ([#188](https://github.com/heroku/heroku-applink-nodejs/issues/188)) ([b1063cc](https://github.com/heroku/heroku-applink-nodejs/commit/b1063cc29388fd871b3340a1cce58b19eeb16be1))
* bump the dev-dependencies group with 2 updates ([#194](https://github.com/heroku/heroku-applink-nodejs/issues/194)) ([eb290c1](https://github.com/heroku/heroku-applink-nodejs/commit/eb290c1337ecdfd7bd81638ea5ce2b8a3f95c835))
* bump the dev-dependencies group with 2 updates ([#196](https://github.com/heroku/heroku-applink-nodejs/issues/196)) ([9f8bd1f](https://github.com/heroku/heroku-applink-nodejs/commit/9f8bd1f42d3e3f45b57e65e41d0c36327c2b7d2d))
* bump the dev-dependencies group with 3 updates ([#191](https://github.com/heroku/heroku-applink-nodejs/issues/191)) ([168e2e7](https://github.com/heroku/heroku-applink-nodejs/commit/168e2e785bda3e6ef7d7066249308730fde686ed))
* bump the production-dependencies group across 1 directory with 2 updates ([#100](https://github.com/heroku/heroku-applink-nodejs/issues/100)) ([bae3ff7](https://github.com/heroku/heroku-applink-nodejs/commit/bae3ff7b46c66e9917b2bb59c945e7a1335818ee))
* bump the production-dependencies group with 3 updates ([#118](https://github.com/heroku/heroku-applink-nodejs/issues/118)) ([d81e7fb](https://github.com/heroku/heroku-applink-nodejs/commit/d81e7fb7c62f051bd11e83dbdb79d5ada43b550f))
* bump ts-pattern from 4.3.0 to 5.9.0 ([#58](https://github.com/heroku/heroku-applink-nodejs/issues/58)) ([d17e5e1](https://github.com/heroku/heroku-applink-nodejs/commit/d17e5e1b40fa0cdd380a16fdd1d7a4c38d916a5b))
* bump websocket-driver from 0.7.4 to 0.7.5 ([#153](https://github.com/heroku/heroku-applink-nodejs/issues/153)) ([6c12cfc](https://github.com/heroku/heroku-applink-nodejs/commit/6c12cfc782d931024ad5936880d5b72d6dd86b1d))
* bump websocket-driver from 0.7.5 to 0.8.3 ([#206](https://github.com/heroku/heroku-applink-nodejs/issues/206)) ([e71ba8a](https://github.com/heroku/heroku-applink-nodejs/commit/e71ba8a62e0576461329f20d1939449044cd9847))
* bump zod from 4.3.6 to 4.6.7 ([#197](https://github.com/heroku/heroku-applink-nodejs/issues/197)) ([ae745ef](https://github.com/heroku/heroku-applink-nodejs/commit/ae745ef5dfeaa4fb5f47a31082fe901978d9720d))
* fix CVE-2026-34043 serialize-javascript CPU exhaustion DoS ([#117](https://github.com/heroku/heroku-applink-nodejs/issues/117)) ([0ed5071](https://github.com/heroku/heroku-applink-nodejs/commit/0ed50713004caccb775bc4bbc28199b3dcc96cde))
* fix CVE-2026-9277 shell-quote command injection ([#116](https://github.com/heroku/heroku-applink-nodejs/issues/116)) ([b471d19](https://github.com/heroku/heroku-applink-nodejs/commit/b471d1952035b94527a72fd96742125e214335f8))
* remove CLAUDE.md ([#159](https://github.com/heroku/heroku-applink-nodejs/issues/159)) ([d19a728](https://github.com/heroku/heroku-applink-nodejs/commit/d19a728518633684047d4228319658a912f2d741))

## [0.1.0-ea] - 2024-08-12

- Initial

## [1.0.0-ea] - 2025-06-05
- Update CODEOWNERS
- Updated `getAuthorization` to use the correct API URL.
- Rename `getConnection(name: string)` -> `getAuthorization(developerName: string, attachmentNameOrColorUrl = "HEROKU_APPLINK")`, accepting a new attachmentNameOrColorOrUrl to use a specific Applink addon's config.
- Remove node-fetch in favor of native fetch, add `HTTPResponseError`

## [1.0.0-ea.0] - 2025-06-06
- Add `X-App-UUID` header, `heroku-applink-node-sdk` UA.

## [1.0.0-ea.1] - 2025-06-06
- Remove dynamic UA.

## [1.0.0-ea.2] - 2025-06-20
- Update `HttpRequestUtil.request` documentation
- Update license year
- Add `X-Request-Id` header
- Extract `User-Agent` header from package.json
- Rename `HTTPResponseError` -> `HttpResponseError`
- Add GitHub pull request template
- Fix Java heap memory test issue

## [1.0.0] - 2025-07-29
- Bug fix in the Query and Ingestion calls to Datacloud

## [1.0.1] - 2025-11-10
- Switch CODEOWNERS to heroku-applink team

## [1.0.2-beta.1] - 2026-01-28
- Dependabot Security Updates
    - Bump jws from 3.2.2 to 3.2.3
    - Bump mdast-util-to-hast from 13.2.0 to 13.2.1
    - Bump lodash from 4.17.21 to 4.17.23
    - Bump js-yaml from 3.14.1 to 3.14.2 and 4.1.0 to 4.1.1

## [1.0.2] - 2026-01-29
- Release New Latest Version Based off of beta release 1.0.2-beta.1

## [1.1.0-beta.1] - 2026-02-26
- Dependabot Security Updates
    - ajv Updates
        - Bump salesforce/core to 8.26.3
        - Bump jsforce to 3.10.13
    - tmp Removal
        - Update jsforce to 3.10.14
            - Removed tmp dependency
            - Upgrade bulk to bulk2

## [1.1.0] - 2026-02-26
- Release New Latest Version Based off of beta release 1.1.0-beta.1

## [Unreleased]

## [1.1.1] - 2026-06-08
- Fix `commitUnitOfWork` to surface all subrequest errors. Previously, when multiple subrequests failed, `commitUnitOfWork` only surfaced the first error and discarded subsequent errors.
- Switch Dependabot to a Mon+Wed cron schedule (11:00 UTC) and standardize PR labels.

## [1.1.1-beta.1] - 2026-06-04
- Fix `commitUnitOfWork` to surface all subrequest errors. Previously, when multiple subrequests failed, `commitUnitOfWork` only surfaced the first error and discarded subsequent errors.
- Switch Dependabot to a Mon+Wed cron schedule (11:00 UTC) and standardize PR labels.

## [1.2.0] - 2026-09-29
- Expose `Org.accessTokenExpiration`, the Salesforce access token's expiry as Unix epoch milliseconds, populated from the authorization response of `getAuthorization`. It is `undefined` when the expiration is unknown (e.g. a locally decrypted token).
