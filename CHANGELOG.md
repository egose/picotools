## [0.62.0](https://github.com/egose/picotools/compare/v0.61.0...v0.62.0) (2026-12-09)

### Features

* **model-profile:** compose profile and caller system messages ([fc73681](https://github.com/egose/picotools/commit/fc73681dab6fe6cdd3989a80bfeac13f4b25872e))

## [0.61.0](https://github.com/egose/picotools/compare/v0.60.0...v0.61.0) (2026-12-09)

### Features

* **model-profile:** add profile-level system message ([0f6af1b](https://github.com/egose/picotools/commit/0f6af1b699496cc3e83de756bcd57aa4c8abd5e1))
* **model-profile:** enable streaming responses by default ([552276c](https://github.com/egose/picotools/commit/552276c2b368ca8d383dc7ed0a50e2803a819633))

## [0.60.0](https://github.com/egose/picotools/compare/v0.59.0...v0.60.0) (2026-11-13)

### Features

* add namespace support to create, update, and list profiles ([d8269c1](https://github.com/egose/picotools/commit/d8269c1fffa4268897477495c978461930427a91))

### Documentation

* mark the Kubernetes profile task complete with test evidence ([cbd9702](https://github.com/egose/picotools/commit/cbd9702ff3fb31fa054614bb9a604d0e15ea034c))

## [0.59.0](https://github.com/egose/picotools/compare/v0.58.0...v0.59.0) (2026-11-13)

### Features

* add optional context switching command ([4ffabdd](https://github.com/egose/picotools/commit/4ffabddac3eabc339a25e3c6702c78cd59987a6b))

## [0.58.0](https://github.com/egose/picotools/compare/v0.57.1...v0.58.0) (2026-11-13)

### Features

* add kubernetes profile tool and tests ([b99aa16](https://github.com/egose/picotools/commit/b99aa16afa1a5c6fd45ab7be04a052cfa4084385))

### Documentation

* document k8s-profile usage and task notes ([aa940ad](https://github.com/egose/picotools/commit/aa940ad197589a29bcc0342aa3c498fe71172c15))

## [0.57.1](https://github.com/egose/picotools/compare/v0.57.0...v0.57.1) (2026-10-15)

## [0.57.0](https://github.com/egose/picotools/compare/v0.56.0...v0.57.0) (2026-10-09)

### Features

* add custom responses provider support ([cde5012](https://github.com/egose/picotools/commit/cde5012c64c3062631a7e903505614a7dd9c740f))

## [0.56.0](https://github.com/egose/picotools/compare/v0.55.0...v0.56.0) (2026-10-09)

### Features

* allow local HTTP custom endpoints and expand validation ([d5c4c97](https://github.com/egose/picotools/commit/d5c4c976f437d75d9589a2c5bcbd442ff9caa30a))

## [0.55.0](https://github.com/egose/picotools/compare/v0.54.2...v0.55.0) (2026-10-06)

### Features

* allow slashed model names in profile validation ([892f564](https://github.com/egose/picotools/commit/892f5640ac5f04c25f5d46748fd6527190d519bc))

### Documentation

* refresh remediation notes and benchmark environment details ([06a12fb](https://github.com/egose/picotools/commit/06a12fb8f99fdf8ddf9baf207cd65cdcfa642d56))

## [0.54.2](https://github.com/egose/picotools/compare/v0.54.1...v0.54.2) (2026-08-24)

### Bug Fixes

* add signing hint when commit-tree fails ([0212fe5](https://github.com/egose/picotools/commit/0212fe59af4f9286abec771eb7d9af6396f6e72e))

## [0.54.1](https://github.com/egose/picotools/compare/v0.54.0...v0.54.1) (2026-08-24)

### Bug Fixes

* preserve commit signing in isolated commits ([1e5fc82](https://github.com/egose/picotools/commit/1e5fc82fad203d3ca73d67b63c16a5c005299d9a))

## [0.54.0](https://github.com/egose/picotools/compare/v0.53.1...v0.54.0) (2026-08-24)

### Features

* add relaxed commit plan normalization ([21c9cce](https://github.com/egose/picotools/commit/21c9cce47f8c51ac43582333d8a247121c916b4f))

## [0.53.1](https://github.com/egose/picotools/compare/v0.53.0...v0.53.1) (2026-08-24)

### Bug Fixes

* ignore unresolved placeholder scopes and update prompt guidance ([ce3a19a](https://github.com/egose/picotools/commit/ce3a19adcbaab5bf48c0014bc0558bf3cec5ce88))

## [0.53.0](https://github.com/egose/picotools/compare/v0.52.0...v0.53.0) (2026-08-24)

### Features

* add optional GPG public key display to profile details ([94e92ec](https://github.com/egose/picotools/commit/94e92ec8fa08209175abe8b289087d3c43ac0107))
* harden commit planning, validation, and apply flow ([7b54310](https://github.com/egose/picotools/commit/7b543108890e986dc60f249a379333e0eba6e424))
* harden git-profile storage, validation, and prompt handling ([e66b2dc](https://github.com/egose/picotools/commit/e66b2dc433cfaa4a257132b0b6299d78222fd7a7))
* harden model-profile and git-clean-branches contracts ([49d61c9](https://github.com/egose/picotools/commit/49d61c97b1656e65acdbd33e3cfb7c3af433bffd))

### Bug Fixes

* avoid subshell command substitution in usage output ([dc57a68](https://github.com/egose/picotools/commit/dc57a689bc5b042f91da894b71e1a79d7449f8bb))

### Documentation

* document git-commit contracts and remediation notes ([635e6a2](https://github.com/egose/picotools/commit/635e6a2bf756d0d18045edce258764cb60666acf))
* silence shellcheck false positives in test hooks ([86d6b88](https://github.com/egose/picotools/commit/86d6b88362f333db331aafe3b4b1f68bb48d4bd8))

## [0.52.0](https://github.com/egose/picotools/compare/v0.51.0...v0.52.0) (2026-08-19)

### Features

* report pull request auth selection ([bd5b972](https://github.com/egose/picotools/commit/bd5b9723dc76385ad83341e3e1e14c28dfc192d2))

## [0.51.0](https://github.com/egose/picotools/compare/v0.50.0...v0.51.0) (2026-08-19)

### Features

* add PAT editing to profile update flow ([7bd518d](https://github.com/egose/picotools/commit/7bd518d872a7d25fb27ab594cd8afe110c60a499))

## [0.50.0](https://github.com/egose/picotools/compare/v0.49.0...v0.50.0) (2026-08-19)

### Features

* add git profile PAT support and PR auth precedence ([8ca5bf3](https://github.com/egose/picotools/commit/8ca5bf3f1b5d3634b4a087ddb6fcd274c83b9790))

## [0.49.0](https://github.com/egose/picotools/compare/v0.48.0...v0.49.0) (2026-07-29)

### Features

* stage baseline updates during pre-commit retries ([518c47a](https://github.com/egose/picotools/commit/518c47a8753afdb91f4bbc6ad5c983e9aefd0833))

## [0.48.0](https://github.com/egose/picotools/compare/v0.47.0...v0.48.0) (2026-07-28)

### Features

* add commit planning and workspace-aware tool updates ([dc3c0a9](https://github.com/egose/picotools/commit/dc3c0a950407b401b9e8397b8e16d0e2b4067797))
* add path filtering for workspace planning and commits ([1900731](https://github.com/egose/picotools/commit/19007311f2518203b48a69aa1abe6cfad74f56ba))
* add path-file scoped planning support ([931dc66](https://github.com/egose/picotools/commit/931dc66a0669573f612cb615e000a64403f17646))

## [0.47.0](https://github.com/egose/picotools/compare/v0.46.0...v0.47.0) (2026-07-28)

### Features

* add asdf CLI installer tool ([a853aae](https://github.com/egose/picotools/commit/a853aae17ef26aa39ca0dfa65af43e8ba7205d25))

## [0.46.0](https://github.com/egose/picotools/compare/v0.45.0...v0.46.0) (2026-07-27)

### Features

* add gh-release-assets for release asset exports ([32830e5](https://github.com/egose/picotools/commit/32830e5d32cdad66733aac30ab95f536b890d7d7))
* split pre-commit config into a bootstrap commit during apply ([c00359f](https://github.com/egose/picotools/commit/c00359fa057a0cbbd5ada9a16b539dd802612ec5))

## [0.45.0](https://github.com/egose/picotools/compare/v0.44.0...v0.45.0) (2026-07-10)

### Features

* add inotify watch reporting tool and docs ([8caac87](https://github.com/egose/picotools/commit/8caac8776178212fd47e0af94cfad72efd62d540))

### Bug Fixes

* improve commit command quoting in previews ([bd0a4d0](https://github.com/egose/picotools/commit/bd0a4d0cac7e5c15ed32e791ea49089de026deb6))

## [0.44.0](https://github.com/egose/picotools/compare/v0.43.1...v0.44.0) (2026-07-07)

### Features

* add pre-commit hook upgrade tool ([5412948](https://github.com/egose/picotools/commit/54129485d4f93abcb086b20108d13f3c94fbde5f))

## [0.43.1](https://github.com/egose/picotools/compare/v0.43.0...v0.43.1) (2026-07-07)

### Bug Fixes

* surface duplicate-file validation errors and refine retry guidance ([4bd8519](https://github.com/egose/picotools/commit/4bd85199ef1cc79987e5941e0e1c05e6190e59d6))

## [0.43.0](https://github.com/egose/picotools/compare/v0.42.0...v0.43.0) (2026-07-07)

### Features

* add stricter commit plan validation guidance and raw response diagnostics ([7c573d8](https://github.com/egose/picotools/commit/7c573d86008b54c7c88b4602639b9996c615aac9))

## [0.42.0](https://github.com/egose/picotools/compare/v0.41.0...v0.42.0) (2026-07-07)

### Features

* handle fenced commit plans and retry invalid responses ([6631500](https://github.com/egose/picotools/commit/6631500726881d8438cf4861ba1017b521144c04))

### Documentation

* update author name references ([81e5003](https://github.com/egose/picotools/commit/81e5003bb6146625acd14d3bb399853f00a9ee41))

## [0.41.0](https://github.com/egose/picotools/compare/v0.40.1...v0.41.0) (2026-06-29)

### Features

* improve commit plan output and PR metadata handling ([8731508](https://github.com/egose/picotools/commit/87315084c2641270f94fe51a07a98f1ff19d49ad))

## [0.40.1](https://github.com/egose/picotools/compare/v0.40.0...v0.40.1) (2026-06-22)

### Bug Fixes

* preserve nested export maps when rewriting package manifests ([6f81b68](https://github.com/egose/picotools/commit/6f81b682eb6c9ef8d1221bac3a9ded415e21101b))

## [0.40.0](https://github.com/egose/picotools/compare/v0.39.0...v0.40.0) (2026-06-21)

### Features

* add line wrapping capability to box library ([3be6d54](https://github.com/egose/picotools/commit/3be6d54c46c64158ca85f1dd4f341cf76e1acb8e))
* wrap long lines in commit plan output ([0adcc15](https://github.com/egose/picotools/commit/0adcc152c9d4bdecf682a8ecef8437b7015441d4))

## [0.39.0](https://github.com/egose/picotools/compare/v0.38.0...v0.39.0) (2026-06-18)

### Features

* add npm-publish-package tool ([9b645a8](https://github.com/egose/picotools/commit/9b645a832557d9670785ad90ef5e00c467f9140d))
* report detailed updates in gh-actions-upgrade ([2d44f39](https://github.com/egose/picotools/commit/2d44f39494936729d59e753834c35bc255d395c9))
* report detailed updates in pip-upgrade ([13dc36c](https://github.com/egose/picotools/commit/13dc36cf9e253890f7f2254835d20d0e892380f1))

### Bug Fixes

* reset highlight after tool name in interactive selector ([81a286f](https://github.com/egose/picotools/commit/81a286faf8ee4b9d892f01859df5b8c08c4b4a9f))

## [0.38.0](https://github.com/egose/picotools/compare/v0.37.0...v0.38.0) (2026-06-15)

### Features

* reuse existing pull request if one is already open ([f5bccd5](https://github.com/egose/picotools/commit/f5bccd59e663e312505a50074307bf503c33cd40))

## [0.37.0](https://github.com/egose/picotools/compare/v0.36.0...v0.37.0) (2026-06-14)

### Features

* add red color utility to UI library ([35b5391](https://github.com/egose/picotools/commit/35b5391e491460e4659dffe10f22388bd027c419))
* color-code semver segments in upgrade list ([375e33c](https://github.com/egose/picotools/commit/375e33cef78b316f2b924e3dedda7f724c451f13))

## [0.36.0](https://github.com/egose/picotools/compare/v0.35.0...v0.36.0) (2026-06-12)

### Features

* add shared UI, prompt, and command resolution helpers for interactive tools ([24aa42b](https://github.com/egose/picotools/commit/24aa42b380a20b14ed65bc396153ea4e4c6b09e0))
* improve shared CLI UX and enforce commit header length ([f88f22a](https://github.com/egose/picotools/commit/f88f22a52f0558f5d0e21316e37bfc33a91bc97e))

## [0.35.0](https://github.com/egose/picotools/compare/v0.34.0...v0.35.0) (2026-06-11)

### Features

* add optional GPG secret configuration to git-release-setup ([359712e](https://github.com/egose/picotools/commit/359712e70d5866424eeab2c11bd47656780822ce))

## [0.34.0](https://github.com/egose/picotools/compare/v0.33.1...v0.34.0) (2026-06-11)

### Features

* add named PAT token profile management ([7662c8f](https://github.com/egose/picotools/commit/7662c8fc49dfdc63a271eae576b8174178f77284))
* support configuring and using git-api profiles for PR operations ([44ef5fb](https://github.com/egose/picotools/commit/44ef5fb8346ad0b34fd029653f00f61ee8920c7d))

## [0.33.1](https://github.com/egose/picotools/compare/v0.33.0...v0.33.1) (2026-06-11)

### Code Refactoring

* rename config directory to git-profile ([7712477](https://github.com/egose/picotools/commit/771247774a2d248c4c661a68a121080e9275f38b))

## [0.33.0](https://github.com/egose/picotools/compare/v0.32.1...v0.33.0) (2026-06-11)

### Features

* add git-release-setup tool for release workflow repository setup ([1a93809](https://github.com/egose/picotools/commit/1a93809a9a743ce1b790e170378f89f9b8ffb6f7))

### Bug Fixes

* rename context directory to git-profiles ([58da171](https://github.com/egose/picotools/commit/58da1716b0e1be89cd77dee4613918f33dff5671))

## [0.32.1](https://github.com/egose/picotools/compare/v0.32.0...v0.32.1) (2026-06-11)

### Bug Fixes

* correct context directory path ([33c6d17](https://github.com/egose/picotools/commit/33c6d17bddb74d90041c8a7094ba7b126fdcee0d))

## [0.32.0](https://github.com/egose/picotools/compare/v0.31.0...v0.32.0) (2026-06-10)

### Features

* add dynamic width and truncation to box utility ([a462114](https://github.com/egose/picotools/commit/a462114916318a0724d3a0a8a762c5212b651729))
* implement dynamic width commit plan display ([529f0c0](https://github.com/egose/picotools/commit/529f0c0968a581f7e108f36f5cd553175f7c52ed))

## [0.31.0](https://github.com/egose/picotools/compare/v0.30.0...v0.31.0) (2026-06-10)

### Features

* add AI-powered pull request title generation ([c6b3f22](https://github.com/egose/picotools/commit/c6b3f22637ccf36758f6c03f0e02184c10b1e288))
* add box drawing utility ([e44b769](https://github.com/egose/picotools/commit/e44b76933d45cdb60a9b0accfe7be77e2ee54493))
* add colored request logging ([829b4c5](https://github.com/egose/picotools/commit/829b4c5d8a97412e2eb0261e9a23614a9fa9b013))
* format commit plan and colorize output ([6433ccd](https://github.com/egose/picotools/commit/6433ccd4f818782cd842852593862ed2ca5f0077))

## [0.30.0](https://github.com/egose/picotools/compare/v0.29.0...v0.30.0) (2026-06-09)

### Features

* add gh-actions-upgrade tool ([5307c70](https://github.com/egose/picotools/commit/5307c70ae686142876c50c8fbc8691d50e51b350))
* improve git-commit error handling and execution preview ([77d9ac2](https://github.com/egose/picotools/commit/77d9ac29b3fe7a1a7e499125714a36221bc1e06e))

### Bug Fixes

* correct git-profile config directory path ([89c226e](https://github.com/egose/picotools/commit/89c226e557feef4c50dd0eb691f0f40ac5def780))

### Code Refactoring

* pluralize config directory name ([723bc35](https://github.com/egose/picotools/commit/723bc3517a84f0a4bfe7bbdd3b0f8433037625c7))

## [0.29.0](https://github.com/egose/picotools/compare/v0.28.2...v0.29.0) (2026-06-04)

### Features

* add clone command to clone repositories using profile SSH key ([9cdb966](https://github.com/egose/picotools/commit/9cdb9664dd5d44c09be7ea3136f82ed3cdd5865f))

## [0.28.2](https://github.com/egose/picotools/compare/v0.28.1...v0.28.2) (2026-06-04)

## [0.28.1](https://github.com/egose/picotools/compare/v0.28.0...v0.28.1) (2026-06-04)

## [0.28.0](https://github.com/egose/picotools/compare/v0.27.0...v0.28.0) (2026-05-28)

### Features

* support optional fallback model provider ([25d390c](https://github.com/egose/picotools/commit/25d390c12cc20b4c402f23b62366567dc20b7843))

## [0.27.0](https://github.com/egose/picotools/compare/v0.26.0...v0.27.0) (2026-05-08)

### Features

* improve interactive prompt input handling and selector key parsing ([fccd5d9](https://github.com/egose/picotools/commit/fccd5d94ec5cc6fffa1924790fce54aae1317562))
* mask secret input with asterisks in interactive terminals ([84da2b0](https://github.com/egose/picotools/commit/84da2b014fefff10cfd61ca0c2077ba4a5e98ef3))

## [0.26.0](https://github.com/egose/picotools/compare/v0.25.0...v0.26.0) (2026-05-07)

### Features

* strip trailing numeric suffix from derived branch scope ([9000864](https://github.com/egose/picotools/commit/9000864e5e430e62d321a1d9b5095ee3fa6bfe0a))

## [0.25.0](https://github.com/egose/picotools/compare/v0.24.0...v0.25.0) (2026-05-06)

### Features

* improve package.json handling in license tool ([2cd9db2](https://github.com/egose/picotools/commit/2cd9db238530e29dd916b69560a458101508ca5b))

## [0.24.0](https://github.com/egose/picotools/compare/v0.23.0...v0.24.0) (2026-05-06)

### Features

* add license tool ([983a655](https://github.com/egose/picotools/commit/983a655bf7d77b577dbf82c822d93cd7190362d1))

## [0.23.0](https://github.com/egose/picotools/compare/v0.22.0...v0.23.0) (2026-05-05)

### Features

* enhance tool capabilities and automation logic ([797497e](https://github.com/egose/picotools/commit/797497e0b305a6f69a9d6c896201d4a927d2e31b))
* support base branch resolution for pull requests ([736965f](https://github.com/egose/picotools/commit/736965f74940552ace7296c67c3463ef3f367f1c))

### Documentation

* update bash tool conventions and README ([16c2e7a](https://github.com/egose/picotools/commit/16c2e7acb9c0560f81b5f41030f5132ed08d2ef3))

### Code Refactoring

* implement standardized temp file management and command discovery ([2d1ef18](https://github.com/egose/picotools/commit/2d1ef1871b2a4bec8fe3648b0a8c1ed08414c087))

## [0.22.0](https://github.com/egose/picotools/compare/v0.21.1...v0.22.0) (2026-05-05)

### Features

* add --debug flag to all tools ([de5d62f](https://github.com/egose/picotools/commit/de5d62f59b6e1ef34b16229c764faec64ef36c8f))
* add --pr option to create pull requests via git-api ([510acc7](https://github.com/egose/picotools/commit/510acc73933766a1477e599fd35d82ddb3b75b16))
* add configure command and token persistence to git-api ([6475567](https://github.com/egose/picotools/commit/64755677cd55a3eb834bca0dd3dac70d954454c6))
* add debug logging and curl timeout to model-provider ([1e42874](https://github.com/egose/picotools/commit/1e4287422f9820589d5212a3f9607ae7644473cd))
* add debug logging and handle oversized diffs in git-commit ([19a2568](https://github.com/egose/picotools/commit/19a2568a225e5f09c15eaa9690a7c4d2dcc08058))
* add git-api tool for calling GitHub REST operations by operationId ([1756049](https://github.com/egose/picotools/commit/1756049d62f397b830cebb60d9aecf59da51ce50))

### Code Refactoring

* verify load script exists in candidate lib directories ([9b8216a](https://github.com/egose/picotools/commit/9b8216a1d95eeee3882c1cde8db61a949bd944ec))

## [0.21.1](https://github.com/egose/picotools/compare/v0.21.0...v0.21.1) (2026-05-04)

### Bug Fixes

* use leaf package name for derived monorepo scopes ([d200047](https://github.com/egose/picotools/commit/d2000476bea19a1a15dcbae8cde8d70d205278cc))

## [0.21.0](https://github.com/egose/picotools/compare/v0.20.0...v0.21.0) (2026-05-04)

### Features

* add hidden prompt helper for secret values ([3dac515](https://github.com/egose/picotools/commit/3dac515c9337533796b5bb8abf86327ca71cc373))
* hide API key input in model-provider prompts ([769995e](https://github.com/egose/picotools/commit/769995e08d92ed79d7c01af04eacec27a983655e))
* prompt to run asdf install after updating tool versions ([e445491](https://github.com/egose/picotools/commit/e44549191964499d9794599d1f36f0b371f60237))
* use jq --rawfile for chat completion prompt bodies ([3f54e37](https://github.com/egose/picotools/commit/3f54e37878781dce7fb7f91746b85c82be14f82b))

## [0.20.0](https://github.com/egose/picotools/compare/v0.19.0...v0.20.0) (2026-05-04)

### Features

* add --push flag to git-commit ([0780be4](https://github.com/egose/picotools/commit/0780be4416213b122d0bc5053798afcb4549ac0e))

## [0.19.0](https://github.com/egose/picotools/compare/v0.18.0...v0.19.0) (2026-05-04)

### Features

* derive scope from monorepo module when branch scope is unavailable ([56694fd](https://github.com/egose/picotools/commit/56694fd758dfe3d8ebbbbafe06773992962d22ba))
* prefer package.json name for monorepo scope ([00bf408](https://github.com/egose/picotools/commit/00bf4087c959b7f36fba16e9c3c3a9c935e62519))

## [0.18.0](https://github.com/egose/picotools/compare/v0.17.0...v0.18.0) (2026-05-03)

### Features

* add ci to allowed commit types ([944aea2](https://github.com/egose/picotools/commit/944aea2a8f401431aca49b55bd0db5fe6770cb19))
* support file-based message arguments in model-provider ([cf7bd47](https://github.com/egose/picotools/commit/cf7bd47e61282dfe6a775a90e093d0191b12013f))
* use file-based messaging for git-commit LLM requests ([b1c0e70](https://github.com/egose/picotools/commit/b1c0e7056bf2a31c9a2a8249f151cdd4e889cf9e))

### Documentation

* update bash tool conventions for picotools loading and shared helpers ([f8667b7](https://github.com/egose/picotools/commit/f8667b768eeb015e01b2827e8a89fcb9a9c57665))

## [0.17.0](https://github.com/egose/picotools/compare/v0.16.0...v0.17.0) (2026-05-02)

### Features

* add asdf-upgrade tool ([ca76ddd](https://github.com/egose/picotools/commit/ca76ddd20fa0a437ee1a8ccf536480f9bd6af11e))
* add multi-select prompt utilities ([0ab3616](https://github.com/egose/picotools/commit/0ab36160b4aa3bea5ec3259c4f2a2d9d3a214763))
* improve git-commit pre-commit execution and path resolution ([f04d85f](https://github.com/egose/picotools/commit/f04d85f44caa6892f5a4688373c7e7dfb3757981))

## [0.16.0](https://github.com/egose/picotools/compare/v0.15.0...v0.16.0) (2026-05-01)

### Features

* change context update to sequential field selection ([9034dab](https://github.com/egose/picotools/commit/9034dab2575c207f910a375d565b1581608cc685))

## [0.15.0](https://github.com/egose/picotools/compare/v0.14.0...v0.15.0) (2026-05-01)

### Features

* add ssh-add on start preference and commands subcommand ([a7ab2c2](https://github.com/egose/picotools/commit/a7ab2c2e3e184c1bd1c91b49598f15f0e2d0cc4d))
* add utilization metrics and color-coded sizing indicators ([cdebe7a](https://github.com/egose/picotools/commit/cdebe7a77381518332e69c7ec39a9ca1280bc93b))
* log progress during pre-commit check attempts ([31e4a40](https://github.com/egose/picotools/commit/31e4a40aba1a4ec7f1c0c80d3142c8baf4bfcd26))
* support ANSI escape sequences in table alignment ([483efbb](https://github.com/egose/picotools/commit/483efbb3614bc552b0f470a24893f7f458917582))

### Code Refactoring

* modernize shell patterns and tool-versions parsing ([24baa0d](https://github.com/egose/picotools/commit/24baa0dd32fdc6b55ef292d82e7e7f1bb8b3dce3))

## [0.14.0](https://github.com/egose/picotools/compare/v0.13.0...v0.14.0) (2026-05-01)

### Features

* remove interactive selection from list command ([10b9b24](https://github.com/egose/picotools/commit/10b9b249f8037c213ed64425e3760828ff1e20aa))

## [0.13.0](https://github.com/egose/picotools/compare/v0.12.0...v0.13.0) (2026-05-01)

### Features

* add interactive selection prompt supporting arrow-key navigation ([602bd03](https://github.com/egose/picotools/commit/602bd034a4163bb9f924a808fcf8d875b252da43))
* add worktree awareness and remote head filtering to git-clean-branches ([95e1247](https://github.com/egose/picotools/commit/95e12475fc51d2de45b6569747774a3ee39b8dcf))
* migrate tools to use interactive selection prompt ([0b18dea](https://github.com/egose/picotools/commit/0b18dea17c6d4ebc855c480792921f974291582f))

## [0.12.0](https://github.com/egose/picotools/compare/v0.11.0...v0.12.0) (2026-04-30)

### Features

* add --pre-commit-retries option to git-commit ([68a9d24](https://github.com/egose/picotools/commit/68a9d243ffffc84c69cfb5a52ba4eaa08a8001e8))

## [0.11.0](https://github.com/egose/picotools/compare/v0.10.0...v0.11.0) (2026-04-30)

### Features

* implement --apply mode, scope overrides, and pre-commit integration ([15c87f2](https://github.com/egose/picotools/commit/15c87f2364fd60db91bf78fe7cea69580e8e181b))

## [0.10.0](https://github.com/egose/picotools/compare/v0.9.0...v0.10.0) (2026-04-29)

### Features

* add custom provider support to model-provider ([088de86](https://github.com/egose/picotools/commit/088de8644ba19224d5330cba24ee7e76c6d33f70))

## [0.9.0](https://github.com/egose/picotools/compare/v0.8.0...v0.9.0) (2026-04-29)

### Features

* add git-commit tool ([1886558](https://github.com/egose/picotools/commit/1886558cb108f3a65361bcde0449a2c474db1a47))
* add model-provider script ([4dd7803](https://github.com/egose/picotools/commit/4dd780316548404a803cd5787843b8ddfd75d988))
* add profiles and models commands to model-provider ([f79257b](https://github.com/egose/picotools/commit/f79257be0df7d35743dfc52fdd3e793ab63fd339))

## [0.8.0](https://github.com/egose/picotools/compare/v0.7.0...v0.8.0) (2026-04-28)

### Features

* add git-context script ([f768554](https://github.com/egose/picotools/commit/f76855470e0c8bf449ddd7dafffec45cdda833a3))

### Code Refactoring

* extract shared bash helpers for reusable script logic ([ffbf6e3](https://github.com/egose/picotools/commit/ffbf6e3432f95eb4cd7f7965784c580841905fea))

## [0.7.0](https://github.com/egose/picotools/compare/v0.6.0...v0.7.0) (2026-04-24)

### Features

* add oc-quota-requests script ([248bd64](https://github.com/egose/picotools/commit/248bd648ce9bf7136f2b9d8fc2774056ad213444))

## [0.6.0](https://github.com/egose/picotools/compare/v0.5.1...v0.6.0) (2026-04-22)

### Features

* add oc-route script ([137069c](https://github.com/egose/picotools/commit/137069c9b2eecb522d5166a2a6e11f2e9f225bcf))

## [0.5.1](https://github.com/egose/picotools/compare/v0.5.0...v0.5.1) (2026-04-21)

### Bug Fixes

* **git-clean-task-pr:** resolve bug prompt swallowed by command substitution ([83b5860](https://github.com/egose/picotools/commit/83b5860e4d8434a6e7486561e27f698f8c3b12d9))

## [0.5.0](https://github.com/egose/picotools/compare/v0.4.0...v0.5.0) (2026-04-21)

### Features

* add asdf-clean-unused script ([356c393](https://github.com/egose/picotools/commit/356c3938074390de3f52bfc5d990687d2d50a269))

## [0.4.0](https://github.com/egose/picotools/compare/v0.3.0...v0.4.0) (2026-04-20)

### Features

* add git-clean-task-pr script ([199d049](https://github.com/egose/picotools/commit/199d0495d9257ab2c1f36f69ea764a6d87ba9ea1))

## [0.3.0](https://github.com/egose/picotools/compare/v0.2.0...v0.3.0) (2026-04-19)

### Features

* add git-clean-branches ([1e6272b](https://github.com/egose/picotools/commit/1e6272baface3e267a66fe337221e77e991fd5ea))

## [0.2.0](https://github.com/egose/picotools/compare/v0.1.1...v0.2.0) (2026-04-19)

### Features

* add gh-repo-sync ([c3dd50a](https://github.com/egose/picotools/commit/c3dd50a483e836caf1a7fb17a0bb4181d5a9b548))

## [0.1.1](https://github.com/egose/picotools/compare/v0.1.0...v0.1.1) (2026-04-19)

## [0.1.0](https://github.com/egose/picotools/compare/v0.0.2...v0.1.0) (2026-04-19)

### Features

* add initial tools ([1a57403](https://github.com/egose/picotools/commit/1a57403f5fbff8bd8bc2b604b938bf6dd6214033))

## 0.0.2 (2026-04-19)
