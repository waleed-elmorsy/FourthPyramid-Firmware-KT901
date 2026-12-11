# FourthPyramid KT901 firmware

Verified firmware files for this module. Every file below was checked with SHA-256
against the pin embedded in the vendor tool for this module before inclusion.

## Files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `HORUS-OPEN.enc` | 13414428 | `c91c33ded3fd571fa66a5583bbd27ca214841cb713d8ea31f505a7c454b68fd1` |
| `HORUS-DDWRT.enc` | 50411548 | `fb31f206e80ca5efba5737b4ce07e6a82f2e6ddc0cdbea542b035ac2a5f1b7f4` |
| `BASEM-DDWRT.enc` | 27811868 | `ea2dbe0f4ae59c44413f9ae53ddcb79fac4d658e218ccded2a966de1baa4ad83` |
| `ABORAGHDA-DDWRT.enc` | 19599388 | `66c7621e4278000c43bf09a2ba85299b86359a83d6da88939e49809d0cf030bb` |
| `boot-original.enc` | 524316 | `5d007804f21839ef7e130194d9df357fba744bc3bddc23d19bac227f8b340c7b` |
| `boot-pandora.enc` | 524316 | `f89ca26f0b669feb2bc2b98d82c0c124d30962b6d6b84643c09c4fb749f01f9d` |
| `matching-mtd-rw.enc` | 4000 | `bbacedbd95ae99f2fa14b0a7c6475bd4eea4b1d2d7ae41686454bd2af7663386` |
| `tool-flash_erase.enc` | 28702 | `f07ccb914692d6c2566816adfc47e2915987aa58f75f8c9f783184b047bc70f5` |
| `tool-nanddump.enc` | 24609 | `11d391fcc8e7fbfc6ddade0b95e9d8cc841e1a2db1d6329d6713baad2c45167d` |
| `tool-nandwrite.enc` | 28701 | `5c2f0d2285a583e3d9c62e171f8df27ab6f136991764d603ab96f31f65ec39de` |

## Embedded / additional verified files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `embedded/direct-ram-root.bin` | 4145186 | `ab9a8604bd9cbc0f51bd9a4bd058b514ebc6998c78ef018f03812387a757ef9b` |
| `embedded/direct-ram-replace.bin` | 33712 | `9dc82feb11c2711eff4f216c7ce6bcd17bb969238080c92b3a5a2546152045db` |
| `embedded/direct-ram-control.bin` | 65408 | `ba0a49590ac74268c01ffef60c178d0264073ae24f78b9a2bd420ec6da3502d1` |
| `embedded/direct-ram-digest.bin` | 9412 | `4e56dbc1de9ec2b1b1cab92f66f1f9268ea4a964173f8dd8ba7a7933b7005d54` |
| `embedded/pandora_appsbl.bin` | 524288 | `98c7d2de2462011cdf11b8932a37c95b3807762fe1f894622256dad49f44b9c2` |
| `embedded/reference/nor-0.bin` | 262144 | `7a7bac71b7bcc87caa3c1f84c18f060385b0241a092cc3e8849627ade756ff48` |
| `embedded/reference/nor-1.bin` | 131072 | `8d140a27f9469f8ccb3a94eaeba60e71434849c26bb42a825f2c615703bbcdf1` |
| `embedded/reference/nor-2.bin` | 393216 | `5d97662b5a07e3e733dc07e96ddaa19ea16d5cb91d56a59c50fed88b3e69fd88` |
| `embedded/reference/nor-3.bin` | 65536 | `373a830f71e0f519965ec4c53466601a2586a5697d4315d4e6f80d20a4d4db79` |
| `embedded/reference/nor-4.bin` | 65536 | `f23d6331b5a1d0db871b0ba20cecebfb3beeeb0baf53f7febb3182c68ab5c07f` |
| `embedded/reference/nor-5.bin` | 65536 | `71189f7fb6aed638640078fba3a35fda6c39c8962e74dcc75935aac948da9063` |
| `embedded/reference/nor-6.bin` | 524288 | `98c7d2de2462011cdf11b8932a37c95b3807762fe1f894622256dad49f44b9c2` |
| `embedded/modules/cmac-reference.ko` | 5568 | `92bbec279ba0cece5367480f8f241ca0d175abbf966c20543db48de721c30062` |
| `embedded/modules/cmac.ko` | 5548 | `d8366930bb6014fdf030263b146eb72efb7f65a79e622dab2aef0c148bb20494` |
| `embedded/modules/crc32c_generic.ko` | 3988 | `189c8ca58b629746f6b360e3bb8d8fbe5ec87e3f219c4442ad908cb13a408460` |
| `embedded/modules/emulation.ko` | 9220 | `ab36e7bb6c597132722e0909b6fa02f4b689fd68f93db32fadc3fd6411c046b0` |
| `embedded/modules/kt901_env_rw-515150.ko` | 10012 | `33bbb0d7dfadbb76c5c6118eb915331be564c5244ba8d3e420a0399f6289e592` |
| `embedded/modules/kt901_env_rw.ko` | 10012 | `93aa14f55787eadc889d3808f0b5daf87cecb4c9da4a919fd9ffc2500e1870cf` |
| `embedded/modules/kt901_nor_rw.ko` | 9752 | `3541d29e6483d0123a9aee507f0f8af1fd35f3bddb30a839c2afb72fdef076d4` |
| `embedded/modules/kt901_ubi_release-3053.ko` | 9224 | `e5bb7f9d34a26f2f6ea03019d165744aed3a0feb1bd6470d2f227b9d2b639c69` |
| `embedded/modules/kt901_ubi_release.ko` | 9220 | `4004dde6d7a7551fd93ca7be69f905d673001f15de77092717077ac70366dcbb` |
| `embedded/modules/reference-3053.ko` | 8640 | `097b8f7b5bcd46aaa3c712773530965fd31deb60a435a021f5584d8a4e7fc6de` |
| `embedded/modules/reference.ko` | 8132 | `ee2541725653649ddca2b7b3d741492b724293cfb35e34cfcff28be735be79ed` |
| `embedded/unify/unify-aboopen-6.1.70.ko` | 10536 | `7576b30780e15c393fdc91e80304e7f6afa90845f43ef938af26ec5eaf67aee6` |
| `embedded/unify/unify-basem-66102.ko` | 10600 | `6d54e9841cefcf36e2767e32fe07e81ab48bba4a4784b6473cebf85f5bcf18e3` |
| `embedded/unify/unify-dd-49337.ko` | 16844 | `23e65939e0eec1e42c1d1bbc47d5d50c17a809dcf01091c586bce6e78f191084` |
| `embedded/unify/unify-horus-515150.ko` | 10604 | `e70240134312a51b6fab30f7ad0651d3b7ca21e01bd05c7701ae611b39147ce2` |
| `embedded/unify/unify-horus901-515150.ko` | 17952 | `43d68e1e4f7ab0ecd62a28e330c2af550c6756565fc1ffd1c748c69e77d05ef7` |
| `embedded/unify/unify-mahrous-6673.ko` | 10600 | `146d310cde648249393a77363b47b2f5993807a30155268ad59131ed0bc99664` |
| `embedded/unify/unify-zyadopen-5.15.167.ko` | 10616 | `33641ff730b80be843e7d42b97e49347c12851cd49527bbd8696d1c9070ff567` |

## Provenance & notes

Source: https://4fourthpyramid.com/api/runtimes/kt901asset/<encrypted_sha256> (KT901 runtime downloader).
Main payloads HORUS-OPEN/HORUS-DDWRT/BASEM-DDWRT/ABORAGHDA-DDWRT pins from kt901_catalog_data inside
the KT901 runtime (verified SHA256 d80f2172fa6622eaca80534de4911d97339ed9f3f62321ed40100e360a38ac00).
Boot/tool .enc payloads and embedded/direct-ram-*.bin pins (encrypted_sha256) from assets901/catalog.json.
.enc/.bin payloads are AES-GCM encrypted as served; the KT901 app decrypts them in memory only.
HORUS-DDWRT.enc is 50411548 bytes (<100MB GitHub limit). Consider Git LFS for large files.
embedded/reference, embedded/pandora_appsbl.bin and embedded/modules|unify/*.ko are extracted from
the signed runtime above (no separate catalog pins); included for completeness.
Note: catalog.json also lists older BASEM-OPEN.enc / basem-root-ubi.enc payloads (and older
BASEM-DDWRT/HORUS-OPEN encrypted hashes) which the server no longer serves (404); not included.

Manifest/pins reference: `catalog.json` in this folder.

Total size: 118834278 bytes. Largest file: 50411548 bytes.
Verify with: `sha256sum -c SHA256SUMS.txt`
