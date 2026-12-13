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
| 工程与任务 | 当前目标是什么？还有哪些前提待确认？ | `open-project`、`tasks_dir` 中的任务笔记 |
| 组件与成果 | 哪些来自正式库，哪些是工程内的历史交付？ | `discover` 的候选、来源、`history` 和实现材料 |
| 目标与路线 | 各位置接到了什么？哪些要求尚未满足？ | `inspect` 读取目标、提案和计划图中的 `positionRecord` 与绑定 |
| 运行与证据 | 哪一步在等待？哪次检查支持了哪项主张？ | `inspect` 读取执行、检查点、交接、材料和 `claimJudgment` |
| 变更影响 | 停用一份修订会影响哪些工作？ | `impact` 返回的依赖路径、计划和执行 |

## 状态与判断

| 记录 | 可以说明 | 仍需核对 |
| --- | --- | --- |
| `ready` | 计划已通过可行性核查 | 是否已经执行，是否仍有未核实项 |
| `waiting` | 流程暂停 | 是等待答复，还是等待确认外部动作的实际结果 |
| `completed` | 运行已到达终点 | `accepted`、必过检查和各项主张的依据 |
| `accepted: true` | 本次验收要求得到满足 | 结论适用的对象、条件和范围 |
| `accepted: null` | 尚无肯定的整体验收判断 | 哪些主张已证实，哪些仍有条件或证据缺口 |

同名主张可能来自不同调用。详情应按实际调用、产物和主张追溯证据，保留冲突、未知和联合实现的逐项责任。材料已交付不代表程序已经执行。

## 接口约定

- 与 Codex 使用相同的工作区和组件库配置。每次 MCP 请求都传入当前工程的绝对路径 `project_root`。
- 首次 `open-project` 由核心建立工程身份和笔记目录。任务笔记提供入口，`inspect` 按图标识读取详情。共享工作区中的工程按 UUID 区分。
- 规划、持久化、恢复和证据判断由核心负责。查看器不自行选路、代答交接或重算判据。

[工程与工作区](https://github.com/blentry/noema/blob/main/docs/architecture/file-library.md) · [执行与恢复](https://github.com/blentry/noema/blob/main/docs/architecture/execution-and-recovery.md) · [证据与判断](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
