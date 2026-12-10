# Shin · AI agent safety

I’m an independent researcher and developer in Japan. I build tools that check what an AI agent is about to do. I also fix software that reports success before the requested change takes effect.

**[Orchard Hook](https://github.com/shin4141/orchard-agent-guardian/blob/main/hook/README.md)** checks a Codex shell command or file edit against the user’s request just before it runs.

- **Time Machine for CEOs** helps people check whether a decision can wait until their next meeting. Available as a [Claude connector](https://claude.ai/directory/connectors/decision-window) and a [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6a99101ae9688191b5e6670488bcd6c9). [Watch the 30-second film](https://impact-weighted-trajectory-o67.vercel.app/#film). Access is by invitation.

## Upstream repairs

<a id="organization-proof-wall"></a><a id="merged-upstream"></a><a id="proof-wall"></a><a id="selected-upstream-repairs"></a>
<p><a href="MERGE_PORTFOLIO.md"><picture><source media="(max-width: 600px)" srcset="https://github.com/shin4141/shin4141/raw/7101b9a0a694d12f0899495f7c0a6902870647ae/assets/hero-mobile.svg"><img src="https://github.com/shin4141/shin4141/raw/7101b9a0a694d12f0899495f7c0a6902870647ae/assets/hero.svg" alt="48 merged pull requests across 42 public upstream repositories. View the repair portfolio." width="840"></picture></a></p>

<p>
<a href="https://github.com/apple/swift-openapi-generator/pull/939"><img src="./assets/org-apple.svg" width="134" alt="Apple — Swift OpenAPI Generator. MERGED PR #939 in apple/swift-openapi-generator."></a>
<a href="https://github.com/microsoft/terraform-provider-power-platform/pull/1254"><img src="./assets/org-microsoft.svg" width="134" alt="Microsoft — Power Platform provider. MERGED PR #1254 in microsoft/terraform-provider-power-platform."></a>
<a href="https://github.com/btcpayserver/btcpayserver/pull/7679"><img src="./assets/org-btcpay.svg" width="134" alt="BTCPay Server — Lightning payout proof. MERGED PR #7679 in btcpayserver/btcpayserver."></a>
<a href="https://github.com/NVIDIA/gpu-operator/pull/3028"><img src="./assets/org-nvidia.svg" width="134" alt="NVIDIA — GPU Operator. MERGED PR #3028 in NVIDIA/gpu-operator."></a>
<a href="https://github.com/aws/aws-durable-execution-sdk-js/pull/982"><img src="./assets/org-aws.svg" width="134" alt="Amazon Web Services (AWS) — AWS Durable Execution SDK for JavaScript. MERGED PR #982 in aws/aws-durable-execution-sdk-js."></a>
<a href="https://github.com/esa/pagmo2/pull/634"><img src="./assets/org-esa.svg" width="134" alt="European Space Agency (ESA) — pagmo2 scientific optimization. MERGED PR #634 in esa/pagmo2."></a>
<a href="https://github.com/toyota-connected/emb_cli/pull/240"><img src="./assets/org-toyota.svg" width="134" alt="Toyota Connected — emb_cli embedded Linux tooling. MERGED PR #240 in toyota-connected/emb_cli."></a>
<a href="https://github.com/sony/nmos-cpp/pull/520"><img src="./assets/org-sony.svg" width="134" alt="Sony — nmos-cpp media networking. MERGED PR #520 in sony/nmos-cpp."></a>
<a href="https://github.com/mercedes-benz/odxtools/pull/532"><img src="./assets/org-mercedes.svg" width="134" alt="Mercedes-Benz — odxtools automotive diagnostics. MERGED PR #532 in mercedes-benz/odxtools."></a>
<a href="https://github.com/besu-eth/besu/pull/11128"><img src="./assets/org-besu.svg" width="134" alt="Ethereum ecosystem — Besu Ethereum client. MERGED PR #11128 in besu-eth/besu."></a>
<a href="https://github.com/usnistgov/macos_security/pull/775"><img src="./assets/org-nist.svg" width="134" alt="NIST — macOS Security Compliance Project. MERGED PR #775 in usnistgov/macos_security."></a>
<a href="https://github.com/anza-xyz/kit/pull/1971"><img src="./assets/org-anza.svg" width="134" alt="Solana ecosystem — Solana Kit SDK by Anza. MERGED PR #1971 in anza-xyz/kit."></a>
<a href="https://github.com/faker-js/faker/pull/4145"><img src="./assets/org-faker.svg" width="134" alt="Faker — faker-js. MERGED PR #4145 in faker-js/faker."></a>
<a href="https://github.com/vercel/workflow/pull/3575"><img src="./assets/org-vercel.svg" width="134" alt="Vercel — Workflow SDK. MERGED PR #3575 in vercel/workflow."></a>
<a href="https://github.com/Adyen/adyen-node-api-library/pull/1760"><img src="./assets/org-adyen.svg" width="134" alt="Adyen — Node.js payments API library. MERGED PR #1760 in Adyen/adyen-node-api-library."></a>
<a href="https://github.com/kakao/actionbase/pull/506"><img src="./assets/org-kakao.svg" width="134" alt="Kakao — actionbase interaction database. MERGED PR #506 in kakao/actionbase."></a>
<a href="https://github.com/rundeck/rundeck/pull/10488"><img src="./assets/org-rundeck.svg" width="134" alt="PagerDuty — Rundeck runbook automation. MERGED PR #10488 in rundeck/rundeck."></a>
<a href="https://github.com/UniversalRobots/Universal_Robots_Client_Library/pull/588"><img src="./assets/org-universal-robots.svg" width="134" alt="Universal Robots — Universal Robots Client Library. MERGED PR #588 in UniversalRobots/Universal_Robots_Client_Library."></a>
</p>

- [Microsoft Power Platform](https://github.com/microsoft/terraform-provider-power-platform/pull/1254) now checks that a setting actually changed before reporting success after an HTTP 409.
- [BTCPay Server](https://github.com/btcpayserver/btcpayserver/pull/7679) now keeps the Lightning payment hash when a payout lookup returns no result, so the payout can be checked again.

<a id="openssl-adoption-beyond-a-direct-pr-merge"></a>
<p><a href="https://github.com/openssl/openssl/commit/aeeca5a9e07166183fe323f336c9177a9b524c78"><img src="./assets/org-openssl-adopted.svg" width="144" alt="OpenSSL — MAINTAINER INTEGRATED; commit aeeca5a. Counted as one accepted upstream repair, separate from the 48 GitHub-recorded merged PRs."></a></p>

OpenSSL maintainers separately [integrated my fix for recursive initialization](https://github.com/openssl/openssl/commit/aeeca5a9e07166183fe323f336c9177a9b524c78). Including that fix brings the total to [49 accepted repairs across 43 repositories](MERGE_PORTFOLIO.md).

<a id="critical-repair-consulting"></a>

## Paid investigations and repairs

[Email an issue link or a minimal reproduction](mailto:siriusa.paper@gmail.com). Please omit credentials, confidential logs, and customer data. I work remotely and confirm availability case by case. Before starting, we verify the requester’s identity and authority and agree on scope, timing, payment, and responsibility.

[Decision-OS research](https://github.com/shin4141/decision-os-paper) · [V13 LoopKit](https://github.com/shin4141/decision-os-v13-loopkit) · [Sensitive Data Egress Gate](https://shin4141.github.io/sensitive-data-egress-gate/)
