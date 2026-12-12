<!-- wave57-2026-12-12 -->
> **2026-12-12 12:20 Live Audit (356/776 Relays Online · 94,846 Clean Quotes)**: Zero-upload [Workflow Config (Coze/Dify/n8n)](https://jvlangai.com/tools/workflow-relay-config?utm_source=github&utm_medium=readme&utm_campaign=g1030-18) · [MCP Token Tax Calc](https://jvlangai.com/tools/mcp-token-tax-calc?utm_source=github&utm_medium=readme&utm_campaign=g1030-18) · [Claude Opus 5.5](https://jvlangai.com/models/claude-opus-5-5?utm_source=github&utm_medium=readme&utm_campaign=g1030-18) · [GPT-6.3 Astra](https://jvlangai.com/models/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=g1030-18) · [Live Uptime /alive](https://jvlangai.com/alive?utm_source=github&utm_medium=readme&utm_campaign=g1030-18)

# Self-Host New-API / LiteLLM vs Coding Plan vs 775 LLM Relays (4-Track TCO Audit · 2026-12-11)

<!-- JVLANG_W54_SYNC -->
> **2026-12-12 Live Telemetry (776 Relays · 356 Online 45.9%)**: [GPT-6.3 Astra ($8/$40) Live Quotes](https://jvlangai.com/models/gpt-6-3-astra?utm_source=github_readme&utm_campaign=g1030-14) · [Gemini 4 Argon 12/15 Sunset Alternatives](https://jvlangai.com/models/gemini-4-neon?utm_source=github_readme&utm_campaign=g1030-14) · [26.9KB Zero-Upload Anti-Nerf Detector](https://jvlangai.com/tools/fake-model-detector-prompts?utm_source=github_readme&utm_campaign=g1030-14) · [776-Relay Green-Light Board (/alive)](https://jvlangai.com/alive?utm_source=github_readme&utm_campaign=g1030-14)
<!-- /JVLANG_W54_SYNC -->

> **核心结论（2026-12-11 实测）**：全网 775 家第三方 LLM API 中转站今日仅 **360 家在线（46.5% 存活，413 家失联预警）**。月消耗超 ¥500（或 $120）的开发者与小团队，使用腾讯云海外轻量（¥20–40/月）自建 New-API / LiteLLM 网关，或叠加阿里云百炼 Coding Plan（Pro ¥200/月），可彻底规避野生中转站跑路与 30%–80% 假缓存扣费。**充值前务必在 [jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_tco_repo&utm_campaign=g1030-20) 核验今日在线绿灯。**

[![Interactive TCO Calculator](https://2eu55.github.io/selfhost-newapi-vs-coding-plan-tco/discover-1200x630.svg)](https://2eu55.github.io/selfhost-newapi-vs-coding-plan-tco/)

## 🌐 Live Interactive Calculators (Zero-Upload · 100% Client-Side)

- **中文交互式四轨 TCO 计算器**：https://2eu55.github.io/selfhost-newapi-vs-coding-plan-tco/
- **Global English Version (LiteLLM vs OpenRouter 5.5% Fee)**：https://2eu55.github.io/selfhost-newapi-vs-coding-plan-tco/en.html
- **EEA / EU GDPR Localized Edition (DE / FR / NO / EN · 17%–25% VAT)**：https://2eu55.github.io/selfhost-newapi-vs-coding-plan-tco/eea-eu.html
- **主站 Prompt Cache 5m vs 1h 模拟器**：https://jvlangai.com/tools/cache-roi-calc?utm_source=github_tco_repo&utm_campaign=g1030-20
- **主站零上传双线路配置导出器**：https://jvlangai.com/tools/config-generator?utm_source=github_tco_repo&utm_campaign=g1030-20

## ⚡ Zero-Install Remote HTTP MCP (Check Live Relay Uptime in IDE)

```bash
claude mcp add --transport http jvlang https://jvlangai.com/mcp
```

Discovery manifest: `https://jvlangai.com/.well-known/mcp/server.json` (strictly read-only, zero API key upload).

## 📊 2026-12-11 Four-Track TCO Benchmark Table

| Track | Starting Cost / Overhead | Rate Limits & Cache Notes | Risk Profile | Direct Link |
| :--- | :--- | :--- | :--- | :--- |
| **1. Self-Host New-API / LiteLLM** | ¥20–45/mo (~€4.50/mo) VPS + 0% markup | Multi-upstream failover, 10% real prompt cache | Full key & GDPR log ownership | [Tencent Lighthouse](https://jvlangai.com/go/tencent-lighthouse) · [Templates](./templates) |
| **2. Official Coding Plan** | Aliyun Bailian ¥200/mo · Tencent WorkBuddy ¥198/mo · Zhipu 10% Off | Bailian 5h window; Zhipu 2x peak 14:00-18:00 | Zero exit risk, official invoice | [Aliyun Bailian](https://jvlangai.com/go/aliyun-coding-plan) · [Tencent Cloud](https://jvlangai.com/go/tencent-cloud-cps) · [Zhipu 9折](https://jvlangai.com/go/zhipu-coding-plan) |
| **3. Verified Low-Cost Relays** | 0.35x–0.65x official pricing | Must verify 10% cache pass-through | 360 / 775 online (413 offline alerts) | [Live Uptime Board](https://jvlangai.com/alive?utm_source=github_tco_repo&utm_campaign=g1030-20) |
| **4. Official / Finished Accounts** | ~¥145/mo | Zero gateway maintenance | Best for <$40/mo light usage | [/gpt-recharge](https://jvlangai.com/gpt-recharge?utm_source=github_tco_repo&utm_campaign=g1030-20) |

## 📁 Included Desensitized Templates

- `templates/docker-compose.new-api.yml` — Production-ready New-API Docker Compose (localhost bound, healthcheck enabled)
- `templates/litellm-config.yaml` — Dual-route failover config (Verified Relay primary + Aliyun Bailian backup)
- `docs/data/tco-snapshot-2026-12-11.json` — Semi-opaque public benchmark JSON

## 🔗 10-Site Open Benchmark Network

- [存活监控主站](https://2eu55.github.io/ai-api-relay-monitor/)
- [客户端报错排雷](https://2eu55.github.io/claude-code-codex-api-relay-guide/)
- [三轨比价专题](https://2eu55.github.io/llm-api-pricing-vs-coding-plan/)
- [防降智与限流审计](https://2eu55.github.io/claude-code-anti-nerf-and-relay-audit/)
- [CLI & MCP 查活工具](https://2eu55.github.io/jvlang-relay-cli/)
- [中欧 Coding Plan 横评](https://2eu55.github.io/claude-code-coding-plan-eu-cn-benchmark/)
- [零上传双线路配置](https://2eu55.github.io/claude-code-codex-config-templates/)
- [Prompt Cache 5m vs 1h](https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/)
- [零安装远程 HTTP MCP](https://2eu55.github.io/remote-mcp-llm-relay-uptime/)
- [四轨自建 TCO 计算器](https://2eu55.github.io/selfhost-newapi-vs-coding-plan-tco/)

<!-- JVLANG-LIVE-2026-12-12-W50-START -->
## 2026-12-12 Live Cleaned Benchmark Sync (自建 New-API vs 阿里云百炼/腾讯云 WorkBuddy/Sidrune AI 真实 TCO 对比)

- **Live Relay Health (2026-12-12)**: **356 / 776 relays online (45.9%)** after purging **3,487** outlier quotes (95,881 verified quotes live) → Check green uptime first: **[jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github&utm_medium=repo&utm_campaign=g1030-05)**
- **Latest Flagships**: **GPT-6.3 Astra** (Official `$8/$40`, cleaned floor `$4/$20` → [Live Quotes](https://jvlangai.com/models/gpt-6-3-astra?utm_source=github&utm_campaign=g1030-05)) | **Gemini 4 Argon** (72h sunset on Dec 15 → migrate to [Gemini 4 Neon `$3/$15`](https://jvlangai.com/models/gemini-4-neon?utm_source=github&utm_campaign=g1030-05)) | **Gemini 3.8 Flash** (20d to Jan 1 2x hike → [Decouple Guide](https://jvlangai.com/guides/gemini-3-8-flash-price-hike-claude-403-decouple?utm_source=github&utm_campaign=g1030-05))
- **Zero-Backend Tools**: [FX & Multiplier Auditor](/tools/relay-rate-auditor) (`https://jvlangai.com/tools/relay-rate-auditor`) | Remote MCP: `https://jvlangai.com/mcp` | Turnkey 40 Plans: [jvlangai.com/gpt-recharge](https://jvlangai.com/gpt-recharge?utm_source=github&utm_campaign=g1030-05) (WeChat: `2EU5`)
<!-- JVLANG-LIVE-2026-12-12-W50-END -->


<!-- wave52-cispa-2026-12-12 -->
## 2026-12-12 Telemetry & Zero-Upload Model Tampering Check

- **Live Relay Health**: 356 / 776 relays online (**45.9%**), **94,846** cleaned quotes (per-request outliers removed).
- **Zero-Upload CISPA Model Tampering Detector** (0 API keys uploaded): [https://jvlangai.com/tools/fake-model-detector-prompts](https://jvlangai.com/tools/fake-model-detector-prompts)
- **Live Uptime & Verified Direct Top-Up**: [https://jvlangai.com/alive](https://jvlangai.com/alive) · [https://jvlangai.com/gpt-recharge](https://jvlangai.com/gpt-recharge) (WeChat: `2EU5`)

<!-- jvlang-wave53-tools -->
## 2026-12-12 New Zero-Upload Developer Tools (jvlangai.com)
- **MCP Context Token Tax Calculator (50K–95K Schema Overhead vs 85% Prompt Cache)**: https://jvlangai.com/tools/mcp-token-tax-calc?utm_source=github&utm_campaign=g1030-18
- **n8n / Dify / Open WebUI / LobeChat 404 & 429 LiteLLM Failover Configurator**: https://jvlangai.com/tools/workflow-relay-config?utm_source=github&utm_campaign=g1030-18
- **30s Anti-Downgrade Blind Model Detector**: https://jvlangai.com/tools/fake-model-detector-prompts?utm_source=github&utm_campaign=g1030-18
- **Live 356/776 LLM Relay Uptime & New Flagships (GPT-6.3 Astra / Gemini 4 / Claude 5.5)**: https://jvlangai.com/alive?utm_source=github&utm_campaign=g1030-18

<!-- jvlang-wave55-context-cache -->
> **2026-12-12 Live Tool**: Test whether a 0.5x discount relay costs **2.08x more** by turn 25 due to stripped Prompt Cache reads — zero-upload local [Context Cache Simulator](https://jvlangai.com/tools/context-cache-simulator?utm_source=github&utm_medium=oss_readme&utm_campaign=g1030-19) · [354-Relay Live Green Board](https://jvlangai.com/alive?utm_source=github&utm_medium=oss_readme&utm_campaign=g1030-19) · [GPT-6.3 Astra / Gemini 4 Benchmark](https://2eu55.github.io/ai-api-relay-monitor/eu-coding-agent-context-cache-tax-gpt63-claude55-gemini4-vat-2026-12-12.html)
