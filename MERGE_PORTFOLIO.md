# Verified Merge Portfolio

This is the canonical detailed ledger for Shin's 50 currently publicly verifiable upstream accepted repairs across 44 public repositories.

The current 50/44 total consists of 49 GitHub-recorded merged PRs across 43 repositories, plus [OpenSSL #32685](https://github.com/openssl/openssl/pull/32685), whose repair was integrated into `master` by maintainers in one additional repository. The OpenSSL repair is counted once as an accepted upstream repair; it is not a GitHub-recorded merged PR. The same repair was later cherry-picked for OpenSSL 4.1.

Verified against GitHub `author:shin4141 is:merged` on 2026-10-16 JST, excluding Shin-owned repositories. Forward-only update on 2026-10-22 JST: the fresh `merged:>=2026-10-16` search found [BTCPay Server #7679](https://github.com/btcpayserver/btcpayserver/pull/7679), merged on 2026-10-19 UTC into a previously uncounted upstream repository. This adds one direct merge and one repository; the earlier 46/40 ledger is preserved. Each direct contribution is counted once; multiple PRs in the same upstream repository share one repository count. Forward-only update on 2026-10-25 JST: [Faker #4145](https://github.com/faker-js/faker/pull/4145), merged on 2026-10-24 UTC, adds one direct contribution in the previously uncounted `faker-js/faker` repository.

Forward-only update on 2026-11-28 JST: [Apache Jena #4314](https://github.com/apache/jena/pull/4314), merged on 2026-10-31 17:29:52 UTC as commit `141922c9502b93b4dfacf27aedd22756e24f1a3f`, added one direct contribution in the previously uncounted `apache/jena` repository. [Apache Jena 6.3.0 CHANGES](https://github.com/apache/jena/blob/main/CHANGES.txt#L67-L69) credits `@shin4141`; the release is dated 2026-11-22. Release inclusion is evidence of retention, not another merge.

Forward-only update on 2026-12-02 JST: the previously counted `rictaworks/questboard` repository and PR #151 are no longer publicly available, so that historical record is excluded from the current publicly re-verifiable totals.

These are public OSS contributions, not client engagements or evidence of paid commercial conversion.

## Maintainer-integrated repair counted in the current 50/44 total

- [OpenSSL #32685](https://github.com/openssl/openssl/pull/32685) — recursive RAND seed-source construction was changed from stack exhaustion to a clean failure path. Maintainers integrated the repair into `master` as [commit `aeeca5a9`](https://github.com/openssl/openssl/commit/aeeca5a9e07166183fe323f336c9177a9b524c78); the same repair was later cherry-picked for OpenSSL 4.1. This counts as one accepted upstream repair in one additional repository, separate from the 49 GitHub-recorded merged PRs.

## Historical record excluded from current totals

- Questboard #151 in `rictaworks/questboard` was previously recorded in this ledger as merged. The repository and PR are no longer publicly available as of 2026-12-02, so this historical record is not included in the current publicly re-verifiable 50/44 total.

[← Back to the profile README](README.md)

## Boundary coverage

![STATE / TRANSITION ×8](https://img.shields.io/badge/STATE%20%2F%20TRANSITION-8-1f6feb?style=flat-square&labelColor=1f6feb) ![DATA / CONTEXT ×8](https://img.shields.io/badge/DATA%20%2F%20CONTEXT-8-8250df?style=flat-square&labelColor=8250df) ![CONFIG / POLICY ×11](https://img.shields.io/badge/CONFIG%20%2F%20POLICY-11-9a6700?style=flat-square&labelColor=9a6700) ![RETRY / RECOVERY ×6](https://img.shields.io/badge/RETRY%20%2F%20RECOVERY-6-1a7f37?style=flat-square&labelColor=1a7f37) ![INSTALL / COMPLETION ×3](https://img.shields.io/badge/INSTALL%20%2F%20COMPLETION-3-bc4c00?style=flat-square&labelColor=bc4c00) ![TRANSPORT / PARTIAL PROGRESS ×1](https://img.shields.io/badge/TRANSPORT%20%2F%20PARTIAL%20PROGRESS-1-0e7490?style=flat-square&labelColor=0e7490) ![NUMERIC / REPRESENTATION ×12](https://img.shields.io/badge/NUMERIC%20%2F%20REPRESENTATION-12-cf222e?style=flat-square&labelColor=cf222e)

## STATE / TRANSITION ×8

- [NVIDIA / GPU Operator #3028](https://github.com/NVIDIA/gpu-operator/pull/3028) — GPU-pod selection during driver upgrades includes GPU and MIG limits/requests in native sidecars (`initContainers` with `restartPolicy: Always`), preserving the phase gate, ordinary-container checks, DRA fallback, and regular init-container behavior → **MERGED**
- [Microsoft / terraform-provider-power-platform #1254](https://github.com/microsoft/terraform-provider-power-platform/pull/1254) — HTTP 409 is accepted as idempotent success only after the requested remote state is observed; otherwise the existing bounded retry continues and unresolved convergence returns an error → **MERGED**
- [BTCPay Server #7679](https://github.com/btcpayserver/btcpayserver/pull/7679) — a missing Lightning payment lookup result leaves a payout with saved proof in progress and retains its payment hash for a later check; confirmed Failed and Complete outcomes, exceptions, and no-proof cases retain their existing behavior → **MERGED** on 2026-10-19 UTC. No real payment was made in the local verification.
- [Weftmap #175](https://github.com/DataDave-Dev/weftmap/pull/175) — stale graph and error invalidation across workspace context changes → **MERGED**
- [makoto2 #56](https://github.com/pooza/makoto2/pull/56) — process-state truth / permission handling; maintainer reproduced the failure and re-verified the repair with real `EACCES` → **MERGED**
- [Codesema #32](https://github.com/getCodesema/codesema-cli/pull/32) — renamed and copied preview entries retain the destination path used for later status and diff lookup → **MERGED**
- [Mercur #1399](https://github.com/mercurjs/mercur/pull/1399) — terminal payment evidence is counted once so fully captured/refunded collections do not collapse into false partial states → **MERGED**
- [Vercel Workflow #3575](https://github.com/vercel/workflow/pull/3575) — the step entity and matching `step_created` event now commit atomically, while old partial-write orphans can still be drained without losing replay history → **MERGED**

## DATA / CONTEXT ×8

- [OSC / Open OnDemand #5725](https://github.com/OSC/ondemand/pull/5725) — an absent Slurm GRES field follows the missing-value display path instead of crashing Active Jobs rendering, after review-driven coercion/display refinement → **MERGED**
- [PyScrappy #148](https://github.com/mldsveda/PyScrappy/pull/148) — derived-selector context inheritance; maintainer independently verified the repair locally and confirmed the regression coverage → **MERGED**
- [Job Autofill #215](https://github.com/ritsth/job-autofill-extension/pull/215) — preserve known metadata when blank inputs would otherwise overwrite it → **MERGED**
- [Job Autofill #221](https://github.com/ritsth/job-autofill-extension/pull/221) — company detection falls back to trimmed image alt text when visible text is absent; visible text retains priority; blank alt values preserve selector fallthrough → **MERGED**
- [RDKit #9512](https://github.com/rdkit/rdkit/pull/9512) — safely representable radical state is preserved across the direct InChI adapter so direct identifier generation agrees with the MolBlock path for the reported single-radical case → **MERGED**
- [Adyen / adyen-node-api-library #1760](https://github.com/Adyen/adyen-node-api-library/pull/1760) — payment infrastructure / public API contract. The public Session Authentication API lacked its generated models in the public `Types` namespace → add the missing export and test it through the package entrypoint → a human reviewer thanked, approved, and merged the patch.
- [Kakao / actionbase #505](https://github.com/kakao/actionbase/pull/505) — a pooled `EdgeBuffer` was permanently lost when encoding threw before release; returning the borrowed buffer in `finally` preserves the original exception and lets the next encode reuse the pool → **MERGED**. The maintainer confirmed the one-buffer regression fails on `main`, passes with the patch, and invited a follow-up for pool exhaustion.
- [Amazon Web Services (AWS) / Durable Execution SDK for JavaScript #982](https://github.com/aws/aws-durable-execution-sdk-js/pull/982) — successful batch branches returning `undefined` retain their status, count, and position in result views; real and mock views filter by status instead of dropping defined-status results with undefined values → **MERGED**


## CONFIG / POLICY ×11

- [Rundeck #10488](https://github.com/rundeck/rundeck/pull/10488) — project archive imports that change configuration now require `configure` authorization in addition to `import`, while jobs-only imports retain their existing authorization; GUI and API checks preserve API-version normalization and existing SCM/ACL checks → **MERGED**. The original PR and its [CI preparation PR #10650](https://github.com/rundeck/rundeck/pull/10650) are both merged; the repair reached `main` on 2026-09-25 UTC (2026-09-26 JST) in [commit 4a1d24a](https://github.com/rundeck/rundeck/commit/4a1d24a762b57ec5909028748ee43856a13bb491). Counted once for the same contribution.

- [ESA / pagmo2 #634](https://github.com/esa/pagmo2/pull/634) — align BFE tests and documentation with C++20 stateless-lambda default constructibility while preserving production BFE and type-trait implementations; the maintainer confirmed the compatibility issue, passing BFE test, and focused scope → **MERGED** on 2026-09-23 ([merge commit 6ec1cde](https://github.com/esa/pagmo2/commit/6ec1cdedf071957564ca0a1c6708cc4e9574c38c)).

- [NIST / macOS Security Compliance Project #775](https://github.com/usnistgov/macos_security/pull/775) — rules explicitly classified as `Excluded Rules` are omitted from the generated JSON manifest while the existing configuration-profile exclusion behavior remains unchanged, with regression coverage for included and excluded rules → **MERGED**

  Release evidence: The project’s official [mSCP 2.0, Release 27.0 notes](https://github.com/usnistgov/macos_security/releases/tag/release_27.0) list #775 under Pull Requests and `@shin4141` under New Contributors (published 2026-09-11). This is additional release-level evidence for the same contribution, not an additional merge.
- [bmad-loop #587](https://github.com/bmad-code-org/bmad-loop/pull/587) — strict `limits.*` scalar validation prevents quoted or wrong-type TOML values from silently changing policy meaning → **MERGED**
- [makoto2 #94](https://github.com/pooza/makoto2/pull/94) — service URLs preserve their HTTP(S)-only contract by rejecting misspelled or non-HTTP(S) schemes during configuration validation → **MERGED**
- [Rosetta #284](https://github.com/griddynamics/rosetta/pull/284) — configurable Curiocity turn caps flow through case config and CLI override while preserving the existing 100-turn default → **MERGED**
- [Rosetta #285](https://github.com/griddynamics/rosetta/pull/285) — plan writes reject empty, whitespace-only, and non-string names through shared validation while preserving omitted-name defaults → **MERGED**
- [Rosetta #362](https://github.com/griddynamics/rosetta/pull/362) — reject duplicate `suites[].id` values during config parsing before prompt benchmark runs, with regressions that preserve variant-ID reuse across distinct suites; this prevents mixed statistics and sample replies. The maintainer approved the validation point and tests → **MERGED** in [commit 7dd0298](https://github.com/griddynamics/rosetta/commit/7dd02985403b29ec0837ec1abc9e005acac52020).
- [Dynawo / DyCoV #385](https://github.com/dynawo/dyn-grid-compliance-verification/pull/385) — power-grid compliance tooling / explicit correctness acceptance. A missing parameter set produced an empty XPath result that bypassed absence handling → treat the empty result as missing and add regression coverage → the maintainer stated “the change is correct,” extended Shin’s branch with the adjacent fix and tests, verified 778 passed and `ruff` clean, and merged.

- [Works Applications / sudachi.rs #360](https://github.com/WorksApplications/sudachi.rs/pull/360) — update PyO3 while deliberately dropping Python 3.13t support at the public import boundary, preserving Python 3.14t and regular CPython 3.10+ ABI3 wheels, and keeping the distribution matrix aligned with that support policy → **MERGED**
- [baserCMS / basercms #4554](https://github.com/baserproject/basercms/pull/4554) — deleting a custom field cannot drop a shared entry-table column, including implicit `id`; ordinary custom-column deletion remains available. This deletion guard does not restore previously lost data → **MERGED**


## RETRY / RECOVERY ×6

- [Samsung / TizenRT #7549](https://github.com/Samsung/TizenRT/pull/7549) — failed FTL/FTL-NAND initialization releases the child buffers it still owns; buffer-helper failure unwinds partial allocation before returning, and active semaphores are initialized only after enabled buffer allocations succeed. Successful registration retains its resources → **MERGED**
- [FOSSLight / fosslight_util #319](https://github.com/fosslight/fosslight_util/pull/319) — destination-directory setup failure no longer removes the active log handler before the caller can record the error; the merged fix prepares the destination first, preserves the original log for diagnostics, and keeps later relocation retry usable → **MERGED**
- [Weftmap #178](https://github.com/DataDave-Dev/weftmap/pull/178) — a failed tree-sitter initialization remains a failure for the current caller while clearing the cached promise so a later request can retry → **MERGED**
- [Python Code Health Analyzer #19](https://github.com/Johnkothapalli/python-code-health-analyzer/pull/19) — malformed cached reports recover as cache misses without swallowing SQLite operational failures, then repopulate with valid analysis state → **MERGED**
- [Kakao / actionbase #506](https://github.com/kakao/actionbase/pull/506) — an exhausted encoder buffer pool allocates a fallback `EdgeBuffer` instead of throwing at `reset()`; overlapping encodes retain independent buffers while the pooled fast path and release behavior remain unchanged → **MERGED**
- [Universal Robots / Client Library #588](https://github.com/UniversalRobots/Universal_Robots_Client_Library/pull/588) — `disconnect()` interrupts the G5 dashboard welcome receive without entering timeout retries, preserving partial bytes and restoring the configured receive timeout. Driver-level prompt shutdown also requires the separate [Driver #2013](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/pull/2013) change; the library merge alone does not resolve that combined path → **MERGED**


## INSTALL / COMPLETION ×3

- [Toyota Connected / emb_cli #240](https://github.com/toyota-connected/emb_cli/pull/240) — package staging no longer launches `chmod` once per mode-bearing file; the merged fix batches unique destinations by mode within bounded argv chunks while preserving repeated-destination copy/permission order, copied content, and nonzero-`chmod` failure handling → **MERGED**
- [RNAlysis #289](https://github.com/GuyTeichman/RNAlysis/pull/289) — incomplete R-package installation cannot silently continue as if required packages are available → **MERGED**
- [KaotoIO camel-catalog #130](https://github.com/KaotoIO/camel-catalog/pull/130) — catalog generation now fails when an aggregate handler throws instead of silently continuing, while preserving the original failure cause → **MERGED**

## TRANSPORT / PARTIAL PROGRESS ×1

- [Wingfoil #839](https://github.com/wingfoil-io/wingfoil/pull/839) — partial non-blocking FIX/TCP writes; maintainer confirmed the diagnosis and repair before merge → **MERGED**

## NUMERIC / REPRESENTATION ×12

- [NASA JPL — Explorer-1 design system. MERGED PR #892 in nasa-jpl/explorer-1.](https://github.com/nasa-jpl/explorer-1/pull/892) `BlockInlineImage: prevent text overlap` was merged on 2026-12-11 JST in [commit `401c8a1`](https://github.com/nasa-jpl/explorer-1/commit/401c8a14078018ac42325af2f7326989587f3c40).
- [Faker / faker-js #4145](https://github.com/faker-js/faker/pull/4145) — floor the scaled distributor result before adding the integer lower bound so generation does not round past the inclusive upper bound; `number.float()` with `multipleOf` shares this integer path → **MERGED** on 2026-10-24 UTC.
- [Apache Jena #4314](https://github.com/apache/jena/pull/4314) — SPARQL string ordering compares Unicode code points rather than UTF-16 code units, correcting comparison and sort order for supplementary-plane characters → **MERGED** on 2026-10-31 UTC. Credited to `@shin4141` in [Apache Jena 6.3.0 CHANGES](https://github.com/apache/jena/blob/main/CHANGES.txt#L67-L69), released 2026-11-22.

- [Panasonic Connect / Teams hook #188](https://github.com/PanasonicConnect/notify-teams-workflows-webhook/pull/188) — notification text is escaped as JSON string content and substituted in one pass, preserving quotes, backslashes, line breaks, repeated placeholders, and literal `$&` text in Adaptive Cards → **MERGED**
- [PowerGridModel / power-grid-model #1547](https://github.com/PowerGridModel/power-grid-model/pull/1547) — short-circuit voltage scaling now applies the matching `1/c` source-admittance factor consistently to matrix assembly and source-current output while leaving power-flow and state-estimation behavior unchanged; three review threads were addressed before the patch was merged → **MERGED**
- [Hyperledger Besu / besu #11128](https://github.com/besu-eth/besu/pull/11128) — ordinary `state-test --json` output omits only the final human summary so JSONL remains machine-readable, with other output modes, result semantics, and exit behavior preserved → **MERGED**
- [Anza / Solana Kit #1971](https://github.com/anza-xyz/kit/pull/1971) — single-field fixed-size struct codecs preserve literal `fixedSize` while multi-field behavior remains unchanged, with maintainer-requested typetest refinement → **MERGED**
- [Apple swift-openapi-generator #939](https://github.com/apple/swift-openapi-generator/pull/939) — duplicate generated schema names fail with a deterministic diagnostic instead of crashing during recursive-type boxing → **MERGED**
- [Sony nmos-cpp #520](https://github.com/sony/nmos-cpp/pull/520) — invalid Node interface port IDs fall back to the existing schema-valid null address; maintainer review requested repository-native regex validation and expanded malformed-input coverage before merge → **MERGED**
- [Gren core #135](https://github.com/gren-lang/core/pull/135) — exact integer parsing at the maximum-safe-number boundary → **MERGED**
- [FHIR / SUSHI #1635](https://github.com/FHIR/sushi/pull/1635) — multiline FSH strings ending in quote characters retain those content quotes before the final triple-quote delimiter instead of leaving a quote outside the token, with focused regression coverage → **MERGED**
- [Mercedes-Benz / odxtools #532](https://github.com/mercedes-benz/odxtools/pull/532) — length-prefixed diagnostic strings now calculate and encode/decode with the same configured character encoding; the Latin-1 `ä` case changes from `02 00 e4` / `\x00ä` to the correct `01 e4` / `ä` → **MERGED**. The maintainer merged the three-file fix and replied “thanks.”


## UPSTREAM IMPACT / MAINTAINER-ADOPTED RESOLUTION ×1

- [Universal Robots / Universal_Robots_ROS2_Driver #838](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/issues/838) — reproduced the startup hang on current `main`, scoped and implemented [PR #1951](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/pull/1951), and established the retry → SIGINT regression condition. The maintainer later chose an alternative signal-handling implementation in [PR #2006](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/pull/2006), then asked Shin to independently validate it. Shin confirmed at fixed HEAD `3d077c0a69c8406bfc6797c961e0321e6285a3cd` that `urscript_interface` exited 0 in 0.214 s and the dashboard PrimaryClient path exited 0 in 0.232 s after SIGINT, with no further retry; genuine startup failure still exited 1, while the same base continued retrying. PR #2006 was then **MERGED** and #838 **CLOSED**. This is tracked separately as upstream impact.

  Follow-up to that historical silent-welcome observation: [Client Library #588](https://github.com/UniversalRobots/Universal_Robots_Client_Library/pull/588) is now a separately counted direct merge. The combined Driver shutdown path still requires [Driver #2013](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/pull/2013); the library adoption alone does not establish resolution of that path. The earlier #2006 adoption remains excluded from the direct count.
