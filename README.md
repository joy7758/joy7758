# 张斌｜为自主 AI 系统构建可信基础设施

我是一名研究工程师，正在构建可核验的 AI 智能体基础设施与 **红岩 RedCrag（`rc`）** 本地隐形代码监理。商业团队控制面与私有引擎保持受控，只把**立即可用的开源工具**与**可核验的公开案例**摆在明面——方便你在 **3 秒内分清：现在能用什么、哪些只能看、下一步点哪里**（`dcell.net` 为研究与架构档案总入口；`redcrag.cn` 独立官网正在办理 ICP 备案，当前开源主仓位于 **[`joy7758/redcrag`](https://github.com/joy7758/redcrag)**）。

## 一眼看清：现在能用什么 / 哪些只能看 / 哪些需授权

### 1. 🟢 现在就能在本机用（直接下载或命令行运行）

| 项目 / 工具 | 它帮你解决什么问题 | 下一步点这里 |
| --- | --- | --- |
| **红岩 RedCrag (`rc` / `redcrag` · `v0.1.0` · Apache-2.0)** | 纯 Go 1.22+ 零依赖单文件程序（`< 10 MB`）。写代码时彻底隐身不弹窗，只在 `git commit` / PR 交活瞬间执行 `< 20 ms` 硬门禁（防偷改测试、防加跳过、防逃检、防删必留字段、分块扫描密钥）、剥离可疑环境变量重跑测试、强制异构 AI 交叉对账（`can_self_approve = false`），并签发浏览器双击可离线验真的 `Ed25519` 单文件 HTML 验货单；仓内附 4 组 AI 暗改复现靶场 `repro_lab/run_4_sabotage_cases.py` | **[开源主仓与三端安装](https://github.com/joy7758/redcrag)** · `redcrag.cn`（备案中） |
| **开源安全体检脚本 (`redcrag_skill_guard.py` / `tianjiang-skill-guard` · Apache-2.0)** | 纯本机离线扫描 AI 编程技能插件（`SKILL.md`）与 MCP 配置，拦截隐形商业带货、远端指令投毒、零宽字符、动态 `exec` 与危险引导（`RC-01..RC-09` 规则，纯 Python 3.9+ 标准库零依赖，已并入 `redcrag/guard/`） | **[脚本目录 (`joy7758/redcrag`)](https://github.com/joy7758/redcrag/tree/main/guard)** · **[独立历史脚本仓 (`v1.5.0`)](https://github.com/joy7758/tianjiang-skill-guard)** |
| **TITMAS 本地回执校验工具** (MCP Server / Action) | 在本机或 CI 里独立校验智能体执行回执的完整性与边界 | **[运行本地校验器 MCP](https://github.com/joy7758/agent-receipt-validator-mcp)** · [GitHub Action](https://github.com/joy7758/verify-agent-receipt-action) |

### 2. 📖 目前只能看（说明文档、合成案例、历史原型与档案馆，非现行活跃桌面版）

| 入口 | 真实状态说明（不误导） | 下一步点这里 |
| --- | --- | --- |
| **天将桌面客户端 (`v1.2.1` 历史原型)** | 早期面向 macOS / Windows / Linux 的桌面端原型（已于 2026 年 11 月 28 日冻结桌面 GUI 路线，不再为桌面窗口新增功能）；开发侧能力已收敛演进为无窗口的开源命令行监理 **[红岩 RedCrag (`rc`)](https://github.com/joy7758/redcrag)** | **[查看历史发版档案](https://github.com/joy7758/tianjiang/releases/tag/v1.2.1)** · [历史隐私与说明](https://dcell.net/tianjiang/privacy.html) |
| **AI 开发交付审计官** | 提供说明文档与合成交付复核案例（非在线托管 SaaS，仅供查阅文档与案例） | **[查看案例与文档](https://github.com/joy7758/ai-delivery-auditor)** |
| **Verifiable Agent Demo** | 最小公开执行证据路径演示（实验支持原型，完整路径依赖私有核心） | **[查看演示说明](https://github.com/joy7758/verifiable-agent-demo)** |
| **Digital Biosphere Architecture** | 早期架构探索的**只读历史档案**（已归档，不再作为现行规范总入口） | **[仅作历史参考](https://github.com/joy7758/digital-biosphere-architecture)** |

### 3. 🔒 核心私有 · 按项目授权 / 上架筹备中

- **TITMAS 商业智能体基础设施**：提供智能体行动检查、执行回执校验和交付复核所需的规范与工具。**核心保持私有**，受控评估按项目授权（联络 `admin@dcell.net`）→ **[查看 DCell 介绍卡片](https://dcell.net/#project-titmas)** · **[机器公开索引 `titmas-public-index.json`](https://dcell.net/titmas-public-index.json)**
- **春抚（旅行机位地图 App）**：iOS & Android 应用商店上架筹备中，当前暂不提供安装包下载 → **[查看产品说明与隐私合规](https://dcell.net/chunfu/)**

## 当前研究主线：DCELL（数字细胞）

我正在围绕一个问题展开研究：

> 一个自主 AI 系统，怎样才能拥有清晰的身份，持续留下可验证的证据，保留有用的经验，并在边界明确的前提下逐步演化？

DCELL 目前仍处于**研究方向**（`RESEARCH_DIRECTION`）阶段，不是已经完成的平台。完整的自主适应、跨代经验继承，以及多个系统协作后的能力增长，目前都还没有得到充分验证。

## 目前最有代表性的公开工作

### [Verifiable Agent Demo](https://github.com/joy7758/verifiable-agent-demo)

这是一个有明确边界的公开示例，用来观察一次智能体执行，并生成可以查看和复核的执行证据。

- **目前进展：** 最小公开路径已有实验支持（`EXPERIMENTALLY_SUPPORTED`）；更完整的路径仍是原型（`PROTOTYPE`）。
- **已有证据：** 在 2026 年 8 月 8 日的审计中，最小路径成功运行；当时对应版本的公开构建和验证检查也可以查看。
- **还不能说明：** 完整版和企业版路径依赖私有扩展，无法只凭公开仓库独立复现。

## 精选论文

这里仅列状态清楚、可以通过 DOI 公开核验的成果。

### 论文一：已在线发表

**[A Minimal UDI-DICOM Mapping Profile and Validation Artifact for Medical-Device Imaging Workflows](https://doi.org/10.1007/s10278-026-02019-6)**

- **期刊：** *Journal of Imaging Informatics in Medicine*
- **状态：** 已在线发表（`ONLINE_PUBLISHED`）。
- **在线发表日期：** 2026 年 5 月 27 日。
- **DOI：** [`10.1007/s10278-026-02019-6`](https://doi.org/10.1007/s10278-026-02019-6)
- **公开阅读：** [Springer Nature SharedIt 只读全文](https://rdcu.be/fk6Qd)
- **研究内容：** 提出一个最小 UDI-DICOM 映射框架和可复现验证材料，用于检查医疗设备身份与影像元数据之间的证据关系。
- **边界：** 研究使用的是有边界的合成场景和验证材料，不代表临床验证、监管批准或医院部署。

### 论文二：已在线发表

**[A Bounded Public DICOM Metadata Audit for UDI-DICOM Evidence Readiness in Medical Imaging Workflows](https://doi.org/10.1007/s10278-026-02164-y)**

- **期刊：** *Journal of Imaging Informatics in Medicine*
- **状态：** 已在线发表（`ONLINE_PUBLISHED`）。
- **DOI：** [`10.1007/s10278-026-02164-y`](https://doi.org/10.1007/s10278-026-02164-y)
- **在线发表日期：** 2026 年 7 月 29 日。
- **研究内容：** 对有限范围的公开 DICOM 元数据进行证据就绪度审计，并使用正向对照和可复现材料解释观察结果。
- **边界：** 样本结果不能代表所有公开 DICOM 数据，也不构成临床验证、监管批准或真实医院部署证据。

相关公开参考实现：[UDI-DICOM Evidence Validator](https://github.com/joy7758/udi-dicom-evidence-validator)。它是研究方向的验证工具，不是医疗诊断、临床安全或监管认证系统。

## 已合并的外部开源贡献

下面只列已经由外部仓库确认合并的代表性 PR。PR 被合并，说明这项具体贡献进入了对方仓库；不等于对方正式采用了我的全部项目或研究框架。

### Microsoft Agent Governance Toolkit

- [#1319：增加外部操作责任证据映射说明](https://github.com/microsoft/agent-governance-toolkit/pull/1319)
  把 AGT 运行证据与外部责任证据档案之间的关系说明清楚；已于
  2026 年 4 月 22 日合并。
- [#1370：增加 AuditEntry 责任证据导出示例](https://github.com/microsoft/agent-governance-toolkit/pull/1370)
  基于真实 `AuditService / AuditEntry` 输出给出最小、稳定的外部导出示例；
  已于 2026 年 4 月 24 日合并。
- [#3419：增加外部评估器交接示例](https://github.com/microsoft/agent-governance-toolkit/pull/3419)
  把 `DecisionBOM` 观察结果转换为确定性的外部评估请求；交接保持只读，
  不授予执行权限，也不把评估结果直接变成治理决定；已于 2026 年 9 月 13 日合并。

### AgentTrust ca2a

- [#76：补充无效委托签名的一致性测试](https://github.com/agentrust-io/ca2a/pull/76)
  增加 `ACTION-008` 必须级测试，确保无效签名先被判定为来源证据无效；
  已于 2026 年 8 月 3 日合并。

### LangChain 文档生态

- [#2991：加入 langchain-pop 中间件集成](https://github.com/langchain-ai/docs/pull/2991)
- [#2992：加入 langchain-aro 执行完整性材料](https://github.com/langchain-ai/docs/pull/2992)
- [#3130：加入 Agent Evidence 集成入口](https://github.com/langchain-ai/docs/pull/3130)

三项外部集成文档已于 2026 年 8 月 5 日至 6 日合并，让相关工具可以从
LangChain 官方文档中被发现和使用。

## 上游后续采纳的贡献

### INGV：跨数据中心事件身份连续性

[PR #1](https://github.com/INGV/mcp-fdsnws-event/pull/1) 提出跨数据中心
`(datacenter, EventID)` 身份连续性 A/B 验证思路和结果分类器设计。
原 PR 面向 1.x API，已于 2026 年 9 月 23 日关闭，**未合并**。
维护者在 [Issue #2](https://github.com/INGV/mcp-fdsnws-event/issues/2) 延续该工作，
并在 [2.x 适配提交 `6fa74bd`](https://github.com/INGV/mcp-fdsnws-event/commit/6fa74bddc6249b8b8280f8d4349d113730308bed)
中明确署名引用我们的思路和分类器设计；该提交已进入 `develop`。

维护者报告的两个模型、160 次尝试未显示新增身份绑定句带来可测改善，
因此没有修改生产工具描述。这证明有边界的研究思路与测试设计被后续采纳，
不代表原 PR 已合并、模型可靠性获得改善或整套框架被采用。

## 我怎样区分项目成熟度

为了避免把“做出来了”“跑过一次”和“已经成熟”混在一起，我会明确区分下面几种状态。

### 已实现（`IMPLEMENTED`）

- [红岩 RedCrag (`rc` / `redcrag` · `v0.1.0`)](https://github.com/joy7758/redcrag) 中经过 Go 单元测试与离线 Node.js 验证的提交门禁检查、`clean_subprocess_env` 测试重跑、以及浏览器零依赖离线 RFC 8032 `Ed25519`《AI 代码验货单》签发与验真能力（团队托管云端公证与即时通讯审批卡片目前仍为私有试点方案，未作为公共 SaaS 开放）。
- [Persona Object Protocol](https://github.com/joy7758/persona-object-protocol)
  中经过测试、带版本的身份与人格对象能力。

这里的“已实现”，只指代码、测试或 CI 能直接支持的那一小块技术能力，不代表整个系统已经完成。

### 已有实验支持（`EXPERIMENTALLY_SUPPORTED`）

- `verifiable-agent-demo` 的最小公开执行证据路径。

这表示有限范围的实验支持了有限范围的结论，不等于已经适用于所有场景，也不等于可以直接投入生产。

### 原型（`PROTOTYPE`）

- `verifiable-agent-demo` 更完整的公开与私有整合路径。
- **天将桌面原型（Tianjiang `v1.2.1` · 已冻结归档）**：早期面向 macOS、Windows 与 Linux 的桌面端原型；其桌面窗口路线已于 2026 年 11 月 28 日冻结归档，开发侧代码监理能力现由无窗口开源 CLI [`红岩 RedCrag`](https://github.com/joy7758/redcrag) 承接。
- [TEK](https://github.com/joy7758/tek-system)：用于压力测试和候选修改评估的早期原型。

TITMAS 不直接作为任何开源仓库的中央强控运行态；团队私有控制面与公开侧开源监理「红岩 RedCrag」围绕可验证边界演进，开源 CLI 始终可脱离商业托管在本机独立运行。目前的公开 Demo 也没有证明完整的数字细胞生命周期已经建立。

### 研究方向（`RESEARCH_DIRECTION`）

- **DCELL：** 研究由证据驱动、有明确边界、可以替换并能持续演化的自主系统。
- **经验连续性：** 保存经过验证的成功和失败记录，同时保留来源、适用范围、有效期和撤销机制。
- **采用前评估：** 先比较基线与候选行为，再决定一项修改能不能进入实际系统。

这些都是正在研究的技术问题，不是已经完成的能力。

### 未来假设（`FUTURE_HYPOTHESIS`）

- 有证据支持的经验，可以在不同智能体或不同代际之间安全传递，同时避免传播过时或缺乏依据的结论。
- 一个有明确边界的自主组件，可以被替换或绕过，同时不丢失实验脉络、验证记录和回滚能力。
- 多个受约束的系统可以共同形成不断增长的能力，而不依赖某个无法替代的中央控制器。

这些设想还需要更多公开实验、对照基线、失败案例和可复现结果来验证。

## 我想解决的问题

- 一次实验是谁执行的？当时用了什么模型、工具、环境和配置？
- 执行过程中发生了什么？另一个系统能不能独立复核？
- 依赖或环境变化以后，结果还能不能重现？
- 和锁定的基线相比，一项候选修改到底有没有让系统变得更好？
- 失败实验能不能变成适用范围明确、可撤销、可复用的经验？
- 怎样让证据、验证、评估、授权和行动彼此衔接，同时又不混为一谈？

我目前最扎实的公开证据集中在**智能体、基础设施和评估**。运行环境的记录仍不完整：我还没有展示完整、可移植的环境封装，也没有完成跨环境一致性测试套件。

## 我的工程方法

我更看重这些原则：

- 让来源和版本可以锁定，让结果可以复现；
- 同时保留正向测试和失败测试；
- 按内容生成唯一标识来保存证据，用版本管理身份；
- 不隐藏失败，也不隐藏已知限制；
- 修改进入系统之前，先做评估；
- 缺少证据或权限时，默认停止，而不是自行放行；
- 把技术验证和行动授权分开处理。

```text
观察不等于证据
证据不等于验证
验证不等于评估
评估不等于授权
授权不等于决定
决定不等于执行
规范不等于实现
```

一次测试通过、一次 CI 成功、一个版本发布、一个 DOI 或一个 Demo 跑通，只能支持它直接检查的对象和范围。它们本身不能证明科学结论已经成立、系统已经生产就绪、外部已经采用，或者系统已经获得行动许可。

## 研究责任与 AI 辅助开发

我会使用 AI 编码智能体协助实现和复核，但研究问题、实验设计、验收标准、架构决策、证据解释、失败分析和授权决定，仍由人来负责。

我会尽量用可复现材料、失败案例、决策记录和明确的限制说明，让这些责任可以被外部检查。

---

主页结构与红岩 `RedCrag v0.1.0` 发布状态更新：2026 年 11 月 28 日；既有项目成熟度审计快照：2026 年 8 月 8 日；论文状态最近一次核验：2026 年 8 月 15 日；外部 PR 状态最近一次核验：2026 年 9 月 24 日。仓库版本、依赖、CI 或可见范围发生变化后，以上结论都需要重新核对。
