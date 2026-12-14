<h1 align="center">Noema TUI</h1>

<p align="center"><strong>在终端里查看工程目标、运行进度与结论依据。</strong></p>

<p align="center">
  <a href="https://github.com/blentry/noema">核心</a> ·
  <a href="https://github.com/blentry/noema-components">组件库</a> ·
  <strong>终端查看器设计</strong>
</p>

<p align="center">
  <a href="#视图设计">视图设计</a> ·
  <a href="#状态与判断">状态与判断</a> ·
  <a href="#接口约定">接口约定</a> ·
  <a href="https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md">MCP 接口</a>
</p>

> [!NOTE]
> **设计阶段。** 本仓库目前只记录终端查看器的设计和接口约定，尚无可安装版本。现在使用 Noema，请从[核心仓快速开始](https://github.com/blentry/noema#快速开始)。

用户在 Codex 中提出问题、确认判据和推进工作。查看器的职责是让人随时查清三件事：**选了哪条路线，工作停在哪里，结论凭什么成立。**

## 视图设计

以下是[储能改价案例](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison)的信息层次示意，不是运行截图。两条轨迹来自上次仿真，本次只重新结算。

```text
工程  /  储能电费对照
目标  /  保持运行轨迹，按新费率结算

  来源      受控运行轨迹        引用上次交付
            停用储能基线        引用上次交付
            购售电价            本次输入

  本次工作  比较净购电费        已完成
  结果      启用 51.25          停用 51.00
  判断      比较结果通过核查    启用后多付约 0.25
  边界      仅限给定轨迹和费率，不含设备投资
```

**比较结果通过核查，不等于储能更省钱。** 查看器需要把执行状态、检查结果和工程结论分开呈现。

| 视图 | 要回答的问题 | 数据来源 |
| --- | --- | --- |
| 工程与任务 | 当前目标是什么？有哪些待决事项？ | `open-project`、任务笔记、`inspect(task=...)` 的最近回执和 `questions` |
| 问题与变化 | 在哪次结果上改了什么？ | 沿 `receipt` 和 `base` 展开分支，逐项显示 `changes`、`reused` 和 `work` |
| 组件与成果 | 哪些来自正式库，哪些是工程内的历史交付？ | `discover` 的候选、来源、`history` 和实现材料。`explore` 展开各候选的 `requirements`、`derivable`、`missing` 和 `conflicts` |
| 有限对照 | 同一个方案能否覆盖全部工况？观测后允许改变什么？ | `study.rows` 与 `shared`、`per_scenario`、`adjustable`，保留单位、阈值与未完成项 |
| 目标与路线 | 各位置接到了什么？哪些要求尚未满足？ | `inspect` 读取目标、提案和计划图中的 `positionRecord` 与绑定 |
| 情境与改题 | 哪些前提改变了？哪个结果得以沿用？ | `revises`、`inherit`、`inputValues`、`stageInput` 和历史来源 |
| 判定与活动 | 这次实际做了什么，哪些问题已有答案？ | `decisionPlan`、`decisionRecord`、`returnedOutput` 与实际调用事件 |
| 运行与证据 | 哪一步在等待？哪次检查支持了哪项主张？ | `inspect` 读取执行、检查点、交接、材料和 `claimJudgment` |
| 变更影响 | 停用一份修订会影响哪些工作？ | `impact` 返回的依赖路径、计划和执行 |

## 状态与判断

| 记录 | 可以说明 | 仍需核对 |
| --- | --- | --- |
| `ready` | 计划已通过可行性核查 | 是否已经执行，是否仍有未核实项 |
| `partial` | 共同工作或一部分要求已有结果 | 显示独立判断和 `questions`，整体验收仍为空 |
| `waiting` | 流程暂停 | 是等待答复，还是等待确认外部动作的实际结果 |
| `completed` | 运行已到达终点 | `accepted`、必过检查和各项主张的依据 |
| `accepted: true` | 本次验收要求得到满足 | 结论适用的对象、条件和范围 |
| `accepted: null` | 尚无肯定的整体验收判断 | 哪些主张已证实，哪些仍有条件或证据缺口 |

同名主张可能来自不同调用。详情应按实际调用、产物和主张追溯证据，保留冲突、未知和联合实现的逐项责任。材料已交付不代表程序已经执行。

例如询问“原配水方案是否最优”，存在严格更便宜的可行方案时显示“已回答：否”，同时列出反例成本和证据。若要求“必须最优”，则显示“未通过”。旧证据能够直接回答时，本次新增调用数显示为零；不把旧事件算作本次活动。区间内存在反例与实际价格未知可以同时成立。

## 接口约定

- 与 Codex 使用相同的工作区和组件库配置。每次 MCP 请求都传入当前工程的绝对路径 `project_root`。
- 首次 `open-project` 由核心建立工程身份和笔记目录。任务笔记提供入口，`inspect` 按图标识读取详情。共享工作区中的工程按 UUID 区分。
- 选中回执后固定其 IRI。用 `inspect(receipt=..., view="records")` 逐轮展开 `rounds`，按实际图标识关联 `plans`、`executions` 和子目标。`coverage` 的停止原因和探索量单列。材料 `ref` 始终保留完整 IRI。
- 需要复查时请求 `current=true`，按 `recheck` 数组中的执行标识并列展示 `then` 和 `now`，由 `current_decisions` 查看条件推导。撤回依据、增加反例和证据不足都应保留原判断，显示受影响的分项与现有依据。
- 规划、持久化、恢复和证据判断由核心负责。查看器不自行选路、代答交接或重算判据。

[工程与工作区](https://github.com/blentry/noema/blob/main/docs/architecture/file-library.md) · [执行与恢复](https://github.com/blentry/noema/blob/main/docs/architecture/execution-and-recovery.md) · [证据与判断](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
