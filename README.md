<p align="center"><img src="docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Design stage</samp></p>
<p align="center"><a href="https://github.com/blentry/noema">Core</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components">Components</a> &nbsp; / &nbsp; <strong>Terminal viewer</strong></p>

<p align="center">
  <strong>English</strong> · <a href="docs/i18n/README.zh-CN.md">简体中文</a> · <a href="docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="docs/i18n/README.ja.md">日本語</a> · <a href="docs/i18n/README.ko.md">한국어</a><br>
  <a href="docs/i18n/README.es.md">Español</a> · <a href="docs/i18n/README.fr.md">Français</a> · <a href="docs/i18n/README.de.md">Deutsch</a> · <a href="docs/i18n/README.pt-BR.md">Português</a> · <a href="docs/i18n/README.ru.md">Русский</a>
</p>

---

**A terminal view of the work behind an engineering answer.**

The proposed viewer follows one question from its original goal through changes, executions and individual checks. The engineer makes decisions in Codex. The viewer reads the same project records.

> [!NOTE]
> This repository describes the design and interface. There is no installable terminal application yet. Start with the core to use Noema today. [Quick start](https://github.com/blentry/noema)

## A receipt in the terminal

This layout sketch shows a price correction. The two power traces come from earlier simulations. Only the bill is new. [Storage comparison](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  Revised tariff

  Net energy charges
    Storage on     51.25
    Storage off    51.00
    Savings        −0.25

  completed    accepted = true
  reused = 2   work = 1
```

The calculation passed its checks. Storage still costs about 0.25 more under the revised tariff. That conclusion covers only the supplied traces and prices.

## Views and sources

| View | Source |
| --- | --- |
| Project and open questions | `open-project` · `inspect(task=...)` |
| Changes and reuse | `base` · `changes` · `work` · `reused` |
| Methods and prior results | `discover` · `history` · `explore` |
| Fixed and adjustable choices | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| Plan and input bindings | `positionRecord` · `stageInput` · `inputValues` |
| Activity and claim evidence | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| Withdrawals and new evidence | `impact` · `recheck` · `current_decisions` |

## Reading a result

| Record | Meaning |
| --- | --- |
| `ready` | The plan passed feasibility checks. Execution may still be pending. |
| `partial` | Independent work is available. The original question remains open. |
| `waiting / limit` | Check for a handoff, a pending action or an exhausted budget. |
| `completed` | The run finished. Read the checks and the acceptance record. |
| `accepted: true` | The stated requirements were met within the recorded scope. |
| `accepted: null` | The overall judgment remains open. Some claims may already be supported. |

A counterexample can settle a question. The viewer should show the answer, the evidence and its scope together, including conflicts, missing information and the distinction between earlier observations and fresh activities.

## Interface contract

- Use the same workspace and library as Codex. Supply an absolute `project_root` on every call. Projects have distinct UUIDs.
- Pin the selected receipt. With `inspect(receipt=..., view="records")`, follow `rounds` to their actual `plans` and `executions`. Show `coverage` separately from acceptance.
- With `current=true`, compare `then` and `now` for each execution in `recheck`. Keep original judgments and complete material IRIs visible.
- Leave planning, recovery, persistence and evidence evaluation to the core. The viewer displays handoffs and outstanding questions for the engineer.

[Architecture](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [MCP reference](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Authoring guide](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
