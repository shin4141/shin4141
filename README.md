# Shin · AI agent safety

I’m an independent researcher and developer in Japan. I build tools that check what an AI agent is about to do. I also fix software that reports success before the requested change takes effect.

**[Orchard Hook](https://github.com/shin4141/orchard-agent-guardian/blob/main/hook/README.md)** checks a Codex shell command or file edit against the user’s request just before it runs.

**Time Machine for CEOs** helps you check whether a decision can wait until your next meeting. It’s [listed in the Claude Connectors Directory](https://claude.ai/directory/connectors/decision-window) as a Community connector. Access is by invitation. OpenAI approved v0.1.7 of the ChatGPT plugin for publication. Version 0.1.8 is in review.

## Upstream repairs

<a id="organization-proof-wall"></a><a id="merged-upstream"></a><a id="proof-wall"></a><a id="selected-upstream-repairs"></a>
<p><a href="MERGE_PORTFOLIO.md"><picture><source media="(max-width: 600px)" srcset="https://github.com/shin4141/shin4141/raw/7101b9a0a694d12f0899495f7c0a6902870647ae/assets/hero-mobile.svg"><img src="https://github.com/shin4141/shin4141/raw/7101b9a0a694d12f0899495f7c0a6902870647ae/assets/hero.svg" alt="48 merged pull requests across 42 public upstream repositories. View the repair portfolio." width="840"></picture></a></p>

- [Microsoft Power Platform](https://github.com/microsoft/terraform-provider-power-platform/pull/1254) now checks that a setting actually changed before reporting success after an HTTP 409.
- [BTCPay Server](https://github.com/btcpayserver/btcpayserver/pull/7679) now keeps the Lightning payment hash when a payout lookup returns no result, so the payout can be checked again.

<a id="openssl-adoption-beyond-a-direct-pr-merge"></a>OpenSSL maintainers separately [integrated my fix for recursive initialization](https://github.com/openssl/openssl/commit/aeeca5a9e07166183fe323f336c9177a9b524c78). Including that fix brings the total to [49 accepted repairs across 43 repositories](MERGE_PORTFOLIO.md).

<a id="critical-repair-consulting"></a>

## Paid investigations and repairs

[Email an issue link or a minimal reproduction](mailto:siriusa.paper@gmail.com). Please omit credentials, confidential logs, and customer data. I work remotely and confirm availability case by case. Before starting, we verify the requester’s identity and authority and agree on scope, timing, payment, and responsibility.

[Decision-OS research](https://github.com/shin4141/decision-os-paper) · [V13 LoopKit](https://github.com/shin4141/decision-os-v13-loopkit) · [Sensitive Data Egress Gate](https://shin4141.github.io/sensitive-data-egress-gate/)
