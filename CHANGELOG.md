## [Unreleased]

### Added
- Add `deploy/k8s/overlays/dev/` — dev overlay with single replicas, low
  resource requests, testnet defaults, and a mock (no-persistence) Redis.
- Add `make k8s-dev-up`, `make k8s-dev-down`, and `make k8s-dev-status`
  Makefile targets for local cluster lifecycle management.
- Document dev overlay prerequisites and workflow in `deploy/k8s/README.md`.

# [1.7.0](https://github.com/DevNiola/Prism/compare/v1.6.0...v1.7.0) (2026-11-26)


### Bug Fixes

* broadcast server_shutdown to WebSocket clients on graceful shutdown ([#398](https://github.com/DevNiola/Prism/issues/398)) ([924ab6d](https://github.com/DevNiola/Prism/commit/924ab6d6c6508dfa62ff2e21d5c02ae3d1237170))
* **ci:** fix syntax delimiter in enum_decoder.rs and sync pnpm lockfile for frozen-lockfile ([b847f41](https://github.com/DevNiola/Prism/commit/b847f411f85ac9fb6bdbff575c1619f1ed24577f))
* **ci:** fix syntax delimiter in enum_decoder.rs and sync pnpm lockfile for frozen-lockfile ([a0115cd](https://github.com/DevNiola/Prism/commit/a0115cd3eb734e4e11abfaf849e7a311a228e93d))
* declare jwtSecret, disableSessionAuth and gracefulShutdownTimeoutMs on ServerConfig ([189fe85](https://github.com/DevNiola/Prism/commit/189fe85c621430be5e0f237b8c967761ca91bb6c)), closes [#386](https://github.com/DevNiola/Prism/issues/386)
* **devops:** reconcile stale config — add blocked label and Stellar Wave to PR exemptions ([c3181d2](https://github.com/DevNiola/Prism/commit/c3181d22c194cadca78a0767cc9e44f4e75fd53f)), closes [#418](https://github.com/DevNiola/Prism/issues/418)
* pull current images for Kubernetes latest tags ([f385e9d](https://github.com/DevNiola/Prism/commit/f385e9d7218a996f9c0a7a7a891a2d092ec9a88d))
* register openapiRoute in index.ts (missed during PR 628 conflict resolution) ([abb3522](https://github.com/DevNiola/Prism/commit/abb35228a102877b312369e8b81dafb38df3b01f))
* restore workspace dependencies for frozen installs ([4145414](https://github.com/DevNiola/Prism/commit/41454145cca4abd7b6fc6f1357ccb86b6716971d))
* **server:** drive CORS allowed origins from CORS_ORIGINS config ([8aefd75](https://github.com/DevNiola/Prism/commit/8aefd75c116c4490cc71433b86c9df579cd55002)), closes [#397](https://github.com/DevNiola/Prism/issues/397)
* **theme:** replace hardcoded colors with semantic tokens for dark/light consistency ([00bbe29](https://github.com/DevNiola/Prism/commit/00bbe2910a45aaae46ec0dc390d5190a8261e9aa)), closes [#502](https://github.com/DevNiola/Prism/issues/502) [#493](https://github.com/DevNiola/Prism/issues/493) [#497](https://github.com/DevNiola/Prism/issues/497)
* **web:** cancel pending reconnects when replay is cancelled ([db4f208](https://github.com/DevNiola/Prism/commit/db4f2082713ec24aa6de3affbf7258b8964b3655))
* **web:** hydrate saved decode reports and their network ([ec0e795](https://github.com/DevNiola/Prism/commit/ec0e79559c878f01a2626c14a3233e18cf2c5ead))
* **web:** reconnect interrupted replay streams ([7f041f6](https://github.com/DevNiola/Prism/commit/7f041f6ee7739da1137fc8444e58ee60f87bf495))
* **web:** render the severity badge on restored reports ([52143c7](https://github.com/DevNiola/Prism/commit/52143c7cca03b6c0eb4414fb5ded406a030b48c3))
* **web:** render the severity badge on restored reports ([1b906a4](https://github.com/DevNiola/Prism/commit/1b906a45c8103883c8aa59bcb7f0195795d1b2db))
* **web:** reserve panel layout while replay data loads ([8d9e90e](https://github.com/DevNiola/Prism/commit/8d9e90e7babdb4301d5be2c7f82fe372609fdccf))
* **web:** reserve the complete height of diagnostic rows ([1ce51f7](https://github.com/DevNiola/Prism/commit/1ce51f7a89d44a55bbc4d19c20f24a3424cbd0fe))


### Features

* add /v1/health/live and /v1/health/ready endpoints with Redis readiness check ([3a77d36](https://github.com/DevNiola/Prism/commit/3a77d36c2c228d198a51f0c6334e61b4b4125824)), closes [#389](https://github.com/DevNiola/Prism/issues/389)
* add live preview of changed args in WhatIfEditor ([#503](https://github.com/DevNiola/Prism/issues/503)) ([82a735b](https://github.com/DevNiola/Prism/commit/82a735b0dbb31ed07097d4d527ac3e8cb3bf6f7a))
* add network status indicator to NetworkSwitcher ([#496](https://github.com/DevNiola/Prism/issues/496)) ([ffe2d6a](https://github.com/DevNiola/Prism/commit/ffe2d6a20812011d6d8c04d6df899d1545dabbea))
* add ping/pong keepalive to trace-stream WebSocket server ([2d6e92a](https://github.com/DevNiola/Prism/commit/2d6e92a8f6a223eb0a1525ce5319e18c1bb12cfe)), closes [#387](https://github.com/DevNiola/Prism/issues/387)
* add retry and report-a-bug to ErrorBoundary fallback ([#499](https://github.com/DevNiola/Prism/issues/499)) ([cd0a924](https://github.com/DevNiola/Prism/commit/cd0a924b3acd81a4ed8d68ac650d35674de9cdc9))
* apply per-route rate limits and add X-RateLimit-Reset header ([e307cf3](https://github.com/DevNiola/Prism/commit/e307cf31faa230ceba76d6e9e0aedfa5435c6ffe)), closes [#393](https://github.com/DevNiola/Prism/issues/393)
* **auth:** enforce JWT validation and add token refresh to session auth ([#401](https://github.com/DevNiola/Prism/issues/401)) ([fad12b3](https://github.com/DevNiola/Prism/commit/fad12b3506e301a33c5b5aa79812097aa51b2a21))
* **backend:** add session TTL cleanup and WS expiry notifications ([#405](https://github.com/DevNiola/Prism/issues/405)) ([8824d77](https://github.com/DevNiola/Prism/commit/8824d77aba72813c9815092e00625de0d39714fc))
* **backend:** generate and serve OpenAPI 3.1 spec at /v1/openapi.json ([#400](https://github.com/DevNiola/Prism/issues/400)) ([ad40ac7](https://github.com/DevNiola/Prism/commit/ad40ac793f7537fe5e75ff7955832584b90ba6f0))
* **decode:** add multi-op transaction tests for MultiOpDecoder ([#485](https://github.com/DevNiola/Prism/issues/485)) ([3ba0c2e](https://github.com/DevNiola/Prism/commit/3ba0c2eeafb5c33424874a6f8c0cd77feb4cefa0))
* **decode:** add optimistic UI updates and session link sharing (closes [#22](https://github.com/DevNiola/Prism/issues/22), closes [#23](https://github.com/DevNiola/Prism/issues/23)) ([08ab5c9](https://github.com/DevNiola/Prism/commit/08ab5c9abcd53aef7c8cc618da3911d3a4f9ff6f))
* **devops:** add unified make ci target and local e2e runner to Makefile ([#415](https://github.com/DevNiola/Prism/issues/415)) ([ab34e29](https://github.com/DevNiola/Prism/commit/ab34e292b05a4bafc72ff87e6ba08645408172df))
* **devops:** wire cargo fmt, clippy, and pnpm lint into pre-commit hooks ([#416](https://github.com/DevNiola/Prism/issues/416)) ([0070080](https://github.com/DevNiola/Prism/commit/007008016fbca3b6940d7cf179095b0144a3f2d9))
* **k8s:** add PodDisruptionBudgets and HorizontalPodAutoscalers for web and server ([51c9b26](https://github.com/DevNiola/Prism/commit/51c9b264e71fb61620f4cf0a4f37a9808077e0dc)), closes [#410](https://github.com/DevNiola/Prism/issues/410)
* **metrics:** add Prometheus metrics endpoint with prom-client ([37160f9](https://github.com/DevNiola/Prism/commit/37160f93c18e40fc3941a88a83a34611d696b423)), closes [#399](https://github.com/DevNiola/Prism/issues/399)
* persist BreakpointManager breakpoints to localStorage ([6414608](https://github.com/DevNiola/Prism/commit/6414608f55dbe05fabcc5cb7b03115e3363be866)), closes [#459](https://github.com/DevNiola/Prism/issues/459)
* **replay:** propagate cancellation and timeout to the worker ([#402](https://github.com/DevNiola/Prism/issues/402)) ([1edd172](https://github.com/DevNiola/Prism/commit/1edd17265572fc57da762ea9d8bbbd3c0c7f1d41))
* require session authentication on WebSocket subscribe messages ([9e12f82](https://github.com/DevNiola/Prism/commit/9e12f822c23e56952d818d3d5620ed7c3088f81b)), closes [#388](https://github.com/DevNiola/Prism/issues/388)
* **terraform:** add S3+DynamoDB remote state backend and locking ([b6071ab](https://github.com/DevNiola/Prism/commit/b6071abb73d6cc9864ad0ef49b306d5b85c8f757)), closes [#412](https://github.com/DevNiola/Prism/issues/412)
* truncate long tx hashes in Breadcrumbs with tooltip and copy ([#500](https://github.com/DevNiola/Prism/issues/500)) ([8c9eab4](https://github.com/DevNiola/Prism/commit/8c9eab4ccb5e6a4abe29c8eb4b09ca7b189f0014))
* **ui:** responsive layout for timeline, diff viewer, and comparison on small screens ([#498](https://github.com/DevNiola/Prism/issues/498)) ([39c1e99](https://github.com/DevNiola/Prism/commit/39c1e99e5cbe8a988f36cd99a21fc36d3f367d16))
* virtualize ExecutionTimeline with @tanstack/react-virtual ([fee7b13](https://github.com/DevNiola/Prism/commit/fee7b13c15564fa58387a5f3b116fa722316169e)), closes [#453](https://github.com/DevNiola/Prism/issues/453)
* **wasm:** validate WASM modules against Soroban-allowed host functions ([#488](https://github.com/DevNiola/Prism/issues/488)) ([4a8924d](https://github.com/DevNiola/Prism/commit/4a8924de3a2939810e7186da58dd20e53873b0a8))
* **web:** inspect and copy Stellar XDR ([07baf4f](https://github.com/DevNiola/Prism/commit/07baf4f46d13a551812819236531e50b52c993c8))
* **web:** rank palette results and surface recent transactions ([fb1f89c](https://github.com/DevNiola/Prism/commit/fb1f89c89c62d9688ec7184558c8b1f440f30191))
* **web:** share decode and trace state through URLs ([e83f907](https://github.com/DevNiola/Prism/commit/e83f9078d64366b89a63673b1b499ca56038fa11))
* **worker:** add exponential backoff retries, visibility timeout, and DLQ to replay worker ([dfc8476](https://github.com/DevNiola/Prism/commit/dfc8476e03a7b5b6fa856cc53b869f23a30a727b)), closes [#394](https://github.com/DevNiola/Prism/issues/394)

# [1.6.0](https://github.com/DevNiola/Prism/compare/v1.5.0...v1.6.0) (2026-11-26)


### Bug Fixes

* **a11y:** ensure SeverityBadge meets WCAG AA contrast and add aria-label ([f3cc401](https://github.com/DevNiola/Prism/commit/f3cc4018c983631d664d5ab3e44d35cf3f915eaf)), closes [#494](https://github.com/DevNiola/Prism/issues/494)
* **debug:** scope what-if edits to the decoded report ([ed66e1c](https://github.com/DevNiola/Prism/commit/ed66e1c0ad66aaa4e5a2af4d3706f0eaf45663fb))
* **trace:** make each diagnostic row a timeline link target ([a602732](https://github.com/DevNiola/Prism/commit/a602732118bcbd0b39551907c01b5dfba6095e54))
* **ui:** match skeleton geometry to final layout and add crossfade ([4ff4399](https://github.com/DevNiola/Prism/commit/4ff43992fee005cad4040cc84052753895f1529c)), closes [#492](https://github.com/DevNiola/Prism/issues/492)
* **web:** clear the custom RPC draft after applying ([3e575ca](https://github.com/DevNiola/Prism/commit/3e575ca01757450899af6dcfc178bcdb409f8557))


### Features

* **a11y:** add ARIA roles and keyboard nav to CommandPalette and ExecutionTimeline ([92709ff](https://github.com/DevNiola/Prism/commit/92709ffadb28233975d1e92e987c0b6d126de839)), closes [#493](https://github.com/DevNiola/Prism/issues/493)
* add global error handler with normalized response envelope ([ed51ee5](https://github.com/DevNiola/Prism/commit/ed51ee5b9ca727eecce4d8d5a23515f7fa4de8a8)), closes [#404](https://github.com/DevNiola/Prism/issues/404)
* add per-key token budget tracking with webhook alerts and 429 Retry-After ([#392](https://github.com/DevNiola/Prism/issues/392)) ([d632f10](https://github.com/DevNiola/Prism/commit/d632f102ec909419173e65c59798b0c009c90389))
* add single-flight stampede protection and Redis lock to cache manager ([#390](https://github.com/DevNiola/Prism/issues/390)) ([331247b](https://github.com/DevNiola/Prism/commit/331247b93fdc1c648a6a6a422f03d520121e84ed))
* add SSE streaming endpoint for AI explanations ([#391](https://github.com/DevNiola/Prism/issues/391)) ([df60f7c](https://github.com/DevNiola/Prism/commit/df60f7c3b632995f521e1f885567dc6e346ec790))
* **bench:** add resource profiler benchmark ([#475](https://github.com/DevNiola/Prism/issues/475)) ([6fa9bc1](https://github.com/DevNiola/Prism/commit/6fa9bc176ba592b8c3f2e099bf99d3ca10adcd52))
* **cache:** add concurrency and TTL tests for disk cache ([#476](https://github.com/DevNiola/Prism/issues/476)) ([8c0bf66](https://github.com/DevNiola/Prism/commit/8c0bf66e4b907703ba71ad702c82139ac3e7c2d1))
* **cache:** verify WASM module cache invalidation keyed by bytecode hash ([#477](https://github.com/DevNiola/Prism/issues/477)) ([99f4e1b](https://github.com/DevNiola/Prism/commit/99f4e1bd23b0474b1a8223679b4af16bbf870309))
* **debug:** add drag-to-reorder, grouping, and enable/disable-all to BreakpointManager ([073ed6d](https://github.com/DevNiola/Prism/commit/073ed6d8930401ed55d17afc912c42ae5bd9bb69)), closes [#502](https://github.com/DevNiola/Prism/issues/502)
* **debugger:** add determinism property tests for what-if re-simulation ([#474](https://github.com/DevNiola/Prism/issues/474)) ([64a1120](https://github.com/DevNiola/Prism/commit/64a11207b95dd3e3ef46d9ae5c943a3edda1991e))
* **debugger:** support conditional breakpoints in breakpoint controller ([#487](https://github.com/DevNiola/Prism/issues/487)) ([81215a8](https://github.com/DevNiola/Prism/commit/81215a8f32987612d09a2bbbe3f7b9149b103273))
* **debug:** inline-highlight changed keys, add prev/next navigation and changes-only filter in ComparisonView ([#504](https://github.com/DevNiola/Prism/issues/504)) ([3045723](https://github.com/DevNiola/Prism/commit/30457235b6575b420ba6a62f681770aed009e953))
* **debug:** validate what-if inputs and preview ScVals ([d8020b8](https://github.com/DevNiola/Prism/commit/d8020b8654850425335aa093407ede9eb674e33f))
* **decode:** add difficulty filter and toast on copy to SuggestedFixes ([#451](https://github.com/DevNiola/Prism/issues/451)) ([4e4673c](https://github.com/DevNiola/Prism/commit/4e4673cca8ffb333b1fc083ed7678e18e0e613fc))
* **decode:** link contract id to Stellar Expert and add copy button ([#452](https://github.com/DevNiola/Prism/issues/452)) ([3b51f67](https://github.com/DevNiola/Prism/commit/3b51f67f16b1b1e48a47d23183d720b09972b0e7))
* **decode:** link contract id to Stellar Expert and add copy button ([#452](https://github.com/DevNiola/Prism/issues/452)) ([a0a2376](https://github.com/DevNiola/Prism/commit/a0a23763b8dc664e75b001c967d428e8962837ae))
* **dedup:** move dedup window to Redis for distributed replica support ([#403](https://github.com/DevNiola/Prism/issues/403)) ([6044ae6](https://github.com/DevNiola/Prism/commit/6044ae6b9d5635566bf4fd7d839b1837cc7a88a5))
* **replay:** normalize ledger-key representation in replay state diffs ([#486](https://github.com/DevNiola/Prism/issues/486)) ([ba40fd0](https://github.com/DevNiola/Prism/commit/ba40fd0e97f2005d2047943cb5c2414c0398cb85))
* **report:** surface Soroban protocol version in DiagnosticReport ([#484](https://github.com/DevNiola/Prism/issues/484)) ([83816bf](https://github.com/DevNiola/Prism/commit/83816bf8e0754d0cbb96f6254bd3c7ae9c65a6a3))
* **shared:** add undo action and auto-dismiss progress to Toast ([f8da911](https://github.com/DevNiola/Prism/commit/f8da91125d174a2a409df7042228cbf442a8a769)), closes [#495](https://github.com/DevNiola/Prism/issues/495)
* **spec:** resolve contract error enum names and doc comments ([#481](https://github.com/DevNiola/Prism/issues/481)) ([0ca4ef2](https://github.com/DevNiola/Prism/commit/0ca4ef25c024e220632e7d771758d55836b0ee6f))
* **taxonomy:** add updater path for new Soroban protocol errors with drift detection ([#482](https://github.com/DevNiola/Prism/issues/482)) ([ccd9189](https://github.com/DevNiola/Prism/commit/ccd918954aee92ed29f7e8962bc8feae62447298))
* **taxonomy:** detect duplicate error IDs globally across categories in linter ([#483](https://github.com/DevNiola/Prism/issues/483)) ([1646a36](https://github.com/DevNiola/Prism/commit/1646a3630b34caf2c89b490d9f92823496213e80))
* **trace:** add budget verdict and percentage color to ResourceProfile ([#507](https://github.com/DevNiola/Prism/issues/507)) ([29c7199](https://github.com/DevNiola/Prism/commit/29c7199589eb96ce75a63a41de0da88d07b0010e))
* **trace:** add side-by-side/stacked toggle, copy-diff, and expand for long values in StateDiffViewer ([#505](https://github.com/DevNiola/Prism/issues/505)) ([5ff1ac3](https://github.com/DevNiola/Prism/commit/5ff1ac3b4e610e828c0e9bc9ef1639341d255d59))
* **trace:** filter and search diagnostic events ([bb71b2a](https://github.com/DevNiola/Prism/commit/bb71b2a0aa2ebf93cc5f498f7a164a8200783b38))
* **ui:** add per-page empty states with example hashes and CTAs ([bb5d37a](https://github.com/DevNiola/Prism/commit/bb5d37ac0d559ca15dbbf5f919939d8f1215427c)), closes [#491](https://github.com/DevNiola/Prism/issues/491)
* **ui:** add skip and don't-show-again persistence to OnboardingTour ([#490](https://github.com/DevNiola/Prism/issues/490)) ([393580b](https://github.com/DevNiola/Prism/commit/393580bcc2dcfc030e6b0ce093d1f5fbb9e2f497))
* **web:** save and select custom RPC endpoints ([746f831](https://github.com/DevNiola/Prism/commit/746f831f9fc7cabe6b56894abf48d06140f7e17f))

# [1.5.0](https://github.com/DevNiola/Prism/compare/v1.4.0...v1.5.0) (2026-11-26)


### Bug Fixes

* **devops:** exempt Stellar Wave, pinned, and security from stale bot ([#418](https://github.com/DevNiola/Prism/issues/418)) ([3dcf57c](https://github.com/DevNiola/Prism/commit/3dcf57c27bcd093ebd1c7d2540cddf96dc93397a))


### Features

* **backend:** redact sensitive fields in structured logger ([#395](https://github.com/DevNiola/Prism/issues/395)) ([64a31f9](https://github.com/DevNiola/Prism/commit/64a31f96b0a934be49dd33261ec5263eecbc5b52))
* **ci:** add provenance attestations and SHA256 digests to publish workflows ([97d16ce](https://github.com/DevNiola/Prism/commit/97d16ce2e3c8ba9083e2a7e176acbaea707ca4af)), closes [#409](https://github.com/DevNiola/Prism/issues/409)
* **devops:** add liveness/readiness health split and compose healthcheck conditions ([aea0bbf](https://github.com/DevNiola/Prism/commit/aea0bbfa25f8f7ca63378c62301f68db6b8fdc34)), closes [#414](https://github.com/DevNiola/Prism/issues/414)
* **devops:** group minor/patch dependabot updates and add auto-merge ([#417](https://github.com/DevNiola/Prism/issues/417)) ([1474491](https://github.com/DevNiola/Prism/commit/1474491638dce6b53ec3894cb804940acb183cfb))
* **infra:** add default tagging policy and scheduled drift detection to Terraform ([0411ec9](https://github.com/DevNiola/Prism/commit/0411ec9aadcb3242c53411aa6b491233cdae554e)), closes [#413](https://github.com/DevNiola/Prism/issues/413)
* **k8s:** require Redis AUTH and restrict ingress with NetworkPolicy ([23399bc](https://github.com/DevNiola/Prism/commit/23399bc4f51e777fbb72caddda7eec45684d3cd3)), closes [#411](https://github.com/DevNiola/Prism/issues/411)
* **rpc:** configurable retry with jitter and explicit retryable error classification ([#406](https://github.com/DevNiola/Prism/issues/406)) ([b5bc11e](https://github.com/DevNiola/Prism/commit/b5bc11e1fbc2a52460c7c1f7ecdae1a4ec9c90c9))
* **server:** add shared Zod validators and normalized error envelope ([#396](https://github.com/DevNiola/Prism/issues/396)) ([0dc00bc](https://github.com/DevNiola/Prism/commit/0dc00bc5b05612049bc355079d8732df1e644a13))
* **server:** add shared Zod validators and normalized error envelope ([#603](https://github.com/DevNiola/Prism/issues/603)) ([a7e3759](https://github.com/DevNiola/Prism/commit/a7e3759eca8525cb0baeb125c32849b5db2206aa))
* **web:** add pin, per-item delete, and clear confirmation to RecentTransactions ([2827005](https://github.com/DevNiola/Prism/commit/282700599acd28a811341b6989cb67370512e0c5)), closes [#501](https://github.com/DevNiola/Prism/issues/501)
* **web:** add Try Again, Copy Error, and GitHub issue link to ErrorBoundary fallback ([78ddf42](https://github.com/DevNiola/Prism/commit/78ddf4263402b9da4fc358fdf1d5a10e55760c50)), closes [#499](https://github.com/DevNiola/Prism/issues/499)
* **web:** render ErrorBoundary fallback inside Header/Footer layout shell ([6d267c0](https://github.com/DevNiola/Prism/commit/6d267c005773096ed8b75bc37158c48f2682eac3)), closes [#466](https://github.com/DevNiola/Prism/issues/466)
* **web:** render ErrorBoundary fallback inside Header/Footer layout shell ([6c7dcf0](https://github.com/DevNiola/Prism/commit/6c7dcf04adf5a11278cac70027be33810fb4fbeb))

# [1.4.0](https://github.com/DevNiola/Prism/compare/v1.3.5...v1.4.0) (2026-11-21)


### Features

* **debug:** restore focus to trigger on modal/panel close ([#510](https://github.com/DevNiola/Prism/issues/510)) ([973c766](https://github.com/DevNiola/Prism/commit/973c766fdc577325a015c69a05ee6d3b113c4970))

## [1.3.5](https://github.com/DevNiola/Prism/compare/v1.3.4...v1.3.5) (2026-10-26)


### Bug Fixes

* resolve breadcrumbs, resource charts, severity styling and cli snapshot tests ([20c712a](https://github.com/DevNiola/Prism/commit/20c712ad6b599e788ef147dae34b00bcae88b8ef)), closes [#118](https://github.com/DevNiola/Prism/issues/118) [#115](https://github.com/DevNiola/Prism/issues/115) [#114](https://github.com/DevNiola/Prism/issues/114) [#110](https://github.com/DevNiola/Prism/issues/110) [#118](https://github.com/DevNiola/Prism/issues/118) [#115](https://github.com/DevNiola/Prism/issues/115) [#114](https://github.com/DevNiola/Prism/issues/114) [#110](https://github.com/DevNiola/Prism/issues/110)

## [1.3.4](https://github.com/DevNiola/Prism/compare/v1.3.3...v1.3.4) (2026-10-24)


### Bug Fixes

* resolve return decoder tests, ws heartbeat, worker shutdown and session JWT ([c3e2fd6](https://github.com/DevNiola/Prism/commit/c3e2fd673bd4dd6ba2ed2cedd47387bd89409671)), closes [#109](https://github.com/DevNiola/Prism/issues/109) [#43](https://github.com/DevNiola/Prism/issues/43) [#42](https://github.com/DevNiola/Prism/issues/42) [#41](https://github.com/DevNiola/Prism/issues/41) [#109](https://github.com/DevNiola/Prism/issues/109) [#43](https://github.com/DevNiola/Prism/issues/43) [#42](https://github.com/DevNiola/Prism/issues/42) [#41](https://github.com/DevNiola/Prism/issues/41)

## [1.3.3](https://github.com/DevNiola/Prism/compare/v1.3.2...v1.3.3) (2026-10-24)


### Bug Fixes

* resolve WASM metadata, recursive decoder, CORS and API versioning ([59390d0](https://github.com/DevNiola/Prism/commit/59390d0554a4a850d33a02eabafe1fc1daf605ac)), closes [#60](https://github.com/DevNiola/Prism/issues/60) [#59](https://github.com/DevNiola/Prism/issues/59) [#54](https://github.com/DevNiola/Prism/issues/54) [#53](https://github.com/DevNiola/Prism/issues/53) [#60](https://github.com/DevNiola/Prism/issues/60) [#59](https://github.com/DevNiola/Prism/issues/59) [#54](https://github.com/DevNiola/Prism/issues/54) [#53](https://github.com/DevNiola/Prism/issues/53)

## [1.3.2](https://github.com/DevNiola/Prism/compare/v1.3.1...v1.3.2) (2026-10-24)


### Bug Fixes

* resolve replay validation, structured logging, cache invalidation and request tracing ([ceeeb2b](https://github.com/DevNiola/Prism/commit/ceeeb2b22b4ddb3413dc570f85f67f5cedcea474)), closes [#48](https://github.com/DevNiola/Prism/issues/48) [#47](https://github.com/DevNiola/Prism/issues/47) [#46](https://github.com/DevNiola/Prism/issues/46) [#45](https://github.com/DevNiola/Prism/issues/45) [#48](https://github.com/DevNiola/Prism/issues/48) [#47](https://github.com/DevNiola/Prism/issues/47) [#46](https://github.com/DevNiola/Prism/issues/46) [#45](https://github.com/DevNiola/Prism/issues/45)

## [1.3.1](https://github.com/DevNiola/Prism/compare/v1.3.0...v1.3.1) (2026-10-24)


### Bug Fixes

* resolve redis circuit breaker, rate limiting, report export and mobile responsive layout ([8976f9c](https://github.com/DevNiola/Prism/commit/8976f9c03de5b266bf8fdd46744f246c711d343c)), closes [#44](https://github.com/DevNiola/Prism/issues/44) [#40](https://github.com/DevNiola/Prism/issues/40) [#39](https://github.com/DevNiola/Prism/issues/39) [#38](https://github.com/DevNiola/Prism/issues/38) [#44](https://github.com/DevNiola/Prism/issues/44) [#40](https://github.com/DevNiola/Prism/issues/40) [#39](https://github.com/DevNiola/Prism/issues/39) [#38](https://github.com/DevNiola/Prism/issues/38)

# [1.3.0](https://github.com/DevNiola/Prism/compare/v1.2.0...v1.3.0) (2026-10-23)


### Features

* **decode:** add support for decoding Soroban host error code 50 ([#58](https://github.com/DevNiola/Prism/issues/58)) ([4d3f65b](https://github.com/DevNiola/Prism/commit/4d3f65baf341b7347cc96af24c55d1c4d003474f))

# [1.2.0](https://github.com/DevNiola/Prism/compare/v1.1.0...v1.2.0) (2026-10-23)


### Features

* **dedup:** add repeated-failure blacklist circuit breaker ([96a902d](https://github.com/DevNiola/Prism/commit/96a902dbb9151b47663b60ac4cb7861553dbaf44))

# [1.1.0](https://github.com/DevNiola/Prism/compare/v1.0.0...v1.1.0) (2026-10-23)


### Bug Fixes

* batch decode, profiler breakdown, function breakpoints, and taxonomy updates ([7cb969f](https://github.com/DevNiola/Prism/commit/7cb969f2e1451671163ed9f54187d0a2d6119ee6)), closes [#71](https://github.com/DevNiola/Prism/issues/71) [#72](https://github.com/DevNiola/Prism/issues/72) [#73](https://github.com/DevNiola/Prism/issues/73) [#74](https://github.com/DevNiola/Prism/issues/74) [#71](https://github.com/DevNiola/Prism/issues/71) [#72](https://github.com/DevNiola/Prism/issues/72) [#73](https://github.com/DevNiola/Prism/issues/73) [#74](https://github.com/DevNiola/Prism/issues/74)
* **ci:** fix YAML indentation error on workflow triggers in ci.yml ([0244ae4](https://github.com/DevNiola/Prism/commit/0244ae4cd0381b5eacc5e2a72c4cc9808376c94d))
* resolve async caching, option/result decoding, debug transitions, and diff comparison ([959d421](https://github.com/DevNiola/Prism/commit/959d4210bda58308ac3c714960b6eb2eb406cd6b)), closes [#69](https://github.com/DevNiola/Prism/issues/69) [#70](https://github.com/DevNiola/Prism/issues/70) [#116](https://github.com/DevNiola/Prism/issues/116) [#119](https://github.com/DevNiola/Prism/issues/119) [#69](https://github.com/DevNiola/Prism/issues/69) [#70](https://github.com/DevNiola/Prism/issues/70) [#116](https://github.com/DevNiola/Prism/issues/116) [#119](https://github.com/DevNiola/Prism/issues/119)
* resolve baseline compilation errors from dependency API changes ([093e21a](https://github.com/DevNiola/Prism/commit/093e21a18cc3827bfa6baf7c2ed297fca290b2b6))
* **terraform:** build ECS images from pnpm workspace ([0694170](https://github.com/DevNiola/Prism/commit/06941702c71f66f2b717f0abbfa7c05655d11b6d))
* **terraform:** enable TLS for Redis connections ([22502c5](https://github.com/DevNiola/Prism/commit/22502c5df569aecc2601c056badff18699b9e893))


### Features

* add consistent spacing and layout system ([#121](https://github.com/DevNiola/Prism/issues/121)) ([5519a8a](https://github.com/DevNiola/Prism/commit/5519a8a51ba9f0c202e3f5f97d15a04c1a86b200))
* add focus-visible styles for keyboard navigation accessibility ([23e93a9](https://github.com/DevNiola/Prism/commit/23e93a956e499025eb54c61ce32e7c65ede0b56f)), closes [#122](https://github.com/DevNiola/Prism/issues/122)
* add GitHub Actions CI for TypeScript packages ([b60bdf7](https://github.com/DevNiola/Prism/commit/b60bdf77e339af1d5e0eec3e47a367da2ec47b77)), closes [#131](https://github.com/DevNiola/Prism/issues/131)
* add guided onboarding tour for first-time users ([7ff484c](https://github.com/DevNiola/Prism/commit/7ff484c2b99dd32849c7279660f6629ef17746fd)), closes [#120](https://github.com/DevNiola/Prism/issues/120)
* add multi-step loading progress indicator for long-running replays ([fd8c0ee](https://github.com/DevNiola/Prism/commit/fd8c0eeddf073e281cf4ff5bd0a5a637b4823248)), closes [#123](https://github.com/DevNiola/Prism/issues/123)
* add reusable Button component with variants ([39d0475](https://github.com/DevNiola/Prism/commit/39d04751c1f971d2d4a6fef482558098d07f2909)), closes [#127](https://github.com/DevNiola/Prism/issues/127)
* **ci:** add VS Code extension publish workflow for Marketplace (closes [#139](https://github.com/DevNiola/Prism/issues/139)) ([2d9dd65](https://github.com/DevNiola/Prism/commit/2d9dd654b5c8e89204bd9cf339e06b52561c67ae))
* **ci:** add WASM build, test, and npm publish workflow (closes [#132](https://github.com/DevNiola/Prism/issues/132)) ([eaa6c42](https://github.com/DevNiola/Prism/commit/eaa6c4279e30433a3b65ca1edff656fed5fd93cf))
* **config:** add environment-specific configuration management and validation (closes [#149](https://github.com/DevNiola/Prism/issues/149)) ([f631a10](https://github.com/DevNiola/Prism/commit/f631a1039a23b9d497c98ce78b2d70fe3a04305c))
* **devops:** add automated release workflow with semantic versioning (closes [#136](https://github.com/DevNiola/Prism/issues/136)) ([dffa6aa](https://github.com/DevNiola/Prism/commit/dffa6aaa26a40ad83bf42213b21d3ff872f1d7ed))
* **devops:** add benchmark workflow for performance regression detection (closes [#148](https://github.com/DevNiola/Prism/issues/148)) ([2242bb8](https://github.com/DevNiola/Prism/commit/2242bb8954bfa3bdc451764879359961704f3cb0))
* **devops:** add Cargo publish workflow for crates.io (closes [#137](https://github.com/DevNiola/Prism/issues/137)) ([cdf08e6](https://github.com/DevNiola/Prism/commit/cdf08e6bc051cadf3e430a063ee8ff59baa40d55))
* **devops:** add docker-compose and Makefile for local development (closes [#135](https://github.com/DevNiola/Prism/issues/135)) ([51dfc6a](https://github.com/DevNiola/Prism/commit/51dfc6a1b2aedd616ad134875f63e04e15da5961))
* **devops:** add GitHub Actions workflow for security scanning (closes [#146](https://github.com/DevNiola/Prism/issues/146)) ([9bb7caa](https://github.com/DevNiola/Prism/commit/9bb7caa8cc62ba1e0966cd6d66fbefa51dbeefa9))
* **devops:** add npm publish workflow for web app and server (closes [#138](https://github.com/DevNiola/Prism/issues/138)) ([812b2ae](https://github.com/DevNiola/Prism/commit/812b2ae51ffc4c0ebc2a1994f10c15f28901719f))
* **devops:** add Terraform configuration for AWS deployment (closes [#147](https://github.com/DevNiola/Prism/issues/147)) ([4d8bf21](https://github.com/DevNiola/Prism/commit/4d8bf21130a0b70034e00ebc3c0ffe4b03255c7a))
* **docker:** add multi-stage production Dockerfile for server (closes [#133](https://github.com/DevNiola/Prism/issues/133)) ([561b159](https://github.com/DevNiola/Prism/commit/561b159a0a81a6b86d9ca7bdb7dbb9cd7e487b41))
* **docker:** add multi-stage production Dockerfile for web app (closes [#134](https://github.com/DevNiola/Prism/issues/134)) ([841b8f7](https://github.com/DevNiola/Prism/commit/841b8f7b549652409b6f0004a09278bdb29dfa17))
* enhance Footer with docs, GitHub, social links, and version info ([3ba8eb2](https://github.com/DevNiola/Prism/commit/3ba8eb2a34101e6036398446daf83b53a9ee700c)), closes [#124](https://github.com/DevNiola/Prism/issues/124)
* implement XDR tx diff, call graph, auth V2, and type resolver generics ([8405f48](https://github.com/DevNiola/Prism/commit/8405f4877411a4af5adf79d0c89d241ad896712c)), closes [#66](https://github.com/DevNiola/Prism/issues/66) [#62](https://github.com/DevNiola/Prism/issues/62) [#63](https://github.com/DevNiola/Prism/issues/63) [#61](https://github.com/DevNiola/Prism/issues/61) [#66](https://github.com/DevNiola/Prism/issues/66) [#62](https://github.com/DevNiola/Prism/issues/62) [#63](https://github.com/DevNiola/Prism/issues/63) [#61](https://github.com/DevNiola/Prism/issues/61)
* **k8s:** add production Kubernetes manifests and Kustomize overlays (closes [#145](https://github.com/DevNiola/Prism/issues/145)) ([19b2ad2](https://github.com/DevNiola/Prism/commit/19b2ad21b13c8075aec05c28de0185bf4edbbe3a))
* **network:** implement optimistic network switching with validation ([27e083b](https://github.com/DevNiola/Prism/commit/27e083bae1eca31f1c4e73b76e947cdd04774da3)), closes [#31](https://github.com/DevNiola/Prism/issues/31)
* **terraform:** add AWS Fargate deployment ([4ece463](https://github.com/DevNiola/Prism/commit/4ece463565768e6cabc65043f2c7768179bdb644))
* **web:** add loading skeletons for async data components ([7dc423d](https://github.com/DevNiola/Prism/commit/7dc423d69308679c613cea32b15d34351ddda081)), closes [#33](https://github.com/DevNiola/Prism/issues/33)

# 1.0.0 (2026-10-23)


### Bug Fixes

* accessibility audit and WCAG 2.1 AA fixes ([2d8d921](https://github.com/DevNiola/Prism/commit/2d8d921cb41a771f7603d3b93aade6c98119fb44)), closes [#128](https://github.com/DevNiola/Prism/issues/128)
* add version metadata to CLI to satisfy clap debug assertions ([4768d76](https://github.com/DevNiola/Prism/commit/4768d769b6456bf9d7b37b00dde1465185bded1e))
* avoid dropping map entries on ScVal key stringification collisions ([a6c7fdf](https://github.com/DevNiola/Prism/commit/a6c7fdfac7a7ada997dda1795c2102ea58330e3e))
* build fix ([32245df](https://github.com/DevNiola/Prism/commit/32245dfcd7c3b34dcc6ea1ba24aaaeab8a4641dd))
* build fixes ([750a605](https://github.com/DevNiola/Prism/commit/750a605dd63160fea6738c7385cbb341ca00bf95))
* capture stderr output in CLI bridge - Closes [#301](https://github.com/DevNiola/Prism/issues/301) ([814b074](https://github.com/DevNiola/Prism/commit/814b074609a5a71095da1520564d863664432d5b))
* **ci:** resolve failing checks for [#427](https://github.com/DevNiola/Prism/issues/427) ([abc5d42](https://github.com/DevNiola/Prism/commit/abc5d429ccedd1e76fcd9642d08d9b08567f14c8))
* **ci:** resolve failing checks for [#427](https://github.com/DevNiola/Prism/issues/427) ([7f44981](https://github.com/DevNiola/Prism/commit/7f4498106d848f55659a09a292233c3fb0eb9271))
* **ci:** resolve failing checks for [#427](https://github.com/DevNiola/Prism/issues/427) ([222ee2c](https://github.com/DevNiola/Prism/commit/222ee2c97afaad6baabbc67dad4ec85b60e347dc))
* **cli-integration:** raise maxBuffer and capture stderr on success ([92ab12a](https://github.com/DevNiola/Prism/commit/92ab12a4832b9986592298a1adbe8eabb004a570))
* **cli:** resolve 20+ compilation errors and satisfy trait bounds ([64ecd19](https://github.com/DevNiola/Prism/commit/64ecd195c597950537693c3edc24c3ed81129034))
* **core,cli:** resolve compilation errors and unused imports for CI ([60bab30](https://github.com/DevNiola/Prism/commit/60bab3018af0f81de19dbf1b29b0b112dfece92c))
* **core:** annotate HashSet and wire UdtStructV0 into spec parse ([5817d20](https://github.com/DevNiola/Prism/commit/5817d205124b6caa5bc25a833e3a6df8d8eb205c))
* **core:** restore HashSet import and spec parse depth limits ([efde0c8](https://github.com/DevNiola/Prism/commit/efde0c8cd53fed5ca62dcc7f5ae5e340692d92a0))
* **core:** update contract error resolution signatures and add error documentation links ([d187d86](https://github.com/DevNiola/Prism/commit/d187d860309a28280162a53a1a8c11ebaf18c34e))
* **core:** use valid strkey contract_id in contract_error_resolver test ([89df095](https://github.com/DevNiola/Prism/commit/89df09598e18a936f1938d0656e60eabfe8b4f2e))
* correct thiserror format string in JsonRpc error variant ([e0993ab](https://github.com/DevNiola/Prism/commit/e0993ab94431a02c235a509457a5fd2fda4edc05))
* correct thiserror format string in JsonRpc error variant ([4f10be2](https://github.com/DevNiola/Prism/commit/4f10be23a2f4aa5b10dbfb3bef86b968e9a00f4c))
* cr review -- checkpoint fetching & sequence mapping ([4ea99e0](https://github.com/DevNiola/Prism/commit/4ea99e0a41e3e8d0ac2aae7b16c5165fb984d229))
* escape apostrophes in JSX text to resolve lint errors ([ac645b2](https://github.com/DevNiola/Prism/commit/ac645b26494d700e3d02b4d3bbc88ba3edda5d11))
* failure pattern analysis, contributor guide, rustdoc examples, and cache tests ([ea95404](https://github.com/DevNiola/Prism/commit/ea9540415888514091401248022e3349ce86b3ff)), closes [#75](https://github.com/DevNiola/Prism/issues/75) [#76](https://github.com/DevNiola/Prism/issues/76) [#77](https://github.com/DevNiola/Prism/issues/77) [#102](https://github.com/DevNiola/Prism/issues/102) [#75](https://github.com/DevNiola/Prism/issues/75) [#76](https://github.com/DevNiola/Prism/issues/76) [#77](https://github.com/DevNiola/Prism/issues/77) [#102](https://github.com/DevNiola/Prism/issues/102)
* fix formating issues and introduce pr template ([6e0f44f](https://github.com/DevNiola/Prism/commit/6e0f44ff2487e81c95e06e1997f0c2c8ad1451b9))
* fixes ([6275f0b](https://github.com/DevNiola/Prism/commit/6275f0b96550c6d69b728846ccd4f1534a07af57))
* fixes ([90f1730](https://github.com/DevNiola/Prism/commit/90f173037aafda67f23107297e91cb2121aba265))
* fixes ([72bb2b7](https://github.com/DevNiola/Prism/commit/72bb2b78e2f8e216d9b7e20b08615d26995a5962))
* fixes ([8d1aee2](https://github.com/DevNiola/Prism/commit/8d1aee2a5894dee4915a0015318c20d50f83df3e))
* fixes ([eddb287](https://github.com/DevNiola/Prism/commit/eddb28751b498c0fbb8bb50c2729157867529ae5))
* fixes ([73790fc](https://github.com/DevNiola/Prism/commit/73790fc881e489ed40d17e7c3ade616645202197))
* fixes ([d3c2d57](https://github.com/DevNiola/Prism/commit/d3c2d5766770e3740871dbb9ec3f379071be9e78))
* fixes ([7d6f3a7](https://github.com/DevNiola/Prism/commit/7d6f3a7afe8dbe0933904852699bab5eb3cc155a))
* fixes ([575ceb8](https://github.com/DevNiola/Prism/commit/575ceb8ca6796fbc9c70e6cf119bf2b330baaa75))
* fixes ([506d362](https://github.com/DevNiola/Prism/commit/506d362d31b9a8b74264bc1a5704b7443096a433))
* fixes ([e5d6ce6](https://github.com/DevNiola/Prism/commit/e5d6ce6dfd25b6b0fa1adebdb5018d40d636da10))
* fixes ([0e3c1f5](https://github.com/DevNiola/Prism/commit/0e3c1f54d9092862fbb9241316f119baff7b4a83))
* fixes ([42d67de](https://github.com/DevNiola/Prism/commit/42d67de9fcc86faf031904d76a1e05552e4f39a9))
* fixes ([993797e](https://github.com/DevNiola/Prism/commit/993797e07c667ee46005148c22861415c8793a8b))
* fixes ([0528334](https://github.com/DevNiola/Prism/commit/052833414e91108216365435e5c333c35e6b842d))
* fixes ([bde9446](https://github.com/DevNiola/Prism/commit/bde944696f148996b2328fa694cf916b6c05dd41))
* fixes ([2974509](https://github.com/DevNiola/Prism/commit/297450913846d1b28cc557387d803083fe69c3a3))
* fixes ([6e91bec](https://github.com/DevNiola/Prism/commit/6e91bec5f7bfc08da43d60986949341c905607ad))
* fixes ([0f3deb4](https://github.com/DevNiola/Prism/commit/0f3deb4ce30576574b7384e1907eb3dff3dfc80b))
* fixes ([9ade420](https://github.com/DevNiola/Prism/commit/9ade420edaf1b91682ace751b64c9004d509d1ca))
* fixes ([de3c562](https://github.com/DevNiola/Prism/commit/de3c5629759b337924d206815dd65b49005da227))
* fixes ([b676665](https://github.com/DevNiola/Prism/commit/b6766657e26ca2b2a0565e1899b325aafcfa8dc3))
* fixes ([67bde36](https://github.com/DevNiola/Prism/commit/67bde36dfa56cae7b83e36576b89f360620be79b))
* fixes ([95fa901](https://github.com/DevNiola/Prism/commit/95fa901a8f0ff90ec50be4081bfd6ec5ee22daa0))
* fixes ([2dcd827](https://github.com/DevNiola/Prism/commit/2dcd8271f27c168be670d11ecf79f6de02f1d3df))
* fixes ([39fa917](https://github.com/DevNiola/Prism/commit/39fa91769713c92ef80a62e5e1afc3fbbfda9d37))
* fixes ([4ce8506](https://github.com/DevNiola/Prism/commit/4ce85063b1ced4039d848ad487496c3ff292ffd9))
* fixes ([1b0179b](https://github.com/DevNiola/Prism/commit/1b0179b6d149b25436093a201fc14814db2a3380))
* fixes ([80e0712](https://github.com/DevNiola/Prism/commit/80e0712f2bb0fbc76908a3f843856b81359624e8))
* fixes ([a9cc2e1](https://github.com/DevNiola/Prism/commit/a9cc2e13f489b93a1b44f149e17dcdbd53b2da89))
* format fix ([970ab55](https://github.com/DevNiola/Prism/commit/970ab552b1c0965da1796bb70c09257afad551f7))
* formating fixes ([329a14f](https://github.com/DevNiola/Prism/commit/329a14f832cfcb58effeecb9c5500e9e7f78ed27))
* frix ([c806cb4](https://github.com/DevNiola/Prism/commit/c806cb4f5ec6d4cbcc5557a66c716279c6604e6a))
* gate test-only helper functions with #[cfg(test)] ([2f000d1](https://github.com/DevNiola/Prism/commit/2f000d1d40e249fccdd3d3c7f70c6ab2b0ae3325))
* implement resilient POST client for replay job submission ([2a419ab](https://github.com/DevNiola/Prism/commit/2a419abf46d1940ba000e2ec8e4082d3601a67ea)), closes [#313](https://github.com/DevNiola/Prism/issues/313)
* implement state machine for polling loop with circuit breaker ([46132a2](https://github.com/DevNiola/Prism/commit/46132a2bfb6e2271e7b0b9721aea9dcf9e56276b)), closes [#396](https://github.com/DevNiola/Prism/issues/396)
* lint error fix ([54367d7](https://github.com/DevNiola/Prism/commit/54367d7faab7278b324ac358f923711d26622024))
* refactor WebSocket client to encapsulate connection lifecycle and prevent global scope pollution ([629c7af](https://github.com/DevNiola/Prism/commit/629c7afe16c6e4265455ac2e2f0fef1d401c20e8))
* remove duplicate command alias and unused imports ([b654384](https://github.com/DevNiola/Prism/commit/b6543848fa9bc6459f8ae2910ac7262de2f47e75))
* replace all Grat references with Prism in README ([#91](https://github.com/DevNiola/Prism/issues/91)) ([02c0ebd](https://github.com/DevNiola/Prism/commit/02c0ebd128e8778de8e68e333976c3990b6feb12))
* replace sync file read with async fs/promises and add error handling ([37acec6](https://github.com/DevNiola/Prism/commit/37acec66524b4aad7cbbd96b5823f2c1afe174d8)), closes [#307](https://github.com/DevNiola/Prism/issues/307)
* resolve cache LRU eviction test failure on Windows ([0169409](https://github.com/DevNiola/Prism/commit/01694091f43b7b4d932fe41cb283c00fbb2e639e))
* Resolve final merge conflict in xdr/codec.rs ([6208ef8](https://github.com/DevNiola/Prism/commit/6208ef8174e31eba2245fde25a791827c6af18ae))
* resolve HashMap key issue with Severity enum ([f1d4ff7](https://github.com/DevNiola/Prism/commit/f1d4ff7d6c2c7fce11deecc118b4e6700f7255a0))
* Resolve latest merge conflicts - preserve static file server ([7f5209e](https://github.com/DevNiola/Prism/commit/7f5209e622b104d17fc81cb4c74bb5248fcba798))
* Resolve latest merge conflicts - preserve static file server ([65fb47c](https://github.com/DevNiola/Prism/commit/65fb47cabd8a5662d3a3f6a3cf7f4d899790345d))
* Resolve merge conflict in mod.rs - keep both renderers and auth_tree ([86e5ff1](https://github.com/DevNiola/Prism/commit/86e5ff1c088d4a5d354c7113fd3d553a273397a8))
* Resolve merge conflicts - preserve static file server ([f13fede](https://github.com/DevNiola/Prism/commit/f13fede70ac8d76e7b120b7142f7d1f002053e0d))
* Resolve merge conflicts and combine StateDiff table with main branch ([7b1a55a](https://github.com/DevNiola/Prism/commit/7b1a55a2f5cec2a3285215d82bf79862f5120f37))
* Resolve merge conflicts and combine StateDiff with diagnostic features ([2180f18](https://github.com/DevNiola/Prism/commit/2180f18fca40407f46ce079b3c0cb1a6e2d9f8c8)), closes [#20](https://github.com/DevNiola/Prism/issues/20)
* Resolve merge conflicts and preserve static file server implementation ([93e2dbe](https://github.com/DevNiola/Prism/commit/93e2dbed2138b6027c82b2be4f60c780655ea8fa))
* resolve merge conflicts for ledger read byte analysis PR ([51d4e98](https://github.com/DevNiola/Prism/commit/51d4e98690a3499a16e89c231bebc3d31c06d656))
* Resolve merge conflicts from latest main branch ([ee79f99](https://github.com/DevNiola/Prism/commit/ee79f999df1b9f2b103b4d260533afd7740b56c6))
* resolve test failures in cache store, chain analyzer, rpc client, and spec decoder ([fc9909c](https://github.com/DevNiola/Prism/commit/fc9909cec8ee2e5dc3bb210f709f857c54b2132b))
* restore context.rs from main (was accidentally replaced with JS code) ([379264a](https://github.com/DevNiola/Prism/commit/379264ae3f50d9fd56938f209e4fb28a311e527d))
* resume WebSocket trace from cursor instead of replaying from start ([bc19bb9](https://github.com/DevNiola/Prism/commit/bc19bb90d75f001beceea87cc299cdf288bab11a))
* **rpc:** set User-Agent header on RPC client builder ([bcb264c](https://github.com/DevNiola/Prism/commit/bcb264c0f115e565e4f98aa620b6ae21da46887d))
* sanitize taxonomy JSON output ([32a7e63](https://github.com/DevNiola/Prism/commit/32a7e63a69bf5566e711683bcb8b2c299284639f))
* surface deepest diagnostic error event ([1bb078e](https://github.com/DevNiola/Prism/commit/1bb078e7dbc92ae268690daf50716de354f8bcbb))
* sync pnpm-lock.yaml with package.json (@iarna/toml) ([13b17b3](https://github.com/DevNiola/Prism/commit/13b17b3407d565f242ef94aed75d873c6a29c897))
* Use config timeout in SorobanRpcClient constructor ([f44987b](https://github.com/DevNiola/Prism/commit/f44987b0cce9ba08c9183eba16416f2fcdd8ef48))
* **vscode:** implement grat.decode command instead of stub popup ([da21d84](https://github.com/DevNiola/Prism/commit/da21d84f0a4e0a389ea3e202a72f5330476db7e3))
* zero timeouts before constructing the archive client ([fd6f67a](https://github.com/DevNiola/Prism/commit/fd6f67a9f4ca659b94e4fef064e5a451342791e8))


### Features

*  Add unit tests for TransactionEnvelope round-trip serialization ([0dc3167](https://github.com/DevNiola/Prism/commit/0dc3167a0ed02a9767d3a114f6dbd8a6f1bdc11b))
* **#5:** improve prism inspect tx_hash argument display ([6fd0754](https://github.com/DevNiola/Prism/commit/6fd0754a7f0793f059b1c4fa7477596609e4598e)), closes [#5](https://github.com/DevNiola/Prism/issues/5)
* accept tx hash as positional trace argument ([6065ad9](https://github.com/DevNiola/Prism/commit/6065ad997d02154edf36003693319b7d2ba5415d))
* Add --op-index flag to prism inspect command ([0a1206b](https://github.com/DevNiola/Prism/commit/0a1206b93aea5ecfc842dc7c65846b2b95d1b53e)), closes [#24](https://github.com/DevNiola/Prism/issues/24)
* add --output-file option to prism profile command ([3c5cce0](https://github.com/DevNiola/Prism/commit/3c5cce02bc6461a7647bc13dd67e10ebf23e16f1))
* add cross-contract call failure attribution analyzer ([a0c6da2](https://github.com/DevNiola/Prism/commit/a0c6da212f7ec98cba08b8856411c6caed0de461))
* add DecodeContext with builder pattern and thread through decode pipeline ([7054e4a](https://github.com/DevNiola/Prism/commit/7054e4a78974d56ee077a4d0f32b4861cefd2e61))
* add dedicated JSON-RPC 2.0 error representation ([9b61f01](https://github.com/DevNiola/Prism/commit/9b61f0148464c009ff7bf6f001d370ed36197849))
* add docker-compose for local development ([#135](https://github.com/DevNiola/Prism/issues/135)) ([815960e](https://github.com/DevNiola/Prism/commit/815960e6a1d553a3c0cf977983ff412aae95c4d4))
* add docs ([fe5d110](https://github.com/DevNiola/Prism/commit/fe5d11032dd8a3ca85a3875525b6fb91e8551822))
* add FunctionCallDecoder for Soroban host function invocations ([#29](https://github.com/DevNiola/Prism/issues/29)) ([5c07d9f](https://github.com/DevNiola/Prism/commit/5c07d9f7a7dbc4a7147c650e3ed357bacd4a4c7f))
* add global no-cache bypass flag ([1cca0a8](https://github.com/DevNiola/Prism/commit/1cca0a89fbd26924e6236d265871aff61016c7c3))
* add heatmap view to prism profile output ([45fcaa3](https://github.com/DevNiola/Prism/commit/45fcaa3bb5d46fb47076d82642a84b830abe3f6a))
* add missing fix suggestions for Tier 1 storage errors ([d85cedb](https://github.com/DevNiola/Prism/commit/d85cedbd54ea88f022b306bb7a023cab0b37b702)), closes [#262](https://github.com/DevNiola/Prism/issues/262)
* add responsive header with mobile hamburger menu ([e7ec9d6](https://github.com/DevNiola/Prism/commit/e7ec9d6166146d1a80a290a0e9140a4df7ab40cc)), closes [#126](https://github.com/DevNiola/Prism/issues/126)
* add Soroban auth entry analyzer ([812a834](https://github.com/DevNiola/Prism/commit/812a8343bab78fd10d0af6ae839a3313780038bc))
* add Stellar history archive checkpoint fetching client ([33c5b76](https://github.com/DevNiola/Prism/commit/33c5b76d03faa77e80ab174f19350a014a77c101))
* add summary() to HostError for plain-English error descriptions ([893da55](https://github.com/DevNiola/Prism/commit/893da555a92c2d475c93c66fda1b16144b9eb4b4))
* add taxonomy database background updater ([d8f79a7](https://github.com/DevNiola/Prism/commit/d8f79a74763de8028951793fb44941a3983bc74d))
* add VS Code extension publish workflow ([#139](https://github.com/DevNiola/Prism/issues/139)) ([846cce1](https://github.com/DevNiola/Prism/commit/846cce106ce0d9d8b5e637b6734cab050381de55))
* add WASM build and publish workflow ([#132](https://github.com/DevNiola/Prism/issues/132)) ([0a08739](https://github.com/DevNiola/Prism/commit/0a08739e19f8f2a009521051e446a68afd1ac243))
* all issues fix ([9328ce5](https://github.com/DevNiola/Prism/commit/9328ce5e9f18e5be95a8fd2becd8df67bd6d95bd))
* **cache:** add TTL, size-based LRU eviction, and cache stats ([#68](https://github.com/DevNiola/Prism/issues/68)) ([97e5f83](https://github.com/DevNiola/Prism/commit/97e5f83dfc828d0896f0ad5bb0525c5d8c6fc6b0))
* **cache:** implement MemoryCache backed by DashMap ([#445](https://github.com/DevNiola/Prism/issues/445)) ([ddda64f](https://github.com/DevNiola/Prism/commit/ddda64fb10fdfc05953a56f0dceaedc2402c8d0f))
* calculate inclusion fee from fee breakdown ([963661b](https://github.com/DevNiola/Prism/commit/963661b0f55360a5576496b5a1419e183ed47cbd))
* **cli-integration:** add GratCliError to surface Rust panic messages ([3c153e4](https://github.com/DevNiola/Prism/commit/3c153e4be0ab75f620b3a5fb62c1bc14e15d4a18)), closes [#312](https://github.com/DevNiola/Prism/issues/312)
* **cli:** add --config-path override for custom config locations ([2734e0d](https://github.com/DevNiola/Prism/commit/2734e0d360e62ed9b9f7dc86f6f956920ea2671c))
* **cli:** add --fee-stats output for inspect ([f80a25a](https://github.com/DevNiola/Prism/commit/f80a25a0681a1721dcdb52c6b485cfecf02ca784))
* **cli:** add ascii art brand logo to help and version output ([fdb82ba](https://github.com/DevNiola/Prism/commit/fdb82ba36e54194345636a12869b49f4ba2fa15d))
* **cli:** add clean command module ([380dc6f](https://github.com/DevNiola/Prism/commit/380dc6f545a5442cfa33d475910a73be601d8d2d))
* **cli:** add ConfigManager for global Prism config ([b4e9ecd](https://github.com/DevNiola/Prism/commit/b4e9ecd5b66ffbda3eba37f08116e641451c642e))
* **cli:** add global --output json handling across subcommands ([2d9eb86](https://github.com/DevNiola/Prism/commit/2d9eb86c04364df2c9733f943bd830d9b24d9a79))
* **cli:** add global --rpc-url flag to override RPC endpoint ([e756120](https://github.com/DevNiola/Prism/commit/e7561204dbe68005df8ff3a42a89b17aca4edd7c))
* **cli:** add prism clean command to clear local Prism cache ([9fcaf0b](https://github.com/DevNiola/Prism/commit/9fcaf0ba110b42100aa24735dc616f5bb78948fa))
* **cli:** add search_error command handler ([4c66673](https://github.com/DevNiola/Prism/commit/4c66673966a8964be2ead7840f1485d953e94154))
* **cli:** add SectionHeader renderer and validate output formatting ([537c8a4](https://github.com/DevNiola/Prism/commit/537c8a4b02491810370857143d731d3b9e2399a2))
* **cli:** expose search_error command module ([d593cf7](https://github.com/DevNiola/Prism/commit/d593cf77887cd0ef7c28c50ca0d4c84153138f22))
* **cli:** finalize command registration, UI renderers, and Axum serve refactor ([c664693](https://github.com/DevNiola/Prism/commit/c6646939bf29f132486173337aba774067cb256d))
* **cli:** implement MarkdownRenderer for ANSI terminal output ([d176337](https://github.com/DevNiola/Prism/commit/d176337e3cc712f6af5a8054f4502ba887c67c77)), closes [#406](https://github.com/DevNiola/Prism/issues/406)
* clippy lint rules ([40dafa9](https://github.com/DevNiola/Prism/commit/40dafa9b974043a8ed0de7383fc4f3cd7eab665c))
* **cli:** register search-error subcommand ([fe2946f](https://github.com/DevNiola/Prism/commit/fe2946fb681366a314e2ce203b2d8ecd43255f2b))
* consume read/write metrics in execution timeline and resource profile ([5845663](https://github.com/DevNiola/Prism/commit/5845663b5e8f9b1ed7557b825c3fa632ced6165d))
* **core:** add AsyncCache wrapper using spawn_blocking ([974bb9f](https://github.com/DevNiola/Prism/commit/974bb9f9c611272a8b7dbac051720ce5eba61e14))
* **core:** add auth error mappings ([327ba4f](https://github.com/DevNiola/Prism/commit/327ba4fd0d044d5c2d4fb61933857a74c9ec191a))
* **core:** add recursive type decoder ([720605e](https://github.com/DevNiola/Prism/commit/720605e9bacbed85b96427434067974c46222319))
* **core:** add ResourceUsageAnalyzer for surgical transaction budget diagnostics ([41ac2ba](https://github.com/DevNiola/Prism/commit/41ac2ba750ad6dcaa3c680529d78816a259b11fa))
* **core:** add search method to TaxonomyDatabase ([99c4e8f](https://github.com/DevNiola/Prism/commit/99c4e8fd71c5d7375e43d4a3b3828ec5e4202550))
* **core:** add xz decompression support for history archives ([551ee38](https://github.com/DevNiola/Prism/commit/551ee38a414e800484d16900786e44b37ef73cc3)), closes [#450](https://github.com/DevNiola/Prism/issues/450)
* **core:** compare nested ScVal values ([11feb67](https://github.com/DevNiola/Prism/commit/11feb67edc16e2647f4a37e8bf86c41df37aae24))
* **core:** define HostError enum for all Soroban error categories ([f1a0cc4](https://github.com/DevNiola/Prism/commit/f1a0cc444b15c8f13ef90e4cfcc281c2fa306381))
* **core:** extract contract metadata ([f9dbddc](https://github.com/DevNiola/Prism/commit/f9dbddc98d64504a34f9c6d53c6ab6d4390d9aa6))
* **core:** extract error from failed transaction XDR ([#193](https://github.com/DevNiola/Prism/issues/193)) ([4185e7f](https://github.com/DevNiola/Prism/commit/4185e7f4e8e90eeedbf77233c9ec3abfd029461c))
* **core:** implement ArgumentDecoder using function parameter specs ([#375](https://github.com/DevNiola/Prism/issues/375)) ([221c6bc](https://github.com/DevNiola/Prism/commit/221c6bc1c77a64881532837062e4726705c29773))
* **core:** implement CacheProvider trait ([78621aa](https://github.com/DevNiola/Prism/commit/78621aa200ece67aa686e4b71f5f0d1bbf5529e3)), closes [#403](https://github.com/DevNiola/Prism/issues/403) [#404](https://github.com/DevNiola/Prism/issues/404) [#405](https://github.com/DevNiola/Prism/issues/405) [#402](https://github.com/DevNiola/Prism/issues/402)
* **core:** implement ChainAnalyzer for nested contract call failures ([#343](https://github.com/DevNiola/Prism/issues/343)) ([bc8ae3d](https://github.com/DevNiola/Prism/commit/bc8ae3dfec848c3ea3977b6a6f3dfe772e43e168))
* **core:** implement DeepestErrorFinder for root error detection ([0d987a9](https://github.com/DevNiola/Prism/commit/0d987a9d04f639ff55929bd0b9e644fe09418748))
* **core:** implement DiagnosticEvent XdrCodec parser ([5e414c5](https://github.com/DevNiola/Prism/commit/5e414c59d6a83f177b4933896a06a186c1148286))
* **core:** implement DiskCache using sled ([9bdae65](https://github.com/DevNiola/Prism/commit/9bdae653b32d6b56971cbec0dd2c3c8187a02678)), closes [#403](https://github.com/DevNiola/Prism/issues/403)
* **core:** implement multi-op transaction decoder ([#377](https://github.com/DevNiola/Prism/issues/377), [#379](https://github.com/DevNiola/Prism/issues/379)) ([9681cd1](https://github.com/DevNiola/Prism/commit/9681cd12dd83743d9d5e761bae32dda76edbc51c))
* **core:** implement ReturnValueDecoder and FunctionCallDecoder for contract return values ([0fad12f](https://github.com/DevNiola/Prism/commit/0fad12f0ef3dc27be9cc6ae99bf14fab59e9a0e5))
* **core:** implement tuple decoder ([64a8eba](https://github.com/DevNiola/Prism/commit/64a8eba3b77b7b489cc282d81346e4353768e622))
* **core:** implement XdrDiff for AccountEntry ([24ef0de](https://github.com/DevNiola/Prism/commit/24ef0deae4d7bc7f89cd97c7294a5f2a6725a400)), closes [#453](https://github.com/DevNiola/Prism/issues/453)
* **core:** move DeepestErrorFinder into dedicated deepest_error.rs ([7bf2e0a](https://github.com/DevNiola/Prism/commit/7bf2e0a9242b3f6c707e85a8015cec881f9556ea)), closes [#393](https://github.com/DevNiola/Prism/issues/393) [#378](https://github.com/DevNiola/Prism/issues/378)
* **core:** parse UdtStructV0 struct metadata from contract spec WASM ([bf373c3](https://github.com/DevNiola/Prism/commit/bf373c32d20ff33bdb0aa1483ab988017a75cc25))
* **core:** validate Soroban contract IDs with C-prefix checks ([#158](https://github.com/DevNiola/Prism/issues/158)) ([5d82b53](https://github.com/DevNiola/Prism/commit/5d82b53808e4896ce87239826398b30f163479d8))
* decode address-with-nonce from Soroban auth entries ([f3c5541](https://github.com/DevNiola/Prism/commit/f3c55412477f46aaa5c7910ecee42ec73755846e))
* decode and display refundable_resource_fee from Soroban tx data ([e9147d7](https://github.com/DevNiola/Prism/commit/e9147d791f485834187e1f38d26ed11ba18b9943)), closes [#277](https://github.com/DevNiola/Prism/issues/277)
* decode ed25519 signature bytes from auth entries into hex ([56815e4](https://github.com/DevNiola/Prism/commit/56815e4e8802981393e792359bfd7575755a8702)), closes [#222](https://github.com/DevNiola/Prism/issues/222)
* decode non_refundable_resource_fee and display in UI ([9cf747e](https://github.com/DevNiola/Prism/commit/9cf747ee5ee0f4f29bc059a9302805b7727f26d8))
* **decode:** add complete mapping for Storage error subcodes ([5b62b7c](https://github.com/DevNiola/Prism/commit/5b62b7c0883ac84bf566edd7d24afb6f34b2125a))
* **decode:** add per-resource fee breakdown for Soroban resource fees ([#64](https://github.com/DevNiola/Prism/issues/64)) ([ab7ef3f](https://github.com/DevNiola/Prism/commit/ab7ef3f2c36cad343d0a77e928218831d77b5828))
* **decode:** resolve enum values from contract specs ([a7df479](https://github.com/DevNiola/Prism/commit/a7df479c20970214fae9ceff6c78f700e86a6478))
* **decode:** StructDecoder resolves ScVal::Map to its declared struct ([642b433](https://github.com/DevNiola/Prism/commit/642b43386d513d97bea4a563cc57555d3d2ebead))
* distinguish Ed25519 and Smart Wallet signatures ([ca7b8db](https://github.com/DevNiola/Prism/commit/ca7b8db2554885f6be146f2627aec50282a26fd0)), closes [#271](https://github.com/DevNiola/Prism/issues/271)
* enforce address length validation in Address::new and related methods ([5e61956](https://github.com/DevNiola/Prism/commit/5e6195661760a4a77b75231fa59587bdb0b0910e))
* **examples:** flatten TOML error taxonomy into O(1) lookup dictionary ([dae5ec3](https://github.com/DevNiola/Prism/commit/dae5ec393813315d0d48fdb50663cbb8c962725b)), closes [#308](https://github.com/DevNiola/Prism/issues/308)
* expand error taxonomy with related errors, docs, protocol versioning, and examples ([82e88de](https://github.com/DevNiola/Prism/commit/82e88de9fdcea82ff05d83b07c44509b9e8c4bb4))
* extract and display ledger read byte usage from Soroban metadata ([0ea59d9](https://github.com/DevNiola/Prism/commit/0ea59d9bd8943f505e014ed121ad4f67262e3b76))
* Extract LedgerHeader from History Archive Checkpoints ([cfd4089](https://github.com/DevNiola/Prism/commit/cfd40893814fb2656599469c01c66156dba97790))
* Fixed Contract Values Cannot Be Converted Into Readable JSON for Debugging ([bd131dc](https://github.com/DevNiola/Prism/commit/bd131dc5d05397866e13564a7873106d2b55aa14))
* group subcommands in prism help output ([b3b3928](https://github.com/DevNiola/Prism/commit/b3b3928057dd581a14b20841329b85f2dadff2d2))
* handle edge cases in scval decoder and add tests ([fb94042](https://github.com/DevNiola/Prism/commit/fb9404299ca02c449f36a62d5310a2f4e0aef8c8))
* Ignore terminal events from superseded sockets ([5c41799](https://github.com/DevNiola/Prism/commit/5c41799e09af81c705fe358190d7bfdb7136c92f))
* implement AI request budget tracking, token usage limits, concurrency control, and Redis-backed caching system ([3c19c0d](https://github.com/DevNiola/Prism/commit/3c19c0d5be89d581700833d68743d3f9a066de5b))
* implement ArchiveErrorKind and wire into PrismError ([#169](https://github.com/DevNiola/Prism/issues/169)) ([c7c6d0c](https://github.com/DevNiola/Prism/commit/c7c6d0cfcb3027d2e2b2e107e3bed00be697e751))
* implement async SorobanRpcClient with reqwest ([a2fdf66](https://github.com/DevNiola/Prism/commit/a2fdf66a08fac904e5f3a55e215a924229c00b18))
* implement batch transaction decoding command with an interactive error summary UI ([09d84d1](https://github.com/DevNiola/Prism/commit/09d84d15c160fc817399022bebb77bbb3ee50995))
* Implement CLI History Command ([#420](https://github.com/DevNiola/Prism/issues/420)) ([2f2b564](https://github.com/DevNiola/Prism/commit/2f2b5649111e05e61bfc063d532a0babcd66bc49))
* Implement CLI History Command ([#420](https://github.com/DevNiola/Prism/issues/420)) ([c678dd9](https://github.com/DevNiola/Prism/commit/c678dd93b4a061d9bc89e6277c9ff06eeaa0f669))
* Implement CLI History Command ([#420](https://github.com/DevNiola/Prism/issues/420)) ([759e36c](https://github.com/DevNiola/Prism/commit/759e36c5457ad59b6d956dcc9d84bb9dade60f9c))
* Implement CLI History Command ([#420](https://github.com/DevNiola/Prism/issues/420)) ([37865d5](https://github.com/DevNiola/Prism/commit/37865d5e065c1b6379a5e8e5a9d17de5f7239da0))
* Implement ContextTable using tabled for decoded arguments ([d415391](https://github.com/DevNiola/Prism/commit/d415391f818744242b3edfdfead7e7940cdc9919))
* implement ContractErrorResolver for Soroban smart contract custom error resolution ([8b4b998](https://github.com/DevNiola/Prism/commit/8b4b99877b9612a9af7c0f9078d17c4ab90f41c4))
* implement json_to_scval converter for reverse SCVal parsing ([6f52ff3](https://github.com/DevNiola/Prism/commit/6f52ff30e4d083a5e2e5a3fc3b4877aaf5c80a93))
* implement prism db update command with progress spinner ([19aed20](https://github.com/DevNiola/Prism/commit/19aed20db5b9a30aa89d9d72877ca0317897fadc)), closes [#22](https://github.com/DevNiola/Prism/issues/22)
* implement prism decode argument parsing and validation ([d45055c](https://github.com/DevNiola/Prism/commit/d45055c04ee931183495bdf2fb0af9348bd88058))
* implement prism login command for secure credential storage ([#34](https://github.com/DevNiola/Prism/issues/34)) ([9e62257](https://github.com/DevNiola/Prism/commit/9e622571f53ff5071b9e427503e8306c3ab21f6c))
* implement SCSpecStructV0 extraction from WASM custom sections ([e9121d1](https://github.com/DevNiola/Prism/commit/e9121d1139b6764196ea3c44c6c3d0cdb2bebf9d))
* Implement StateDiff table with Old Value | New Value display ([2214463](https://github.com/DevNiola/Prism/commit/221446392ed7f5020b16c9217eeac762ba349f3e)), closes [#20](https://github.com/DevNiola/Prism/issues/20)
* Implement StaticFileServer for prism serve ([a2aa0b3](https://github.com/DevNiola/Prism/commit/a2aa0b3d19508ad76d14841ab6e55c5fa02163fd)), closes [#30](https://github.com/DevNiola/Prism/issues/30)
* implement TraceId propagation across replay state (closes [#451](https://github.com/DevNiola/Prism/issues/451)) ([26b864b](https://github.com/DevNiola/Prism/commit/26b864b25a274926ee42e221f5edddfada46db15))
* Implement WasmCache for Contract Bytecode ([#405](https://github.com/DevNiola/Prism/issues/405)) ([d648e1b](https://github.com/DevNiola/Prism/commit/d648e1b2f938f76d4dddcbaf8674e9c83baadbda))
* implement WebSocket streaming for trace nodes ([#32](https://github.com/DevNiola/Prism/issues/32)) ([4284a65](https://github.com/DevNiola/Prism/commit/4284a65163b903f329392ab73bf13e3022bfb6c6))
* implement XdrCodec trait for TransactionEnvelope ([58d987f](https://github.com/DevNiola/Prism/commit/58d987f68e75d55969eb649658a36183626ef81f))
* implement XdrDiff for ContractCodeEntry ([21822b2](https://github.com/DevNiola/Prism/commit/21822b2c4e5cbeba51c66069bf7fd80a180306d0))
* implement XdrDiff for ContractDataEntry ([6d2f59e](https://github.com/DevNiola/Prism/commit/6d2f59e55ca8e91f63e8418abae839beabbc51f5))
* Implement XdrDiff for TrustLineEntry ([#454](https://github.com/DevNiola/Prism/issues/454)) ([cb17e3d](https://github.com/DevNiola/Prism/commit/cb17e3d68e717c8f7a3e407c16999aff51c10211))
* improve spec decoder with extract_raw_section and extract_structs methods ([b0645db](https://github.com/DevNiola/Prism/commit/b0645db221d7b7e8689a38fbddb8c445c1ed5b01))
* initialize CLI with clap and anyhow, enable graceful help exit ([7471946](https://github.com/DevNiola/Prism/commit/747194661678e4c6969e0b39fccf80c8e251ade8))
* initialize CLI with clap and anyhow, enable help on empty args ([ba03fd8](https://github.com/DevNiola/Prism/commit/ba03fd8b4f67809bd573a2722620e3e8ba5dc2af))
* Map Budget error subcodes to detailed descriptions and severities ([8d5d3a9](https://github.com/DevNiola/Prism/commit/8d5d3a94c6387362caac11f36c7a7eb4744e89e6))
* map HostError::Crypto codes to descriptive messages ([57b7af4](https://github.com/DevNiola/Prism/commit/57b7af4fe5b618e4d2b90333049d1e413d8ebd91))
* map HostError::Events codes to human-readable descriptions ([027ff7f](https://github.com/DevNiola/Prism/commit/027ff7f892c0f0f5ccece9941ffdeffce1fee138))
* map standard HostError::Contract codes to human-readable descriptions ([9f654d1](https://github.com/DevNiola/Prism/commit/9f654d1382c595a7bdb355e20d261e536732d005))
* Map Value error subcodes to detailed descriptions and severities ([ae80f13](https://github.com/DevNiola/Prism/commit/ae80f13f8f73e8c8defa0239a81431aa62bf98cb))
* map Wasm host-error codes to human-readable descriptions ([ed69e44](https://github.com/DevNiola/Prism/commit/ed69e446b456951d7cd8cb16647e1cbaebdd77a6))
* **mock-replay-submitter:** implement exponential backoff polling for job status ([59a357c](https://github.com/DevNiola/Prism/commit/59a357c8a04fd2e36a19cb7a2d134447dfee4d5d))
* network flag with validation ([8c6c7cc](https://github.com/DevNiola/Prism/commit/8c6c7cc639e7fdc7ed5c4884b4d90bfaee9510e6))
* parse and compare ledger write bytes from transaction metadata ([a27c0ee](https://github.com/DevNiola/Prism/commit/a27c0ee11a346afff75ef9280655a1e635096aac))
* parse memory usage from diagnosticEvents metadata ([4ce71de](https://github.com/DevNiola/Prism/commit/4ce71de0b8c4f4e55ca2d629be8ce2b90bc20d5a))
* parse UdtStructV0 entries from contract spec ([3314ade](https://github.com/DevNiola/Prism/commit/3314adee7a4dce57e2e59b960804f2bf42eb916c))
* project structure ([f3b4b5b](https://github.com/DevNiola/Prism/commit/f3b4b5bc4f5b403dfb10dbb163b3d9c3173d768b))
* **replay:** add ledger state injection for what-if sandbox replay ([#65](https://github.com/DevNiola/Prism/issues/65)) ([24cb257](https://github.com/DevNiola/Prism/commit/24cb2575bd41b937b574a4c86d6474647dbf97e0))
* **replay:** implement sandbox execution and hot-path state reconstruction ([69922dc](https://github.com/DevNiola/Prism/commit/69922dc22745832a276901e60e1c4e4dbdcf6d4c)), closes [#391](https://github.com/DevNiola/Prism/issues/391)
* **rpc:** add exponential backoff retry with 1s/2s/4s delays ([#67](https://github.com/DevNiola/Prism/issues/67)) ([93a543d](https://github.com/DevNiola/Prism/commit/93a543da3d7e3e2e2f7265bf075e556f27119aa8))
* **rpc:** batch ledger entry requests ([9b762b5](https://github.com/DevNiola/Prism/commit/9b762b55f9d71869b6e6ba974781ac3a88ff51cd))
* **rpc:** implement get_transaction for Soroban network status ([f7cc746](https://github.com/DevNiola/Prism/commit/f7cc74617ba8bf46b7cdf4878a263b6e0277956e))
* **rpc:** implement typed simulate_transaction method ([#99](https://github.com/DevNiola/Prism/issues/99)) ([0340a74](https://github.com/DevNiola/Prism/commit/0340a740101b2c4e865f92a024bdd512c404f145))
* set default port to 3000 for prism serve ([28eb970](https://github.com/DevNiola/Prism/commit/28eb970468baed0fa48616f3f50adb52c22f7290))
* setup global tracing subscriber for tests ([0d6f5d4](https://github.com/DevNiola/Prism/commit/0d6f5d431f00e6300db6aff7c407e038a3325573))
* **spec:** add TypeResolver to translate SCSpecTypeDef into readable type names ([3017a62](https://github.com/DevNiola/Prism/commit/3017a62ffe6a88ba7ae07adec49de90706d94860))
* **spec:** extract contractspecv0 custom section using wasmparser ([a6b7456](https://github.com/DevNiola/Prism/commit/a6b7456c1cd38c2493a3aeac3b2168a9ef4ecc07))
* split transaction fee into inclusion and resource components ([c73e467](https://github.com/DevNiola/Prism/commit/c73e4675fecedaea95a1c31faaa5f8f0b60aabd9))
* split transaction fee into inclusion and resource components ([02284b2](https://github.com/DevNiola/Prism/commit/02284b2f7ce8899f8fdec8c5a13dff4665abe8ec))
* support decoding multi-operation Stellar transactions ([d31d9fa](https://github.com/DevNiola/Prism/commit/d31d9fa34ecb8b106cd8b4ac6139e9e387019f4b))
* support multi-operation transaction decoding and update CLI handling ([420f766](https://github.com/DevNiola/Prism/commit/420f766c75be88342c85658c45b0bf7c8bffda53))
* **tests:** add integration test for decode command loop ([8618441](https://github.com/DevNiola/Prism/commit/8618441c3d5623bd12c3735fd51f565131178081))
* update build files ([6b707db](https://github.com/DevNiola/Prism/commit/6b707db2e20028fdc9b3a58de269513cf9e6fc5f))
* **wasm:** serialize failing_contract_id via DiagnosticEventWalker in WASM bindings ([d32a63c](https://github.com/DevNiola/Prism/commit/d32a63cb6c9995777a8847094c091e80f6a6be8c))
* **web:** add illustrated page empty states ([ceb396d](https://github.com/DevNiola/Prism/commit/ceb396dd1bada17ad31e8da68e5e27b980f816ec))
* **web:** add micro-interactions for interactive elements ([#129](https://github.com/DevNiola/Prism/issues/129)) ([4073e7d](https://github.com/DevNiola/Prism/commit/4073e7d1611d4efa7e495b71a4aa2b3a6b082cc0))
* **web:** add recent transactions history list on home page ([#125](https://github.com/DevNiola/Prism/issues/125)) ([81a57f3](https://github.com/DevNiola/Prism/commit/81a57f3c65217d6bf10128eb10d7b25106d9b167))
* **web:** clarify decode result hierarchy ([472f1b5](https://github.com/DevNiola/Prism/commit/472f1b5aba60d680b2873db41141e67b1e9a54e3))
* **web:** create reusable ErrorBoundary with WASM fallback and reload ([bda0bf7](https://github.com/DevNiola/Prism/commit/bda0bf7844da5750c077e1b9ceb2ad0747f2c4d1))
* **web:** export ErrorBoundary and withErrorBoundary from components barrel ([a555292](https://github.com/DevNiola/Prism/commit/a555292c6c1c33d82e96de7b8e8f4e17b14f109f))
* **web:** update wasm module loader with error handling and reload support ([5a005b1](https://github.com/DevNiola/Prism/commit/5a005b1ebc47375988955771360a8e8b11513663))
* **web:** wrap ContractErrorView with ErrorBoundary and wasm loader ([ce15616](https://github.com/DevNiola/Prism/commit/ce1561643e9194945205c9088572c69c30901c67))
* **xdr:** add XdrCodec impl for ScMapEntry ([716b4e5](https://github.com/DevNiola/Prism/commit/716b4e5381985a56d0e2e571c833666b911da195))
* **xdr:** add XdrCodec impls for ScMap and LedgerKey ([3fa5b7d](https://github.com/DevNiola/Prism/commit/3fa5b7d3c0e9585cd2395bd9e477f974c61c4584))
* **xdr:** add XdrCodec impls for ScVal scalar sub-types ([1d6387a](https://github.com/DevNiola/Prism/commit/1d6387aeafb45b42a068f8777cd07fb81949f468))
* **xdr:** implement XdrCodec for SCMap with round-trip tests ([9023254](https://github.com/DevNiola/Prism/commit/9023254a3885464c1ff2dec980b7c29ebb9659ff)), closes [#249](https://github.com/DevNiola/Prism/issues/249)

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- CHANGELOG.md and release process documentation (#90)
- WASM bridge documentation (#85)
- Caching layer architecture documentation (#89)
- Mintlify documentation site configuration guide (#83)

---

## [0.1.0] - 2024-01-01

### Added
- Initial release of Prism (Grat) — Soroban Transaction Debugger.
- **Core Library** (`crates/core`): Shared Rust engine for decoding, replaying, and debugging Soroban transactions.
- **CLI** (`crates/cli`): Command-line interface with `decode`, `inspect`, `trace`, `profile`, `diff`, `replay`, `whatif`, `export`, `serve`, and `db-update` commands.
- **WASM** (`crates/wasm`): Core logic compiled to WebAssembly for browser-based decoding via `wasm-bindgen`.
- **Web App** (`apps/web`): Interactive Next.js 16 dashboard for shareable debug sessions.
- **Server** (`apps/server`): Async task processor and WebSocket server for trace streaming.
- **VS Code Extension** (`extensions/vscode`): Inline error decoding and transaction debugging for VS Code.
- Three-tier caching system: in-memory (`DashMap`), disk (`sled`), and WASM-specific (SHA-256 keyed) backends.
- Authorization type detection: distinguishes Ed25519 account signatures from Smart Wallet contract authorizations.
- Diagnostic event walker for identifying failing contract IDs from XDR diagnostic events.
- Error taxonomy database (`taxonomy/enhanced_error_taxonomy.toml`) with categorized Soroban host errors.
- Resource profiling: CPU instruction and memory usage reporting against ledger limits.

### Security
- All network requests use `rustls-tls` — no OpenSSL dependency.

---

## How to Read This Changelog

- **Added** — new features.
- **Changed** — changes to existing functionality.
- **Deprecated** — soon-to-be-removed features.
- **Removed** — features removed in this release.
- **Fixed** — bug fixes.
- **Security** — security-related fixes or improvements.

[Unreleased]: https://github.com/DevNiola/Prism/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/DevNiola/Prism/releases/tag/v0.1.0
