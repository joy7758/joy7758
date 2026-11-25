# 个人主页说明

## 主页定位

这是张斌的 GitHub 个人主页，也是公开项目的简明导航入口。

当前研究与工程主线聚焦于 **TITMAS**（可信多智能体治理基础设施）与 **天将（Tianjiang）**（Local-First 跨智能体桌面治理总控台）——坚持私有治理核心，分阶段开放非核心互操作层（Schema、MCP 契约、离线校验器、插件模板与测试向量），并延续 DCELL（数字细胞）长期研究方向：让自主系统拥有清晰身份，留下可验证的执行证据，保存有用经验，并在边界明确的前提下演化。

这个主页只负责帮助人和智能体快速理解研究方向、找到公开项目和识别边界。它不是任何项目的最终事实依据，也不创建运行权限、发布授权或外部认可。

## 核心公开入口

1. [GitHub 个人主页](https://github.com/joy7758)——面向人的总入口。
2. [AI开发交付审计官](https://github.com/joy7758/ai-delivery-auditor)——对照原始要求查漏做、查做错与返工复核的 Skill。
3. [Verifiable Agent Demo](https://github.com/joy7758/verifiable-agent-demo)——有边界的智能体执行证据示例。
4. [Agent Receipt Validator MCP](https://github.com/joy7758/agent-receipt-validator-mcp) & [Verify Agent Receipt Action](https://github.com/joy7758/verify-agent-receipt-action)——已签名智能体执行回执的离线 MCP 与 GitHub Action 校验器。
5. [RedCrag AEP](https://github.com/joy7758/redcrag-aep)——面向智能体关键动作的执行证据配置文件与校验工具。
6. [Persona Object Protocol](https://github.com/joy7758/persona-object-protocol)——带版本的身份与人格对象能力。
7. [Digital Biosphere Architecture](https://github.com/joy7758/digital-biosphere-architecture)——公开概念与术语边界入口。
8. [RedCrag](https://redcrag.cn/)——面向公众的网站入口。

## 精选论文入口

1. 论文一：
   `A Minimal UDI-DICOM Mapping Profile and Validation Artifact for
   Medical-Device Imaging Workflows`
   - journal: `Journal of Imaging Informatics in Medicine`
   - status: `ONLINE_PUBLISHED`
   - DOI: `10.1007/s10278-026-02019-6`
   - public_url: `https://doi.org/10.1007/s10278-026-02019-6`
   - view_only_full_text: `https://rdcu.be/fk6Qd`
2. 论文二：
   `A Bounded Public DICOM Metadata Audit for UDI-DICOM Evidence Readiness in
   Medical Imaging Workflows`
   - journal: `Journal of Imaging Informatics in Medicine`
   - status: `ONLINE_PUBLISHED`
   - DOI: `10.1007/s10278-026-02164-y`
   - public_url: `https://doi.org/10.1007/s10278-026-02164-y`
   - published_online: `2026-07-29`

相关公开参考实现：[UDI-DICOM Evidence Validator](https://github.com/joy7758/udi-dicom-evidence-validator)。该实现不创建临床验证、监管批准、医疗诊断或医院部署结论。

## 已合并的外部 PR 入口

- `microsoft/agent-governance-toolkit#1319`：外部操作责任证据映射说明；`MERGED`；2026-04-22。
- `microsoft/agent-governance-toolkit#1370`：基于 `AuditService / AuditEntry` 的最小责任证据导出示例；`MERGED`；2026-04-24。
- `microsoft/agent-governance-toolkit#3419`：将 `DecisionBOM` 观察结果交给外部评估器的只读示例；`MERGED`；2026-09-13；merge commit `c58e6deef89f49bf2ba87c7b5fbc405df7da5670`。
- `agentrust-io/ca2a#76`：无效委托签名的 `ACTION-008` 必须级一致性测试；`MERGED`；2026-08-03。
- `langchain-ai/docs#2991`：`langchain-pop` 集成文档；`MERGED`；2026-08-05。
- `langchain-ai/docs#2992`：`langchain-aro` 集成文档；`MERGED`；2026-08-05。
- `langchain-ai/docs#3130`：Agent Evidence 集成入口；`MERGED`；2026-08-06。

以上 PR 的“已合并”只证明对应贡献进入了外部仓库，不证明这些仓库正式采用了张斌的全部项目、协议、研究主张或产品。

外部 PR 状态最近一次核验：`2026-09-24`。其中 `#3419` 只提供有边界的互操作示例：交接保持只读，不创建执行授权、治理决定、生产部署或 Microsoft 对 SAEE/TITMAS 的整体采用结论。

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

## 项目之间的关系

- `DBA` 负责项目群治理与架构规范。
- `DBOS` 研究身份、生命周期、执行记录、证据引用和验证边界。
- `SAEE` 研究可靠性、健康状态、风险、稳定性和候选修改评估。
- `TITMAS` 是面向 AI 智能体与服务端环境的可信治理基础设施主线（私有核心 + 公开非核心互操作层），不是 DCELL 的中央控制器。
- `天将（Tianjiang）` 是 TITMAS 治理思想的 Local-First 桌面端前哨工作台（私有核心本地内测中，下一步率先公开非核心互操作套件）。
- `DCELL` 是当前研究方向，不是已经完成的平台或产品。

这些名称属于同一长期研究脉络，但各自保留独立的责任范围和事实来源。

```text
DBA 不等于 DBOS，也不等于 SAEE
证据不等于事实
评估不等于授权
建议不等于决定
决定不等于执行
能力不等于权限
```

## 信息成熟度

- **已实现（`IMPLEMENTED`）：** 有代码、测试或 CI 直接支持的有限技术能力。
- **已有实验支持（`EXPERIMENTALLY_SUPPORTED`）：** 有实验支持某个有限结论，但还不能推广到所有场景。
- **原型（`PROTOTYPE`）：** 可以用来探索和验证方向的早期工程实现。
- **研究方向（`RESEARCH_DIRECTION`）：** 正在研究的问题，不代表能力已经完成。
- **未来假设（`FUTURE_HYPOTHESIS`）：** 仍需要公开实验、失败案例和可复现结果验证的设想。

## 对外表述边界

- Demo 跑通，不等于生产就绪。
- 测试或 CI 通过，不等于系统获得行动授权。
- 规范存在，不等于对应实现已经完成。
- 仓库公开，不等于外部已经采用。
- 论文处于投稿、编辑处理或评审阶段，不等于已经接收或发表。
- 论文已接收，不等于已经分配 DOI 或在线发表。
- 外部 PR 已合并，不等于上游正式采用整套项目、协议或研究结论。
- 私有扩展支持的完整路径，不能描述成只凭公开仓库即可独立复现。

## 研究责任与 AI 使用

AI 编码智能体可以参与实现和复核，但研究问题、实验设计、验收标准、架构决策、证据解释、失败分析和授权决定仍由人负责。

公开结论应尽量附带可复现材料、失败案例、决策记录、适用范围和已知限制。仓库版本、依赖、CI 或公开范围发生变化后，相关结论需要重新核对。
