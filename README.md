# 张斌 · 红岩实验室 RedCrag（开源安全实测 & AI 代码隐形监理）

> 主力维护 **[红岩实验室 RedCrag (`rc` / `redcrag`) `v1.1.0`](https://github.com/joy7758/redcrag)**（Apache-2.0） · **[开源安全实测主页](https://joy7758.github.io/redcrag/)**。用同一套可复核工程尺，同时服务 GitHub 开源与 AI 工具的 4 维安全实测（`rc preflight` + [`PROTOCOL.md`](https://github.com/joy7758/redcrag/blob/main/PROTOCOL.md)）和团队交活 `Ed25519` 防伪验货单（`rc check / verify`）。

## 1. 立即体验开源工具与公开实测生态

| 工具 | 做什么 | 一行试跑 / 入口 |
| --- | --- | --- |
| **[红岩实验室 RedCrag `v1.1.0`](https://github.com/joy7758/redcrag)** | 纯 Go 1.25+ 零依赖：10 秒只读 4 维预检 `rc preflight` + 交活隐形监理 `rc check` + `Ed25519` 离线防伪验货单 + Skill 扫描器 `redcrag_skill_guard.py` + 4 案例演示靶场 | `go install github.com/joy7758/redcrag@v1.1.0` · [实测榜主页](https://joy7758.github.io/redcrag/)（`redcrag.cn` 备案解析待完成） |
| **[AI Delivery Auditor](https://github.com/joy7758/ai-delivery-auditor)** | 独立交付复核工具与合成案例 | 查看规范与合成复核示例 |
| **[Verifiable Agent Demo](https://github.com/joy7758/verifiable-agent-demo)** | 智能体执行回执最小公开验证原型 | 查看最小可复现路径 |

## 2. 公开学术发表与上游开源贡献（可独立核验）

- **Springer 期刊 *Journal of Imaging Informatics in Medicine*（2 篇已在线发表）**：
  - *A Minimal UDI-DICOM Mapping Profile...*（2026-05-27）· DOI [`10.1007/s10278-026-02019-6`](https://doi.org/10.1007/s10278-026-02019-6) · [验证器源码](https://github.com/joy7758/udi-dicom-evidence-validator)
  - *A Bounded Public DICOM Metadata Audit...*（2026-07-29）· DOI [`10.1007/s10278-026-02164-y`](https://doi.org/10.1007/s10278-026-02164-y) · [一致性套件](https://github.com/joy7758/udi-dicom-conformance-suite)
- **上游知名仓库已合并 PR**：
  - **Microsoft `agent-governance-toolkit`**：[#1319](https://github.com/microsoft/agent-governance-toolkit/pull/1319) · [#1370](https://github.com/microsoft/agent-governance-toolkit/pull/1370) · [#3419](https://github.com/microsoft/agent-governance-toolkit/pull/3419)
  - **AgentTrust `ca2a`**：[#76](https://github.com/agentrust-io/ca2a/pull/76) ｜ **LangChain 官方文档**：[#2991](https://github.com/langchain-ai/docs/pull/2991) · [#2992](https://github.com/langchain-ai/docs/pull/2992) · [#3130](https://github.com/langchain-ai/docs/pull/3130)
  - **INGV `mcp-fdsnws-event`**：后续在 [`6fa74bd`](https://github.com/INGV/mcp-fdsnws-event/commit/6fa74bddc6249b8b8280f8d4349d113730308bed) 署名采纳我们的 `(datacenter, EventID)` A/B 分类器设计

## 3. 工程边界与商业对接

- 所有开源工具仅校验真实执行产物与显式规格，绝不卖星、不设付费加急，公开实测严格绑定提交 SHA 与方案 A（全 4 项测完才亮星，缺项标灰 `Scoped Check`）。历史桌面原型「天将 `v1.2.1`」已冻结退场，开发侧能力现统一收敛至 **[红岩实验室 RedCrag](https://github.com/joy7758/redcrag)**。
- 团队定制 / 私有交付单试点联系：`admin@dcell.net` · X：[@RedCrag_ZB](https://x.com/RedCrag_ZB) · 实测主页：[https://joy7758.github.io/redcrag/](https://joy7758.github.io/redcrag/)
