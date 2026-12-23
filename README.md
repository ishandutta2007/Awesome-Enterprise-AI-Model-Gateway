<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise AI Model Gateway Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/AI%20Gateway-Enterprise%20LLM%20Routing-0ea5e9?style=flat-square" alt="Enterprise AI Gateway"/>
  <img src="https://img.shields.io/badge/Open--Source-%26%20SaaS-10b981?style=flat-square" alt="Open Source and SaaS"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise AI Model Gateway

> 🌟 **Top Enterprise AI Model Gateways, LLM Routers & Multi-Model AI Proxies (Open-Source & SaaS)** — Star if you find this helpful! 🌟

An **Enterprise AI Model Gateway** (also known as an **LLM Gateway**, **AI Proxy**, or **Multi-Model Router**) sits between your applications and foundation model providers (OpenAI, Anthropic, Google Gemini, AWS Bedrock, Azure OpenAI, and self-hosted open-weights models) to provide unified APIs, semantic caching, token rate limiting, automatic fallbacks, guardrails, observability, and cost governance.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source AI Model Gateways](#-open-source-ai-model-gateways)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The standalone **AI Gateway** market is estimated at **$0.88B – $2.4B** (2025–2026) and is projected to reach **$11B – $15B+** by the mid-2030s (~20%–29% CAGR), while the broader **LLMOps** ecosystem sits at **$4.4B – $8.0B** in 2026. The sector is currently **moderately fragmented**: hyperscalers and enterprise data platforms (Palantir, Databricks, Cloudflare) bundle gateway capabilities into broader suites, while specialized startups (OpenRouter, Portkey, Helicone) and open-source proxies (LiteLLM, Kong, One API) compete on developer experience, zero-markup routing, and multi-cloud neutrality rather than a single winner-take-all monopoly.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Valuation / Market Cap (Descending).*

| Platform | Description | Starting Paid Price | Free Tier / Trial Limits | Company Valuation / Scale |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir AI (AIP)](https://www.palantir.com/platforms/aip/)** | Enterprise AI operating layer connecting LLMs to organizational data via Ontology with governance and model routing. | Custom enterprise contracts (consumption-based compute-seconds/replicas). | **Free AIP Developer Tier:** Capacity-capped sandbox for individual developers/learners; restricted compute and scale. | **~$485B – $490B** Market Cap (NYSE: PLTR) |
| **[Databricks Mosaic AI Gateway](https://www.databricks.com/product/mosaic-ai)** | Unified governance, rate limiting, and payload logging for external and internal LLMs within Databricks. | **$0.10/GB** for Usage Tracking & Inference Tables; compute from **$0.07/DBU**. | **14-day free trial** (~$400 in cloud/platform trial credits). | **$190B** Valuation ($7B+ revenue run-rate) |
| **[Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)** | Edge-based AI proxy offering caching, rate limiting, analytics, and unified billing across providers. | **$5/month** (Workers Paid base; 0% token markup, 5% fee on Unified Billing credits). | **Free forever:** 100,000 logs/month, up to 10 gateways, 25 MB max cacheable request. | **~$120B – $140B** Market Cap (NYSE: NET) |
| **[OpenRouter](https://openrouter.ai/)** | Unified API gateway aggregating hundreds of LLMs with automatic fallbacks and zero token markup. | **5.5% platform fee** on credit purchases ($0.80 min); 0% token markup. | **Free forever (`:free` models):** 20 req/min, 50 req/day (1,000 req/day after $10 lifetime top-up). | **$7B+** Acquisition Valuation by Stripe ($140M–$160M ARR) |
| **[Kong AI Gateway (Konnect)](https://konghq.com/products/kong-ai-gateway)** | Enterprise API & AI gateway with semantic caching, token rate limiting, and multi-LLM routing. | **$25/month** (Konnect Plus Serverless control plane) + **$100/mo** per unique LLM model proxied. | **30-day free trial** (full enterprise features); Konnect Plus includes 1M API requests/month. | **$2B** Valuation ($100M+ ARR) |
| **[Martian](https://withmartian.com/)** | Dynamic LLM router matching prompts to optimal models via OpenAI-compatible endpoints. | Credit/usage-based gateway routing (pay-per-token/request). | **Free trial credits** upon signup for developer testing. | **~$1.3B** Est. Valuation ($32M funding) |
| **[Portkey](https://portkey.ai/)** | Full-stack LLMOps & AI gateway with fallbacks, guardrails, semantic caching, and observability. | **$49/month** (Production tier, includes 100,000 recorded logs/mo; ~$9 per extra 100k). | **Free forever (Developer tier):** 10,000 recorded logs/month, 3-day log retention. | **~$140M** Acquisition Valuation by Palo Alto Networks (~$5M est. ARR) |
| **[Helicone](https://www.helicone.ai/)** | LLM observability and AI gateway platform with request logging, caching, and cost tracking. | **$79/month** (Pro plan, unlimited seats, 1-month retention) + usage. | **Free forever (Hobby tier):** 10,000 requests/month, 1 GB storage, 7-day retention, 1 seat. | **~$25M** Seed Valuation (acquired by Mintlify; ~$1M est. ARR) |
| **[Unify AI](https://unify.ai/)** | Intelligent LLM router and API proxy benchmarking and routing across 100+ model endpoints. | Usage/token-based routing markup. | **Free developer tier** for testing multi-model routing endpoints. | Early-stage private (undisclosed) |

---

## 🔓 Open-Source AI Model Gateways

*Sorted by GitHub_Stars (Descending).*

| Project | GitHub_Stars | Language / Stack | Key Features | License |
| :--- | :---: | :--- | :--- | :--- |
| **[LiteLLM Proxy](https://github.com/BerriAI/litellm)** | [![Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers) | Python | Unified OpenAI-compatible proxy for 100+ LLMs, spend tracking, virtual keys, load balancing, and fallbacks. | MIT |
| **[Kong Gateway (OSS)](https://github.com/Kong/kong)** | [![Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) | Lua / Go | High-performance API gateway with open-source AI proxy, AI prompt decorator, and rate-limiting plugins. | Apache-2.0 |
| **[One API / New API](https://github.com/songquanpeng/one-api)** | [![Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers) | Go | OpenAI-compatible multi-model gateway with token management, user quotas, and channel load balancing. | MIT |
| **[Portkey AI Gateway (OSS)](https://github.com/Portkey-AI/gateway)** | [![Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers) | TypeScript / Node.js | Lightweight, blazing-fast AI gateway supporting 250+ LLMs, automatic retries, fallbacks, and guardrails. | MIT |
| **[TensorZero](https://github.com/tensorzero/tensorzero)** | [![Stars](https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white)](https://github.com/tensorzero/tensorzero/stargazers) | Rust | High-throughput LLM gateway, observability, optimization, and experimentation framework. | Apache-2.0 |
| **[Bifrost](https://github.com/maximhq/bifrost)** | [![Stars](https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white)](https://github.com/maximhq/bifrost/stargazers) | Go | Ultra-low-latency open-source AI gateway with automatic failover, load balancing, and MCP support. | Apache-2.0 |
| **[Helicone (OSS)](https://github.com/Helicone/helicone)** | [![Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers) | TypeScript / Next.js | Self-hostable LLM observability, proxy gateway, caching, and prompt management. | Apache-2.0 |
| **[RouteLLM](https://github.com/lm-sys/RouteLLM)** | [![Stars](https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white)](https://github.com/lm-sys/RouteLLM/stargazers) | Python | Framework for serving and evaluating cost-effective LLM routers (by LMSYS). | Apache-2.0 |
| **[kgateway](https://github.com/kgateway-dev/kgateway)** | [![Stars](https://img.shields.io/github/stars/kgateway-dev/kgateway?style=social&color=white)](https://github.com/kgateway-dev/kgateway/stargazers) | Go | Kubernetes-native API & AI gateway built on Envoy with LLM routing and token rate limiting. | Apache-2.0 |
| **[Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway)** | [![Stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers) | Go | Open-source AI gateway built on Envoy Proxy and Kubernetes Gateway API for LLM traffic management. | Apache-2.0 |
| **[BricksLLM](https://github.com/bricks-cloud/BricksLLM)** | [![Stars](https://img.shields.io/github/stars/bricks-cloud/BricksLLM?style=social&color=white)](https://github.com/bricks-cloud/BricksLLM/stargazers) | Go | Enterprise-grade cloud-native AI gateway with rate limiting, cost control, and PII masking. | MIT |
| **[ai-panel](https://github.com/ai-dashboad/ai-panel)** | [![Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers) | Go / React | MIT-licensed self-hosted AI API gateway with OpenAI and Anthropic compatibility and cross-protocol conversion, multi-upstream key pools with automatic failover, RPM/TPM rate limits, and prepaid usage billing. | MIT |

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-AI-Model-Gateway&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-AI-Model-Gateway&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Enterprise AI Model Gateway**! 🙏

If you found this repository helpful, please consider:
- ⭐ **Starring** the repository to show your support
- 🍴 **Forking** and contributing new open-source AI gateways or updates
- 📢 **Sharing** it with your team and the developer community

You can also support my work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕💖.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-AI-Model-Gateway&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-AI-Model-Gateway_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-AI-Model-Gateway_growth.svg">
  </picture>
</a>
