# Changelog


## [4.3.5](https://github.com/lengow/plugin-prestashop/compare/v4.3.4...v4.3.5) (2026-11-30)


### Bug Fixes

* **cancel:** [PCMT-2070] send optional-line cancellations once per order ([#185](https://github.com/lengow/plugin-prestashop/issues/185)) ([d1794dd](https://github.com/lengow/plugin-prestashop/commit/d1794dd9e6c712a4cd0fc8d6aae5b2cd387a4bbc))
* **import:** [PCMT-2055] import orders whose marketplace status is "0" ([#179](https://github.com/lengow/plugin-prestashop/issues/179)) ([ae9ad66](https://github.com/lengow/plugin-prestashop/commit/ae9ad66cb8baa66dd2f05a587d0a9f43b788f8f5))
* **import:** [PCMT-2067] skip orders already imported by another shop ([#183](https://github.com/lengow/plugin-prestashop/issues/183)) ([bb874f0](https://github.com/lengow/plugin-prestashop/commit/bb874f000baf2029cfe3bcc8e45a82fe1d049802))
* **orders:** [PCMT-2103] stop overriding the PrestaShop order actions template ([#187](https://github.com/lengow/plugin-prestashop/issues/187)) ([e617672](https://github.com/lengow/plugin-prestashop/commit/e61767254d357854f2a3bb1041ea5840ac5e6a8d))
* **shipping:** [PCMT-2067] add an opt-in delay to send ship actions from the cron ([#184](https://github.com/lengow/plugin-prestashop/issues/184)) ([bc10828](https://github.com/lengow/plugin-prestashop/commit/bc10828cb3363bb9fca9ce621f212c2c1d72f85b))

## [4.3.4](https://github.com/lengow/plugin-prestashop/compare/v4.3.3...v4.3.4) (2026-11-09)


### Bug Fixes

* **import:** [PCMT-2007] read the order marketplace before the import try block ([#178](https://github.com/lengow/plugin-prestashop/issues/178)) ([d913405](https://github.com/lengow/plugin-prestashop/commit/d91340515c43eee4c1689892b54a3a12cc26a165))
* **import:** [PCMT-2007] send merchant order id when a module breaks the import ([#169](https://github.com/lengow/plugin-prestashop/issues/169)) ([28a5989](https://github.com/lengow/plugin-prestashop/commit/28a598902d36a4589fe7c772e07fc5897f455310))
* **orders:** [PCMT-2019] finish order logs in a single update ([#172](https://github.com/lengow/plugin-prestashop/issues/172)) ([d48624b](https://github.com/lengow/plugin-prestashop/commit/d48624b090353e53168a87010931c6b018332f00))
* **shipping:** [PCMT-2010] send carrier_name for every resolved carrier ([#171](https://github.com/lengow/plugin-prestashop/issues/171)) ([a2617ff](https://github.com/lengow/plugin-prestashop/commit/a2617ff088f6874420f0a37f85b4e98d62489f1f))

## [4.3.3](https://github.com/lengow/plugin-prestashop/compare/v4.3.2...v4.3.3) (2026-10-15)


### Bug Fixes

* **orders:** [PCMT-1934] stop retrying actions with open errors ([#164](https://github.com/lengow/plugin-prestashop/issues/164)) ([d19a3d5](https://github.com/lengow/plugin-prestashop/commit/d19a3d578774c139adccfe29b764d8ce69f517ba))
* **shipping:** [PCMT-1931] send optional-line shipments once per order ([#165](https://github.com/lengow/plugin-prestashop/issues/165)) ([292ce9d](https://github.com/lengow/plugin-prestashop/commit/292ce9d9eb541d1f99f27dd6ba6cf185f3df0510))

## [4.3.2](https://github.com/lengow/plugin-prestashop/compare/v4.3.1...v4.3.2) (2026-10-07)


### Bug Fixes

* **import:** [PCMT-1944] preserve Unicode customer names ([#161](https://github.com/lengow/plugin-prestashop/issues/161)) ([569e7ea](https://github.com/lengow/plugin-prestashop/commit/569e7ea74c2984f446d6ca1951e0a66b8f32b35f))
* **install:** drop _PS_MODULE_LENGOW_DIR_ in models to pass addons validator ([#162](https://github.com/lengow/plugin-prestashop/issues/162)) ([b4c552e](https://github.com/lengow/plugin-prestashop/commit/b4c552eb4393168d2e547430627dbe141c6726d8))

## [4.3.1](https://github.com/lengow/plugin-prestashop/compare/v4.3.0...v4.3.1) (2026-10-06)


### Features

* **cicd:** Add Ask ship show review policy ([#157](https://github.com/lengow/plugin-prestashop/issues/157)) ([efa50e6](https://github.com/lengow/plugin-prestashop/commit/efa50e6fa57d7879d7caa0c3d6f072940309f64f))


### Bug Fixes

* **action:** prevent stale not sent status when old actions are already finalized ([#156](https://github.com/lengow/plugin-prestashop/issues/156)) ([b5de398](https://github.com/lengow/plugin-prestashop/commit/b5de398951897819ee69409dba9fdb154723166f))
* set release version to v4.3.1 ([#160](https://github.com/lengow/plugin-prestashop/issues/160)) ([afa4135](https://github.com/lengow/plugin-prestashop/commit/afa4135170e526ac73f438f5d05aab07803d3229))

## [4.3.0](https://github.com/lengow/plugin-prestashop/compare/v4.2.2...v4.3.0) (2026-09-09)


### Features

* align reviewer assignment ([#139](https://github.com/lengow/plugin-prestashop/issues/139)) ([7e52006](https://github.com/lengow/plugin-prestashop/commit/7e52006b084595d66bdf96caaade9b0c2cbbfdbf))


### Bug Fixes

* **actions:** [PCMT-1900] validate order action reasons against their own action ([#145](https://github.com/lengow/plugin-prestashop/issues/145)) ([6cd8d0c](https://github.com/lengow/plugin-prestashop/commit/6cd8d0ce736a5ad0f4699e8038a21052e030cf85))
* **import:** [PCMT-1895] stop recording import errors on healthy orders ([#146](https://github.com/lengow/plugin-prestashop/issues/146)) ([0a7b909](https://github.com/lengow/plugin-prestashop/commit/0a7b9097945333c1b6a37a4248a82248df8f6a99))
* **import:** stop splitting returning buyers into duplicate customer accounts ([#148](https://github.com/lengow/plugin-prestashop/issues/148)) ([e21fc69](https://github.com/lengow/plugin-prestashop/commit/e21fc692fba289e320688da155689d528237bd09))

## [4.2.2](https://github.com/lengow/plugin-prestashop/compare/v4.2.1...v4.2.2) (2026-08-19)


### Bug Fixes

* **export:** skip invalid dynamic field names ([#137](https://github.com/lengow/plugin-prestashop/issues/137)) ([9205078](https://github.com/lengow/plugin-prestashop/commit/9205078b5888834e2886e15c9a183f8f843d1c16))

## [4.2.1](https://github.com/lengow/plugin-prestashop/compare/v4.2.0...v4.2.1) (2026-08-13)


### Bug Fixes

* **export:** handle null field names ([#130](https://github.com/lengow/plugin-prestashop/issues/130)) ([7621fc0](https://github.com/lengow/plugin-prestashop/commit/7621fc06e118827ad0fb3e9965dd8cb9fb859331))
* **install:** [PCMT-1837] decode compressed API responses ([#131](https://github.com/lengow/plugin-prestashop/issues/131)) ([a975b92](https://github.com/lengow/plugin-prestashop/commit/a975b92688c4ed55337e656fddfb1d23e8e311fa))


### Miscellaneous

* rewrite build archive script ([#133](https://github.com/lengow/plugin-prestashop/issues/133)) ([81c405b](https://github.com/lengow/plugin-prestashop/commit/81c405ba51e07683df295c7576a3b971144ac0ca))

## [4.2.0](https://github.com/lengow/plugin-prestashop/compare/v4.1.0...v4.2.0) (2026-07-29)


### Features

* **shipping:** handle mondial relay version 4 ([#118](https://github.com/lengow/plugin-prestashop/issues/118)) ([a4ea216](https://github.com/lengow/plugin-prestashop/commit/a4ea216a704edd9e6ec3c6fe0e983ea106b71a76))


### Bug Fixes

* **import:** prevent customer merging on shared relay emails ([#120](https://github.com/lengow/plugin-prestashop/issues/120)) ([316fe4b](https://github.com/lengow/plugin-prestashop/commit/316fe4b45cf006b4eb62acdf652815c5666e4721))
* **orders:** fallback billing address to shipping address and clean up phone placeholders ([#112](https://github.com/lengow/plugin-prestashop/issues/112)) ([035c433](https://github.com/lengow/plugin-prestashop/commit/035c4339e6a0efe032a9ba4cba774919205bd02d))
* recognize MariaDB duplicate-key message when registering hooks ([#122](https://github.com/lengow/plugin-prestashop/issues/122)) ([516e6b4](https://github.com/lengow/plugin-prestashop/commit/516e6b422e7ce8d1cd5bf44ece0a3382cfbd8989))

## [4.1.0](https://github.com/lengow/plugin-prestashop/compare/v4.0.2...v4.1.0) (2026-06-18)


### Features

* **colissimo:** add support for colissimo v2/v3 ([#111](https://github.com/lengow/plugin-prestashop/issues/111)) ([bd63794](https://github.com/lengow/plugin-prestashop/commit/bd6379459b29e6f850df361a422d84abde693cc5))


### Bug Fixes

* add back webservice php files and redirect to front controllers ([#104](https://github.com/lengow/plugin-prestashop/issues/104)) ([b6a16c9](https://github.com/lengow/plugin-prestashop/commit/b6a16c945aeca1e711d6c297ace9ef062182ca51))
* **admin:** [PCMT-1557] fix processing_fees not displaying as Processing Fees ([#102](https://github.com/lengow/plugin-prestashop/issues/102)) ([99e7493](https://github.com/lengow/plugin-prestashop/commit/99e749390b694f234cc22cde0b2db6ff24d81e84))
* **cancel:** fix cancel reasons not applied on cancel events, also move the selectors to the top when the relevant order state is selected, only if applicable. ([#84](https://github.com/lengow/plugin-prestashop/issues/84)) ([163ad47](https://github.com/lengow/plugin-prestashop/commit/163ad47118b0338af5230c30316b63cb80731fa3))
* prevent SQL duplicate error while installing hooks ([#110](https://github.com/lengow/plugin-prestashop/issues/110)) ([a24ef12](https://github.com/lengow/plugin-prestashop/commit/a24ef12733b1309e0d1d58d32293ebe1c93761f4))
* **shipping:** fix shipping method always send to Amazon ([#88](https://github.com/lengow/plugin-prestashop/issues/88)) ([bff6f7f](https://github.com/lengow/plugin-prestashop/commit/bff6f7ff67cd28f4f5dda05e05c03a28afc6cb77))
* **shipping:** only send carrier_name when carrier code is "Other" for Amazon compatibility ([#114](https://github.com/lengow/plugin-prestashop/issues/114)) ([07cb3db](https://github.com/lengow/plugin-prestashop/commit/07cb3db8a880dec78ec7fb899e492fbfe49b4336))

## [4.0.2](https://github.com/lengow/plugin-prestashop/compare/v4.0.1...v4.0.2) (2026-06-03)


### Bug Fixes

* **admin:** add version parameter to js and css to avoid caching issues ([#98](https://github.com/lengow/plugin-prestashop/issues/98)) ([45a2e67](https://github.com/lengow/plugin-prestashop/commit/45a2e67c71d450e4ce1125e97c4fa41fb7a4b4e4))
* **export:** nullable string in LengowFeed::formatFields() ([#94](https://github.com/lengow/plugin-prestashop/issues/94)) ([71d06aa](https://github.com/lengow/plugin-prestashop/commit/71d06aa87b083c42ad17365575ffe712f5040f7a))
* **export:** prevent null supplier reference fatal during product export ([#101](https://github.com/lengow/plugin-prestashop/issues/101)) ([5a65c14](https://github.com/lengow/plugin-prestashop/commit/5a65c1454b1dce5ad88e0d2d0f29061dec8dd79e))
* **install:** accept nullable string in LengowMain::cleanData() ([#93](https://github.com/lengow/plugin-prestashop/issues/93)) ([8c6840f](https://github.com/lengow/plugin-prestashop/commit/8c6840f7d9073f9033af201ff008fe51ee3af6e5))
* **translations:** [PCMT-1573] add missing status_refunding translation and STATE_REFUNDING constant ([#97](https://github.com/lengow/plugin-prestashop/issues/97)) ([8ce760f](https://github.com/lengow/plugin-prestashop/commit/8ce760f4f4521208aed17b7fc87fc24870277c4c))


### Miscellaneous

* update build ([#106](https://github.com/lengow/plugin-prestashop/issues/106)) ([f653e47](https://github.com/lengow/plugin-prestashop/commit/f653e47ae25b7c9eb4ef6bb563185eae5c5f7a98))

## [4.0.1](https://github.com/lengow/plugin-prestashop/compare/v4.0.0...v4.0.1) (2026-04-22)


### Bug Fixes

* **install:** fix possible issues on v4.0 install ([#89](https://github.com/lengow/plugin-prestashop/issues/89)) ([57feac8](https://github.com/lengow/plugin-prestashop/commit/57feac8fab0313e198b610a3e926cb578dc6f178))

## [4.0.0](https://github.com/lengow/plugin-prestashop/compare/v3.9.4...v4.0.0) (2026-04-02)


### ⚠ BREAKING CHANGES

* upgrade to prestashop 9 ([#76](https://github.com/lengow/plugin-prestashop/issues/76))

### Features

* upgrade to prestashop 9 ([#76](https://github.com/lengow/plugin-prestashop/issues/76)) ([08dd4da](https://github.com/lengow/plugin-prestashop/commit/08dd4dafdfde85abc41ddf248e0f1143430ac612))

## [3.9.4](https://github.com/lengow/plugin-prestashop/compare/v3.9.3...v3.9.4) (2025-12-08)


### Bug Fixes

* **install:** [PCMT-1182] fix installation of plugin ([#72](https://github.com/lengow/plugin-prestashop/issues/72)) ([1acfd7a](https://github.com/lengow/plugin-prestashop/commit/1acfd7a9dbc95b2f1559d2feaa602f5d52849575))

## [3.9.3](https://github.com/lengow/plugin-prestashop/compare/v3.9.2...v3.9.3) (2025-11-21)


### Bug Fixes

* **install:** [PCMT-1074] Fix back office route by flushing caches on install/uninstall ([#69](https://github.com/lengow/plugin-prestashop/issues/69)) ([f23a15e](https://github.com/lengow/plugin-prestashop/commit/f23a15e94f16ed13e6653f6c2822e6eda4f88583))

## [3.9.2](https://github.com/lengow/plugin-prestashop/compare/v3.9.1...v3.9.2) (2025-11-17)


### Bug Fixes

* **importOrders:** [PCMT-1059] prestashop order duplicated in the cms ([#67](https://github.com/lengow/plugin-prestashop/issues/67)) ([5655fc6](https://github.com/lengow/plugin-prestashop/commit/5655fc64db6cf2591bf5b31d6b7847b718a1f31b))

## [3.9.1](https://github.com/lengow/plugin-prestashop/compare/v3.9.0...v3.9.1) (2025-10-27)


### Bug Fixes

* **backoffice:** [PCMT-1001] adjust product block alignment in order view ([#65](https://github.com/lengow/plugin-prestashop/issues/65)) ([12b956e](https://github.com/lengow/plugin-prestashop/commit/12b956e3a4bf4e2796e141a06402fff459056547))

## [3.9.0](https://github.com/lengow/plugin-prestashop/compare/v3.8.0...v3.9.0) (2025-10-03)


### Features

* **fastOrder:** [PCMT-845] fast order import prestashop ([#63](https://github.com/lengow/plugin-prestashop/issues/63)) ([e48c894](https://github.com/lengow/plugin-prestashop/commit/e48c8942b4154aaecb2d2e3a1452f0cc9251729d))


### Bug Fixes

* **cicd:** Upgrade Release Please ([#61](https://github.com/lengow/plugin-prestashop/issues/61)) ([37e08e8](https://github.com/lengow/plugin-prestashop/commit/37e08e89b7564dbbba808c2aacbb530bca769be4))
* **refundReason:** [PCMT-707] Fix issue on lengow_refund_reason display ([#59](https://github.com/lengow/plugin-prestashop/issues/59)) ([9cc8db1](https://github.com/lengow/plugin-prestashop/commit/9cc8db18b1f102bb0ffaed5c957017def0dc5c3d))
* **shipping method:** [PCMT-884] Fix carrier not found with matching of shipping method - add fallback ([#64](https://github.com/lengow/plugin-prestashop/issues/64)) ([5eeea69](https://github.com/lengow/plugin-prestashop/commit/5eeea69a880e330c1ff848bbdad91af4a56c1d45))

## [3.8.1](https://github.com/lengow/plugin-prestashop/compare/v3.8.0...v3.8.1) (2025-09-01)


### Bug Fixes

* **refundReason:** [PCMT-707] Fix issue on lengow_refund_reason display ([#59](https://github.com/lengow/plugin-prestashop/issues/59)) ([9cc8db1](https://github.com/lengow/plugin-prestashop/commit/9cc8db18b1f102bb0ffaed5c957017def0dc5c3d))

## [3.8.0](https://github.com/lengow/plugin-prestashop/compare/v3.7.1...v3.8.0) (2025-08-12)


### Features

* **customerGroup:** [PCMT-599] prestashop add customer group assignment during order import ([#53](https://github.com/lengow/plugin-prestashop/issues/53)) ([16429ad](https://github.com/lengow/plugin-prestashop/commit/16429ad8cab3622a05323f9b377a9d57dcbe3a7d))


### Bug Fixes

* **carriers:** [PCMT-768] fix carrier disabled in the selectobox ([#56](https://github.com/lengow/plugin-prestashop/issues/56)) ([6b279ac](https://github.com/lengow/plugin-prestashop/commit/6b279ac6c2872b6312c5f62d291131fc95baed7f))
* **marketplaces:** [PCMT-738] fix condition where id could be 0 ([#55](https://github.com/lengow/plugin-prestashop/issues/55)) ([df360a7](https://github.com/lengow/plugin-prestashop/commit/df360a7a937714b40326015569cf2f447e9222a4))
* **matchProduct:** [PCMT-620] will find the product order with legacy field reference_product ([#57](https://github.com/lengow/plugin-prestashop/issues/57)) ([2217852](https://github.com/lengow/plugin-prestashop/commit/2217852ae7446ab9f42084143bc9afff6f048a41))


### Miscellaneous

* **standards:** [PCMT- 441] prestashop add code quality tester ([#49](https://github.com/lengow/plugin-prestashop/issues/49)) ([0e8c186](https://github.com/lengow/plugin-prestashop/commit/0e8c186b54bffdd60d7a95b9827b63bdeff1ccb4))

## [3.7.1](https://github.com/lengow/plugin-prestashop/compare/v3.7.0...v3.7.1) (2025-05-21)


### Bug Fixes

* **update:** [PCMT-494] prestashop plugin fix upgrade for 3.7.0 and 3.7.1 ([#52](https://github.com/lengow/plugin-prestashop/issues/52)) ([9e2a17b](https://github.com/lengow/plugin-prestashop/commit/9e2a17bb41d5255cfbc0ce63b0b2d4234da8811b))
* **upgrade:** [PCMT-494] rename update_3.7.0php to update_3.7.0.php ([#50](https://github.com/lengow/plugin-prestashop/issues/50)) ([304dfba](https://github.com/lengow/plugin-prestashop/commit/304dfba1b05628f0c43005af721af0d7a9baeb2c))

## [3.7.0](https://github.com/lengow/plugin-prestashop/compare/v3.6.1...v3.7.0) (2025-05-12)


### Features

* **refund:** [PCMT-304] refund full order v2 ([#47](https://github.com/lengow/plugin-prestashop/issues/47)) ([98729b6](https://github.com/lengow/plugin-prestashop/commit/98729b6a7e09978518796387bffb8ef279267b41))


### Bug Fixes

* **plugin:** [PCMT-364] add field in order side page for add shipping method to action from valid value ([#46](https://github.com/lengow/plugin-prestashop/issues/46)) ([5ae5a57](https://github.com/lengow/plugin-prestashop/commit/5ae5a57b1b4909c7eb225e77c52c1837201f3694))

## [3.6.1](https://github.com/lengow/plugin-prestashop/compare/v3.6.0...v3.6.1) (2025-04-07)


### Miscellaneous

* **standard:** fix code standards for prestashop ([#43](https://github.com/lengow/plugin-prestashop/issues/43)) ([b778116](https://github.com/lengow/plugin-prestashop/commit/b778116d61b8e172dde054a5809c3da00f59d4bb))

## [3.6.0](https://github.com/lengow/plugin-prestashop/compare/v3.5.10...v3.6.0) (2025-04-07)


### Features

* **mondial-relay:** add support for mondial relay v3 ([#41](https://github.com/lengow/plugin-prestashop/issues/41)) ([1e2e8a1](https://github.com/lengow/plugin-prestashop/commit/1e2e8a17ca4481910d4a5012dbc8e6eaa2076875))

## [3.5.10](https://github.com/lengow/plugin-prestashop/compare/v3.5.9...v3.5.10) (2025-01-31)


### Bug Fixes

* **export:** [PST-22252] add missing with, height and depth product properties in the export ([#38](https://github.com/lengow/plugin-prestashop/issues/38)) ([c3782cc](https://github.com/lengow/plugin-prestashop/commit/c3782ccd0f0e97dfcc817e1730f72bfc5b9f1234))

## [3.5.9](https://github.com/lengow/plugin-prestashop/compare/v3.5.8...v3.5.9) (2024-12-13)


### Bug Fixes

* **categories:** [PST-22027] Fix categories rollback ([#36](https://github.com/lengow/plugin-prestashop/issues/36)) ([7dc1f45](https://github.com/lengow/plugin-prestashop/commit/7dc1f458deb62675ea31439e2b02d4758733dcc3))

## [3.5.8](https://github.com/lengow/plugin-prestashop/compare/v3.5.7...v3.5.8) (2024-12-09)


### Bug Fixes

* **export:** [PST-22027] ignore Root category from breadcrumb ([#33](https://github.com/lengow/plugin-prestashop/issues/33)) ([ba8b29a](https://github.com/lengow/plugin-prestashop/commit/ba8b29ab38aa1d37b8100e9a73517f3da9257fb1))
* **settings:** [PST-21910] change preprod to sandbox word ([#32](https://github.com/lengow/plugin-prestashop/issues/32)) ([da61a11](https://github.com/lengow/plugin-prestashop/commit/da61a110bb8edcc1b9e954d84feb1915d15ffdc7))

## [3.5.7](https://github.com/lengow/plugin-prestashop/compare/v3.5.6...v3.5.7) (2024-10-10)


### Bug Fixes

* **connector:** [ECP-112] rate limit request for prestashop ([#27](https://github.com/lengow/plugin-prestashop/issues/27)) ([6395ed9](https://github.com/lengow/plugin-prestashop/commit/6395ed9a6bc5f69abcafdf45cf65ee424f41b72a))
* **cron:** don't crash when (canceled) product have 0 qty ([#29](https://github.com/lengow/plugin-prestashop/issues/29)) ([2047093](https://github.com/lengow/plugin-prestashop/commit/2047093666143f6514a5ffb9c109c4dd1e684036))
* **orders:** [PST-21861] fix extra field cut by the char ([#30](https://github.com/lengow/plugin-prestashop/issues/30)) ([154ba64](https://github.com/lengow/plugin-prestashop/commit/154ba6456e709c9f7317e05bcf1224294116da74))


### Miscellaneous

* **ci-cd:** automatically update release-please version in files ([#25](https://github.com/lengow/plugin-prestashop/issues/25)) ([ff16ff8](https://github.com/lengow/plugin-prestashop/commit/ff16ff85a59881dc2c471a533bc44bce596347dd))
* **cicd:** Add a CI job to generate plugin checksums ([#26](https://github.com/lengow/plugin-prestashop/issues/26)) ([54e705b](https://github.com/lengow/plugin-prestashop/commit/54e705bc190dcbdd755d83a89c965dea0baa3195))

## [3.5.6](https://github.com/lengow/plugin-prestashop/compare/v3.5.5...v3.5.6) (2024-09-23)


### Bug Fixes

* **lengow:** [ECP-108] Change lengow's logo for the new logo ([#22](https://github.com/lengow/plugin-prestashop/issues/22)) ([741e513](https://github.com/lengow/plugin-prestashop/commit/741e513c494344f339c92bac775a10bbbc85eb23))
* **orders:** [PST-21738] prestashop orders from mirakl are not imported ([#23](https://github.com/lengow/plugin-prestashop/issues/23)) ([3c50b2d](https://github.com/lengow/plugin-prestashop/commit/3c50b2d5725403f45a8250a6cfe6a844a557965f))

## [3.5.5](https://github.com/lengow/plugin-prestashop/compare/v3.5.4...v3.5.5) (2024-08-28)


### Bug Fixes

* **products:** [PST-21685] Prestashop problem display product with version 3.5.4 ([#21](https://github.com/lengow/plugin-prestashop/issues/21)) ([ac663ec](https://github.com/lengow/plugin-prestashop/commit/ac663ecf6e3673e3a3df8915f19cddeac71645ae))


### Miscellaneous

* add version composer ([#19](https://github.com/lengow/plugin-prestashop/issues/19)) ([f8202a3](https://github.com/lengow/plugin-prestashop/commit/f8202a3ace406d578385a3fc535a0200dcdb988c))
* add version in composer.json ([f8202a3](https://github.com/lengow/plugin-prestashop/commit/f8202a3ace406d578385a3fc535a0200dcdb988c))
* add version in composer.json ([#18](https://github.com/lengow/plugin-prestashop/issues/18)) ([6d3aa63](https://github.com/lengow/plugin-prestashop/commit/6d3aa63c6702e434d7d8483bbb9b2fd02e277307))

>>>>>>> c407e0f5d26e7633b7a080a00d7eb917b49c3ce3
## [3.5.4](https://github.com/lengow/plugin-prestashop/compare/v3.5.3...v3.5.4) (2024-08-22)


### Features

* **cicd:** Add a besic CI to the project ([#15](https://github.com/lengow/plugin-prestashop/issues/15)) ([3c6c19c](https://github.com/lengow/plugin-prestashop/commit/3c6c19c0aae423409828aaf8cdbffa911c9acf6b))

* **import:** [ECP-96] nb days sync could be inf at 1 ([#14](https://github.com/lengow/plugin-prestashop/issues/14)) ([5b2d575](https://github.com/lengow/plugin-prestashop/commit/5b2d575ba1853022fcdb240cda74b55795e6780a))


### Bug Fixes

* **plugins:** [ECP-101] fix syntax - change version ([#14](https://github.com/lengow/plugin-prestashop/issues/14)) ([5b2d575](https://github.com/lengow/plugin-prestashop/commit/5b2d575ba1853022fcdb240cda74b55795e6780a))

* **plugins:** [PST-21540] Prestashop hook callable in main class ([#14](https://github.com/lengow/plugin-prestashop/issues/14)) ([5b2d575](https://github.com/lengow/plugin-prestashop/commit/5b2d575ba1853022fcdb240cda74b55795e6780a))

* **plugins:** [PST-21540] config for disable email and order status change ([#14](https://github.com/lengow/plugin-prestashop/issues/14)) ([5b2d575](https://github.com/lengow/plugin-prestashop/commit/5b2d575ba1853022fcdb240cda74b55795e6780a))


### Miscellaneous

* **clean:** Remove obsolete files ([3c6c19c](https://github.com/lengow/plugin-prestashop/commit/3c6c19c0aae423409828aaf8cdbffa911c9acf6b))
* **docs:** Precise Changelog file type ([3c6c19c](https://github.com/lengow/plugin-prestashop/commit/3c6c19c0aae423409828aaf8cdbffa911c9acf6b))

## Changelog


=============================================================
Version 3.5.4
=============================================================
    - BugFix: nb days for sync could be less than 1
    - BugFix: config for disabled sending email when order status changes actionOrderStatusUpdate
=============================================================
Version 3.5.3
=============================================================
 - BugFix: fix same product id registred for lengow order line
 - BugFix: fix get order from lengow order returning false in specific case
 - BugFix: security fixes with Db escaping
 - BugFix: move module product key from versioning
 - Feature: add configuration select type of anonymization of email customer for order
 - Feature: change api plan to api restrictions
=============================================================
Version 3.5.2
=============================================================
  - BugFix: FBA orders amazon_us default address data
  - BugFix: admin orders urls fixed
  - Feature: log php error shutdown
=============================================================
Version 3.5.1
=============================================================
 - BugFix: address relay company updated
 - BugFix: parameters link in the footer
 - BugFix: nameParser typehint
 - Feature: Add phone number to the order information in the "Lengow" tab
 - Feature: Lengow tracker is disabled
=============================================================
Version 3.5.0
=============================================================
 - BugFix: Mutlishop get store on store 0
 - BugFix: fix semantic carrier matching by name and label
 - BugFix: identify business orders with payment_terms and billing infos
 - Feature: Return tracking management during shipment
 - Feature: Filters on product export page
 - Feature: Hook newOrders activation from config import orders
 - Feature: Add name parser if the only data available for customer name is fullname
=============================================================
Version 3.4.7
=============================================================
 - BugFix  : product_price, original_price in OrderDetail
 - BugFix  : synchronize order number 5 tries to API
=============================================================
Version 3.4.6
=============================================================
 - Feature : Switch env from config prod/preprod
 - Feature : partial_refunded new state to accept
 - BugFix  : flush lengow config on uninstall
 - BugFix  : add memory_limit for sync and export
=============================================================
Version 3.4.5
=============================================================

 - Feature:  Toolbox file details
 - Feature:  Log import params initialized
 - Feature:  Anonymize customer address e-mail in config
 - Bugfix:   Vat number sync update
 - Bugfix:   Order duplicate when delivery_address_id changes
 - Bugfix:   php8.1 address strings data not be null

=============================================================
Version 3.4.4
=============================================================

 - Bugfix: Fixed compatible versions to unlock module installation in Prestashop 8.0
 - Bugfix: Fixed Tools::jsonDecode() and Tools::jsonEncode() functions for json_decode() and json_encode
 - Bugfix: Fixed import of orders in Prestashop backoffice due to the error in LengowAddress.php
 - Bugfix: Fix import customer from order
 - Bugfix: Add ProductAttribute in LengowCart.php for compability for Prestashop 8 during import order in backoffice
 - Bugfix: Fix of the recording of the tracking_number when updating the status of an order on the backoffice side
 - Bugfix: Deprecated hooks update in LengowHook.php

=============================================================
Version 3.4.3
=============================================================

 - Bugfix: The display of the order list and export product catalog when mode debug of Prestashop is actived

=============================================================
Version 3.4.2
=============================================================

    - Feature: Integration of an internal toolbox with all Lengow information for support
    - Feature: Removal of compatibility with PrestaShop 1.5
    - Feature: Adding the PHP version in the toolbox
    - Feature: Modification of the fallback urls of the Lengow Help Center
    - Feature: Adding extra field update date in external toolbox
    - Feature: Regular update of marketplace data in carrier matching
    - Bugfix: Add compatibility with 1.7.8.1
    - BugFix: [Import] Loading of order types at each order synchronization

=============================================================
Version 3.4.1
=============================================================

    - Bugfix: Add compatibility with 1.7.8

=============================================================
Version 3.4.0
=============================================================

    - Feature: Integration of order synchronization in the toolbox webservice
    - Feature: Retrieving the status of an order in the toolbox webservice
    - Feature: Removal of compatibility with PrestaShop 1.4

=============================================================
Version 3.3.2
=============================================================

    - Bugfix: [export] Correction of the GET selection parameter for export

=============================================================
Version 3.3.1
=============================================================

    - Feature: Outsourcing of the toolbox via webservice
    - Feature: Setting up a modal for the plugin update
    - Feature: Addition of the JSON field in the order template
    - Bugfix: Retrieving the main shop url for feed and cron urls

=============================================================
Version 3.3.0
=============================================================

    - Feature: Integration of the new connection process

=============================================================
Version 3.2.4
=============================================================

    - Feature: [import] Add compatibility with 1.7.7.x versions of PrestaShop
    - Bugfix: [import] Correction of the SQL query retrieving the product by an attribute value
    - Bugfix: Use of the native SQL count to retrieve the number of elements in the grids

=============================================================
Version 3.2.3
=============================================================

    - Feature: Adding new links to the Lengow Help Center and Support
    - Feature: Adding customer_vat_number in admin order detail & lengow_order table
    - Bugfix: Always load iframe over HTTPS

=============================================================
Version 3.2.2
=============================================================

    - Feature: [import] Addition of order types in the order management screen
    - Feature: [import] Addition of the currency conversion option in the order option panel
    - Feature: [import] Integration of the region code in the delivery and billing addresses
    - Bugfix: Add isset in case some var were unset causing multiple php notice
    - Bugfix: Update of the access token when recovering an http 401 code

=============================================================
Version 3.2.1
=============================================================

    - Bugfix: [export] Change condition for find combinations attributes
    - Bugfix: Addition of the http 201 code in the success codes

=============================================================
Version 3.2.0
=============================================================

    - Feature: Adding compatibility with php 7.3
    - Feature: [import] Protection of the import of anonymized orders
    - Feature: [import] Protection of the import of orders older than 3 months
    - Feature: Refactoring and optimization of the connector class
    - Feature: Optimization of API calls for synchronisation of orders and actions
    - Feature: Display of an alert when the plugin is no longer up to date
    - Feature: Renaming from Preprod Mode to Debug Mode
    - Bugfix: Refactoring and optimization of dates with the correct locale
    - Bugfix: [import] Enhanced security for orders that change their marketplace name

=============================================================
Version 3.1.4
=============================================================

    - Bugfix: [import] Removed compatibility with version 3 of the Mondial Relay plugin

=============================================================
Version 3.1.3
=============================================================

    - Feature: [import] vat number registration on delivery and billing addresses
    - Bugfix: Recovery of all active shops when searching by token
    - Bugfix: Implementation of dynamic link in templates for JS and CSS scripts
    - Bugfix: [import] Use of semantic matching when shipping methods are empty

=============================================================
Version 3.1.2
=============================================================

    - Feature: [export] Refactoring and optimization of product data recovery
    - Feature: [export] Add isbn field in export feed for PrestaShop 1.7
    - Bugfix: [import] Moving email templates for PrestaShop 1.7
    - Bugfix: Fixed the module update process

=============================================================
Version 3.1.1
=============================================================

    - Feature: [import] Optimization of the order recovery system
    - Feature: [import] Setting up a cache for synchronizing catalogs ids
    - Feature: [action] Refactoring and optimization of actions on orders
    - Feature: [import] Add semantic search for carrier match
    - Feature: [export] Add price_wholesale field in export feed
    - Bugfix: [import] Updating Mondial Relay data in the specific plugin table
    - Bugfix: [export] Display of disabled products in grid and counter

=============================================================
Version 3.1.0
=============================================================

    - Feature: Registering marketplace data in a json file
    - Feature: Optimization of API calls between PrestaShop and Lengow
    - Feature: Disabling the Lengow tracker and changing the product ID
    - Feature: Add meta_title field in legacy export feed
    - Bugfix: [export] Improved deletion of duplicate headers
    - Bugfix: [action] Management of orders waiting to return from the marketplace
    - Bugfix: count() parameter must be an array for php 7.2
    - Bugfix: [action] Caching legacy export data
    - Bugfix: Correction on the number of products per page in the pagination
    - Bugfix: Update of the lengow_order table directly after the creation of the PrestaShop order

=============================================================
Version 3.0.5
=============================================================

    - Bugfix: [export] Deleting duplicate fields case-sensitive
    - Bugfix: [export] Add default value for excluded products array
    - Bugfix: [export] Recovering parent images when no image is selected for the combination
    - Bugfix: [export] Retrieving a default id_lang for product selection

=============================================================
Version 3.0.4
=============================================================

    - Feature: Adding links to the new Lengow help center
    - Feature: [action] Generating a generic error message when the Lengow API is unavailable
    - Bugfix: [export] Data recovery for custom fields
    - Bugfix: [import] Send email enabled for the report email
    - Bugfix: [import] Array to string conversion for order comments
    - Bugfix: [export] Modifying Legacy Fields for Image Fields
    - Bugfix: [import] New parameter in updateQty() function for version 1.7.3
    - Bugfix: [import] Improved security to avoid duplicate synchronization
    - Bugfix: [export] Product is ignored when it has faulty combinations

=============================================================
Version 3.0.3
=============================================================

    - Feature: [import] Improved logs on carrier matching
    - Bugfix: Switching from boolean to integer for checkbox type data
    - Bugfix: Additional verification for non-case sensitive Databases
    - Bugfix: [export] Improved recovery of the store's export settings

=============================================================
Version 3.0.2
=============================================================

    - Feature: Adding refunded status to order filters
    - Feature: Add drop-down list for number of items per page for products & orders
    - Feature: Protocol change to https for API calls
    - Feature: Implementation of the matching of shipping methods in carrier matching
    - Feature: Managing delivery_date and custom_carrier parameters for sending action
    - Feature: Check and complete an order not imported if it is canceled or refunded
    - Bugfix: Optimizing the display of errors in the order screen
    - Bugfix: [action] Correction of the dates of creation and update of the actions
    - Bugfix: [action] Deleting the shipping_date parameter in the action check request
    - Bugfix: Deleting the indefinite index user_id in the connector
    - Bugfix: Language code recovery for the Lengow iframe
    - Bugfix: Lengow multi-tab installation problem in the PrestaShop menu

=============================================================
Version 3.0.1
=============================================================

    - Feature: Complete refactoring of the installation and update processes
    - Bugfix: Add indexes to database to speed up the display of product and order grids
    - Bugfix: [export] Migration from global product selection to a multi-shop selection
    - Bugfix: [export] Retrieval of all export settings for older versions
    - Bugfix: [export] Recovering the right shop name for older versions
    - Bugfix: [export] Change image_product attribute for legacy fields
    - Bugfix: [action] Removing of action errors when orders are completed

=============================================================
Version 3.0.0
=============================================================

    - Feature: Full rewrite for the new platform Lengow
    - Feature: Add new lengow Dashboard
    - Feature: Add new product selection by shop
    - Feature: Add new lengow order with new page
    - Feature: Add new help page
    - Feature: Add new Toolbox page with all Lengow data
    - Feature: Add new legals page
    - Feature: Add new lengow simple tag
    - Feature: Add new carrier matching
    - Feature: New lengow settings with cleaning old options
    - Feature: Creating new accounts directly from the module
    - Feature: Management actions and error return
    - Feature: Add new actions: re-import, resend and re-sync orders

=============================================================
Version 2.2.11
=============================================================
    - [action] Sending an action in v3 only for orders imported in v3
    - Registering marketplace data in a json file
    - [import] Enhanced security to avoid duplicate orders following v2 / v3 migration
    - [import] Order management with multiple packages per address
    - [export] Change declaration for the setMedia() function for php 7.2
    - [export] Transforming the weight into float variable for php 7.2

=============================================================
Version 2.2.10
=============================================================
    - [export] Added product URL rewriting compatibility with PrestaShop > 1.7.1
    - [import] Added compatibility with the new 4.x version of the Colissimo Simplicite plugin
    - [export] Get a specific ean, upc or reference when product attribute is equal at 1
    - [import] Get delivery phone number when billing and shipping addresses are the same
    - [import] If orderDate -> comments is an empty array
    - Check IP server for the checklist of plugin configuration check
    - Adding class definition for lengow_logs_import for compatibility with version 1.7.4
    - Added a new parameter in the updateQty() function for compatibility with version 1.7.3
    - [export] Deleting a product from the Lengow selection directly in SQL query
    - Adding links to the new Lengow help center

=============================================================
Version 2.2.9
=============================================================

    - Bugfix: [export] Retrieval of the Lengow selection for the multi-shop
    - Bugfix: [export] Get specific product images by shop
    - Bugfix: [action] Get additional argument if argument list is empty
    - Bugfix: [action] Recovery and display of the return of the api
    - Bugfix: [action] Don't send default value for additional argument

=============================================================
Version 2.2.8
=============================================================

    - Bugfix: [import] Stop import for order without billing address
    - Bugfix: [import] Get a specific state for order shipping by marketplace

=============================================================
Version 2.2.7
=============================================================

    - Feature: [action] Add new carrier_name parameter for action
    - Bugfix: [import] Fix bug import order with tracking data

=============================================================
Version 2.2.6
=============================================================

    - Feature: [export] Get a specific format for csv stream
    - Feature: [import] Get product when reference begins by numbers
    - Bugfix: Change tabs attribute by lengowTabs for PrestaShop 1.7.1.1
    - Bugfix: [import] Delete import for orders in accepted status

=============================================================
Version 2.2.5
=============================================================

    - Feature: Rewrite for compatibility with the new PrestaShop validator
    - Feature: Deleting the override folder for compatibility with PrestaShop 1.7
    - Bugfix: [export] Add anchor for product url
    - Bugfix: [export] Add export features option for PrestaShop 1.4
    - Bugfix: [import] Add a correction for dom colissimo
    - Bugfix: [import] No translation in lengow log controller
    - Bugfix: [action] Get marketplace return and errors in logs
    - Bugfix: [action] Notice for default value in description argument
    - Bugfix: [tracking] Add a correction for PrestaShop 1.7 in hookOrderConfirmation

=============================================================
Version 2.2.4
=============================================================

    - Feature: [import] Add new verification for create generate email function
    - Feature: [import] Add new root for synchronise order with Lengow
    - Feature: [import] Add new verification in matching products for compatibility with older versions of Lengow plugins
    - Feature:[import] Add new function to removes non-Lengow products from cart
    - Bugfix: [import] Change $this by $this→id in changeIdOrderState() for Presta 1.4
    - Bugfix: [action] Fix bug with order action root

=============================================================
Version 2.2.3
=============================================================

    - Feature: Add new parameters in marketplace call action with default value
    - Bugfix: Change simple tag with new variables
    - Bugfix: [import] Get full_name field in order API

=============================================================
Version 2.2.2
=============================================================

    - Feature: [import] Add new legacy_code in marketplace class
    - Feature: Add compatibility with PrestaShop 1.7

=============================================================
Version 2.2.1
=============================================================

    - Feature: [import] Import process compatible with v2 and v3 platform Lengow at the same time

=============================================================
Version 2.2.0
=============================================================

    - Feature: [import] Compatibility V2/V3 for import process

=============================================================
Version 2.1.1
=============================================================

    - Feature: [export] Better data cleansing for Export
    - Bugfix: [export] Fix stream with false columns -> empty attributes
    - Bugfix: [export] Fix setAdditionalFields() and override
    - Bugfix: [export] Fix selection of default fields if no field is selected
    - Bugfix: [import] Fix import of several times the same product
    - Bugfix: [import] Fix Importing more than one product (version 1.4)
    - Bugfix: [import] Fix reimport order option
    - Bugfix: [import] Fix notice index not found in getStateLengow()

=============================================================
Version 2.1
=============================================================

    - Feature: Full rewrite of import and export processes
    - Feature: [import] Compatibility with advanced stock management
    - Feature: [export] New LengowFeed class
    - Feature: [export] New LengowFile class
    - Feature: Security updates - SQL injection
    - Feature: [import] Search markeplace carrier improved
    - Feature: Compatibility with PrestaShop Cron Editor
    - Feature: Better exception management
    - Feature: New log writing process
    - Feature: [export] Export in file improved
    - Feature: Create interface LengowObject
    - Feature: Compatibility with Prestasop 1.4 improved
    - Feature: [export] Export selected features
    - Feature: [import] Validate order process rewritten for orders imported
    - Feature: [import] Removal of "Force prices" option
    - Feature: Removal of Feed Management
    - Feature: [import] Order comment from marketplaces imported
    - Bugfix: [import] Fix Reset lengow import

=============================================================
Version 2.0.9
=============================================================

    - Feature: [import] Better compatibility with relay (SoColissimo & Mondial Relay)
    - Feature: [export] Export with timeout
    - Feature: [import] Multiple report email address option
    - Feature: File manager and loader

=============================================================
Version 2.0.7
=============================================================

    - Feature: [import] Possibility of importing a chosen order
    - Feature: [import] Force import orders shipped by markeplaces option
    - Feature: Check override folder
    - Feature: [import] Matching with marketplace shipping method option
    - Feature: [import] Fictitious email option
    - Feature: [import] Import report email option
    - Bugfix: Fix of several minor bugs

=============================================================
Version 2.0.5.3
=============================================================


    - Feature: Improve webservice (Show module version, prestashop version, get last logs)
    - Feature: [import] Add option to ignore processing fee
    - Feature: Tagcapsule - Take the first group
    - Feature: Add webservice to migrate products selection from module v1
    - Feature: Write un temp file during export
    - Bugfix: [export] Fix stream param for export
    - Bugfix: Fix warning with 1.4 version
    - Bugfix: Fix tracking amazon and cdiscount
    - Bugfix: Fix bug with tagcapulse

=============================================================
Version 2.0.5.1
=============================================================

    - Feature: [import] Force product option improvements
    - Feature: Add new internal IPS
    - Feature: [import] Disable mail during import
    - Bugfix: [export] Fix image export
    - Bugfix: Fix warning with tagcapsule
    - Bugfix: Fix bug with 1.4 installation

=============================================================
Version 2.0.5
=============================================================

    - Feature: Add option show or not feed management
    - Feature: Send tracking when it's filled
    - Feature: [export] Add function to add value in export
    - Feature: Use set instead of updateValue in Configuration for mail
    - Feature: Now compatible with PrestaShop 1.6
    - Feature: Improve zipcode verification
    - Feature: Improve logs report
    - Feature: Add try/catch on validateOrder
    - Feature: Add posibility to hide feed management
    - Bugfix: [import] Fix Payment error
    - Bugfix: [import] Fix wrong carrier after import
    - Bugfix: [import] Fix import bug with minimal quantity

=============================================================
Version 2.0.4.4
=============================================================

    - Feature: Add option show or not feed management
    - Feature: [export] Add option to merge parent and children image

=============================================================
Version 2.0.4.3
=============================================================

    - Feature: [import] Display message when order is already processing
    - Feature: Choose ID Product for tagcapsule
    - Feature: Traductions
    - Feature: [import] Matching carrier

=============================================================
Version 2.0.4.2
=============================================================

    - Feature: Add logs tab in B.O
    - Feature: [import] Full debug mode during import

=============================================================
Version 2.0.4.1
=============================================================

    - Feature: [import] Update debug message
    - Feature: [import] Add Hook ValidateLengowOrder
    - Feature: [import] public function hookActionValidateLengowOrder
    - Feature: [import] Add ZipCode validation
    - Feature: [import] Allow to export only product when specify IDs
    - Feature: [import] Update webservices log import
    - Bugfix: [export] Fix publish/Unpublish product in lengow tab
    - Bugfix: Fix Tagcapsule

=============================================================
Version 2.0.4
=============================================================

    - Feature: Warning if plugin is outdated
    - Feature: [import] Block import if another is already running
    - Feature: Always show IP Address in checklist configuration
    - Feature: Now save mail settings in database
    - Feature: [import] Skip order if is already imported or stopped during process
    - Feature: [import] Add import log table
    - Feature: [import] logs action in webservice Lengow
    - Feature: [import] Add option to force import disabled product or out of stock
    - Feature: [import] Now compatible with soColissimo
    - Feature: [import] Matching API Field for better product search
    - Feature: [import] Prevent PrestaShop bug when advanced stock is enabled
    - Feature: [import] Force carrier is modified by ValidateOrder
    - Feature: [import] Block commands when product came from different warehouse
    - Feature: [import] Add compatibility with Mondial Relay
    - Feature: [import] Add order action to reimport order
    - Feature: [import] Add order action to synchronize IDs
    - Bugfix: Fix with tagcapsule
    - Bugfix: [import] Fix bug with tax on invoice details
    - Bugfix: Fix fatal error when uninstalling module in 1.4 version
    - Bugfix: Fix bug during 1.4.2.5 installation
    - Bugfix: Fix update tracking info on Amazon

=============================================================
Version 2.0.3.2
=============================================================

    - Feature: [import] Lastname and firstname inverted during import in delivery address
    - Feature: [import] Add try/catch during import
    - Feature: [import] Replace DB::getValue by ExecuteS in import
    - Feature: [import] Search product by UPC, SKU, ID, Reference
    - Bugfix: Fix bug with tagcapsule (Confirmation and payment)
    - Bugfix: [import] Fix Clean phone method during import

=============================================================
Version 2.0.3
=============================================================

    - Feature: Allow override
    - Feature: Add check configuration
    - Feature: [export] Allow export feature without product variations
    - Feature: Add log api
    - Feature: Add log files list in admin modules
    - Bugfix: [export] Fix - Possible warning during export
    - Bugfix: [import] Fix - Disable mail during import (1.4)

=============================================================
Version 2.0.2
=============================================================

    - Feature: [export] Allow to export disabled products
    - Feature: [export] Add manual export get parameters
    - Feature: [export] Add attribute list selection to export
    - Bugfix: [import] Fix - Import product with ID, EAN and SKU
    - Bugfix: Fix - SSL mode on tracker
    - Bugfix: Fix - Url export and import where multishop is active
    - Bugfix: Fix other minors bug

=============================================================
Version 2.0.1
=============================================================

    - Feature: [import] Add cron to import
    - Bugfix: Fix - Tracker
    - Bugfix: Fix other minors bug
