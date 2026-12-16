<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Явные инженерные процессы</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.ru.md">Ядро</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.ru.md">Компоненты</a> &nbsp; / &nbsp; <strong>Просмотр в терминале</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <strong>Русский</strong>
</p>

---

**Терминальное представление явной инженерной работы и её доказательств.**

Этот репозиторий определяет проектный контракт просмотрщика. Устанавливаемого приложения нет. Для исполнения процессов и чтения записей используйте ядро Noema.

Просмотрщик показывает выбранный корень, ревизии, типы и связи, реальные вызовы, вопросы, артефакты, проверки и источники повторного использования. Исполнение, хранение, восстановление и оценка доказательств принадлежат ядру.

Вопросы различаются по целям `choice`, `fact`, `assumption`, `evidence`. Состояние процесса, вердикт и принятие показываются отдельно с исходными событиями, условиями, конфликтами и полными ссылками SHA-256.

Пять точек входа — `open_project`, `discover`, `advance`, `inspect`, `operate`. Для `advance` поле `action` принимает `start`, `resume` или `revise`, а `mode` — `preview` или `run`. Предпросмотр не выполняет научные вычисления.

`operate` предоставляет `inspect_lead` для чтения выбранного источника, `select_lead` для его явного выбора как `reference`, `method` или `evidence` и `recheck` для переоценки записанных доказательств без научных вычислений. Источники и условия сохраняются. Утверждения принимающего проекта требуют собственной применимой оценки.

Локальный журнал SQLite хранит запуски, события, вопросы и оценки. SHA-256 идентифицирует байты. Чистые вычисления повторно используются при точном совпадении контрактов, входов, кода и среды. Чтение и внешние действия выполняются заново. Физическое состояние и происхождение из симуляции учитываются отдельно.

## Документация

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
