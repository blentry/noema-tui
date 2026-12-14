<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>设计阶段</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.zh-CN.md">核心</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.zh-CN.md">组件库</a> &nbsp; / &nbsp; <strong>终端查看器</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <strong>简体中文</strong> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**在终端里查看工程结论背后的实际工作。**

查看器的设计围绕同一个问题展开，从原始目标追到条件变更、实际执行与逐项检查。工程人员在 Codex 中作出判断，查看器读取相同的工程记录。

> [!NOTE]
> 本仓记录设计和接口约定，尚无可安装的终端应用。现在使用 Noema，请从核心仓开始。 [快速开始](https://github.com/blentry/noema/blob/main/docs/i18n/README.zh-CN.md)

## 终端中的工程回执

下面的布局示意展示了更正结算价后的结果。两条功率轨迹来自之前的仿真，本次只重新计算账单。 [储能费用对照](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  更正后的结算价

  净购电费
    启用储能    51.25
    停用储能    51.00
    节省金额    −0.25

  completed    accepted = true
  reused = 2   work = 1
```

计算已通过核查。按更正后的价格，启用储能仍然多花约 0.25 个计价单位。结论只适用于给定轨迹和价格。

## 视图与来源

| 视图 | 数据来源 |
| --- | --- |
| 工程与未决问题 | `open-project` · `inspect(task=...)` |
| 变更与复用 | `base` · `changes` · `work` · `reused` |
| 方法与已有成果 | `discover` · `history` · `explore` |
| 固定与可调方案 | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| 计划与输入绑定 | `positionRecord` · `stageInput` · `inputValues` |
| 活动与主张的依据 | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| 撤回与新增证据 | `impact` · `recheck` · `current_decisions` |

## 怎样解读结果

| 记录 | 含义 |
| --- | --- |
| `ready` | 计划通过了可行性核查，可能尚未执行。 |
| `partial` | 部分工作已有独立结果，原问题仍待解决。 |
| `waiting / limit` | 查看是否在等待交接、确认行动结果或补充预算。 |
| `completed` | 运行已结束，还需查阅检查结果和验收记录。 |
| `accepted: true` | 在记录的范围内满足了本次要求。 |
| `accepted: null` | 尚无整体结论，部分主张可能已有证据支持。 |

反例也能回答问题。查看器应并列展示答案、证据及其范围，保留冲突与未知，并区分历史观测和新发生的活动。

## 接口约定

- 与 Codex 使用相同工作区和组件库。每次调用都传入绝对路径 `project_root`。工程以各自的 UUID 区分。
- 固定选中的回执。用 `inspect(receipt=..., view="records")` 逐轮展开 `rounds`，追查实际的 `plans` 和 `executions`。搜索范围 `coverage` 与验收结果分别展示。
- 指定 `current=true` 后，在 `recheck` 中按执行比较 `then` 和 `now`，保留原判断及完整的材料 IRI。
- 核心负责规划、恢复、持久化与证据判断。查看器展示交接请求和需要工程人员决定的问题。

[架构](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [MCP 接口](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [组件作者指南](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [证据与判断](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
