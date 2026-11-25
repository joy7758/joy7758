# 张斌｜为自主 AI 系统构建可信基础设施

我是一名研究工程师，正在研究和构建面向自主 AI 系统的可信基础设施。

我关心的不只是“智能体能不能完成任务”，还包括几个更基本的问题：它做了什么、在什么条件下做的、留下了哪些证据、别人能不能独立检查，以及一次修改是否真的值得采用。

## 当前两大主线｜TITMAS × 天将（Tianjiang）

围绕「让自主 AI 智能体的行动可控、过程可查、结果可复核」，我目前沿**同一套治理内核**并行推进两条主线——**私有治理核心，开放非核心互操作层**（Schema、MCP 契约、离线校验器、插件模板与正负测试向量），欢迎开发者、研究者与 AI 智能体一起试用、挑刺与共建外围生态。

| 主线 | 定位 | 公开非核心部分与当前状态 |
| --- | --- | --- |
| **TITMAS** | 面向 AI 智能体与服务端环境的可信治理基础设施（**Gate 行动闸门 / Receipt 回执 / Audit 审计 / Health 健康态**） | **已有公开互操作与验证资产**（原型 / 实验支持，非生产就绪）：[Verifiable Agent Demo](https://github.com/joy7758/verifiable-agent-demo) · [Agent Receipt Validator MCP](https://github.com/joy7758/agent-receipt-validator-mcp) · [Verify Agent Receipt Action](https://github.com/joy7758/verify-agent-receipt-action) · [RedCrag AEP](https://github.com/joy7758/redcrag-aep) · [Persona Object Protocol](https://github.com/joy7758/persona-object-protocol) |
| **天将（Tianjiang）** | **TITMAS 治理思想的 Local-First 桌面端前哨**——跨智能体研发治理总控台，围绕「四槽一核」（自定义微窗 / Skill 插槽 / 外部回执与轻探针 / 受监督 MCP），把行动闸门、外置防篡改信任根、改版级联重验与防停摆哨兵做成日常可用的 macOS 原生工作台 | **私有核心本地内测演进中**（尚未公开发布正式签名安装包）；下一步将率先开源**非核心互操作套件**（`skill-plug/1`、`custom-module-widget/1`、`external-cell-receipt/1` 开放 Schema、模板、测试向量与离线自检工具） |

### 怎么参与（非核心开源与生态共建）

我正分阶段把 **TITMAS** 与 **天将** 的非核心部分（协议规范、校验工具、适配器模板与反例测试集）向社区开放，欢迎通过以下方式参与：

- **直接试用并提反例**：试用 [AI开发交付审计官](https://github.com/joy7758/ai-delivery-auditor)、[Verifiable Agent Demo](https://github.com/joy7758/verifiable-agent-demo) 及执行回执校验 MCP / GitHub Action，把误报、漏检和真实场景痛点通过 Issue 反馈给我；
- **共建外围互操作生态**：后续开放天将与 TITMAS 非核心互操作套件后，欢迎一起扩展外部智能体适配器、自定义微窗模块、Skill 模板、评测基准与负例向量；
- **清晰边界**：核心策略引擎、防绕过机制与安全信任根保持私有；公开资产用于可发现、可接入与独立验证，不代表核心开源、正式生产可用或外部采用承诺。

## 重点介绍｜AI开发交付审计官

**帮你发现 AI 开发跑偏，并把工作拉回原要求。**

我们原创设计的 Skill：对照你的要求，查漏做、查做错、查“没做好就说完成”，给出修改清单，改完后再检查。适合用 AI 做网站、脚本和小工具的人。

[了解它能帮你做什么](https://github.com/joy7758/ai-delivery-auditor) · [查看使用方法](https://github.com/joy7758/ai-delivery-auditor/blob/main/docs/usage.md)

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

- [Persona Object Protocol](https://github.com/joy7758/persona-object-protocol)
  中经过测试、带版本的身份与人格对象能力。

这里的“已实现”，只指代码、测试或 CI 能直接支持的那一小块技术能力，不代表整个系统已经完成。

### 已有实验支持（`EXPERIMENTALLY_SUPPORTED`）

- `verifiable-agent-demo` 的最小公开执行证据路径。

这表示有限范围的实验支持了有限范围的结论，不等于已经适用于所有场景，也不等于可以直接投入生产。

### 原型（`PROTOTYPE`）

- `verifiable-agent-demo` 更完整的公开与私有整合路径。
- **天将（Tianjiang）**：面向个人与研发团队的 Local-First 跨智能体桌面治理总控台（私有核心本地内测原型，尚未公开发布正式签名版；非核心互操作套件筹备开源）。
- [TEK](https://github.com/joy7758/tek-system)：用于压力测试和候选修改评估的早期原型。

TITMAS 不是 DCELL 的中央控制器，也不是单一强制运行时；它与桌面端前哨「天将」共同围绕可验证边界演进，核心引擎保持私有，非核心互操作资产用于公开核验与生态对接，始终可以被观察、替换或绕过。目前的公开 Demo 也没有证明完整的数字细胞生命周期已经建立。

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

主页结构与主线状态更新：2026 年 11 月 25 日；既有项目成熟度审计快照：2026 年 8 月 8 日；论文状态最近一次核验：2026 年 8 月 15 日；外部 PR 状态最近一次核验：2026 年 9 月 24 日。仓库版本、依赖、CI 或可见范围发生变化后，以上结论都需要重新核对。
