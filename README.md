<p align="center"><img src="docs/assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Terminal viewer &nbsp; / &nbsp; Design contract</samp></p>
<p align="center"><a href="https://github.com/blentry/noema">Core</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components">Components</a> &nbsp; / &nbsp; <strong>Terminal viewer</strong></p>

<p align="center">
  <strong>English</strong> · <a href="docs/i18n/README.zh-CN.md">简体中文</a> · <a href="docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="docs/i18n/README.ja.md">日本語</a> · <a href="docs/i18n/README.ko.md">한국어</a><br>
  <a href="docs/i18n/README.es.md">Español</a> · <a href="docs/i18n/README.fr.md">Français</a> · <a href="docs/i18n/README.de.md">Deutsch</a> · <a href="docs/i18n/README.pt-BR.md">Português</a> · <a href="docs/i18n/README.ru.md">Русский</a>
</p>

---

**A terminal view of explicit engineering work and its evidence.**

This repository defines the viewer's design contract. An installable terminal application is not provided. Use the [Noema core](https://github.com/blentry/noema) to execute processes and inspect local records.

The viewer follows a selected `noema.component/1` definition through compilation, execution, questions, revisions and claim judgments. The core owns execution, persistence, recovery and evidence evaluation. The viewer displays those records faithfully.

## A Run in the Terminal

This illustrative layout keeps process completion separate from the claim result.

```text
noema / Peak displacement

  Process        completed
  Peak           3 mm
  Limit          2 mm
  Claim          fail
  Acceptance     violated

  New work       limit_check
  Reused         measure -> original event
```

Changing the limit can reuse an unchanged pure computation and rerun the check. A changed sample, program, contract or environment can require fresh work. Show the actual events and reuse links returned by the core.

## Required Views

| View | Content |
| --- | --- |
| Project | Recent runs, selected libraries and local runtime profiles. |
| Process | Explicit root, component revisions, calls, typed ports and input bindings. |
| Execution | Step events, nested invocations, branches, iterations and checkpoints. |
| Questions | Typed fact, choice, assumption and evidence requests with their context. |
| Artifacts | Full SHA-256 references, original files, outputs and logs. |
| Claims | Scope, arguments, premises, checks, verdict, conditions and conflicts. |
| Revisions | Base run, changed inputs or definition, new work and actual reused events. |
| Materials | Source identity, physical state and simulation mode. |
| Leads | Selected workspace source, reference/method/evidence purpose and recorded reason. |

## Interface Contract

The core exposes `open_project`, `discover`, `advance`, `inspect` and `operate` through MCP and the CLI. Discovery returns candidates for explicit selection. `advance` uses `action="start"`, `"resume"` or `"revise"`, with `mode="preview"` or `"run"`.

Through `operate`, `inspect_lead` reads a selected source, `select_lead` records its reference, method or evidence purpose, and `recheck` reassesses recorded support without executing scientific code. Display transferred evidence with its source, conditions and applicability limits. A receiving claim requires its own applicable assessment.

Keep run IDs stable in navigation. Follow actual events and artifact references. Display `pass`, `fail`, `conditional`, `unknown` and `conflict` separately. A chosen method and a completed process each have their own meaning alongside scientific evidence.

[Viewer design](docs/design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
