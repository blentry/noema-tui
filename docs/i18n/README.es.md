<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Procesos de ingeniería explícitos</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.es.md">Núcleo</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.es.md">Componentes</a> &nbsp; / &nbsp; <strong>Visor para la terminal</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <strong>Español</strong> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**Una vista de terminal del trabajo de ingeniería explícito y su evidencia.**

Este repositorio define el contrato de diseño del visor. No incluye una aplicación instalable. Usa el núcleo Noema para ejecutar procesos y consultar registros.

El visor muestra la raíz elegida, revisiones, tipos y conexiones, llamadas reales, preguntas, artefactos, verificaciones y fuentes reutilizadas. El núcleo gestiona ejecución, almacenamiento, recuperación y evaluación de evidencia.

Distingue preguntas `choice`, `fact`, `assumption` y `evidence`. Presenta por separado estado del proceso, veredicto y aceptación, conservando eventos originales, condiciones, conflictos y referencias SHA-256 completas.

Las cinco entradas son `open_project`, `discover`, `advance`, `inspect` y `operate`. En `advance`, `action` es `start`, `resume` o `revise`, y `mode` es `preview` o `run`. La vista previa no ejecuta cálculos científicos.

`operate` ofrece `inspect_lead` para leer una fuente elegida, `select_lead` para tomarla explícitamente como `reference`, `method` o `evidence`, y `recheck` para reevaluar evidencias registradas sin ejecutar cálculos científicos. Se conservan fuentes y condiciones. Las afirmaciones del proyecto receptor requieren su propia evaluación aplicable.

Un registro SQLite local conserva ejecuciones, eventos, preguntas y juicios. SHA-256 identifica los bytes. Los cálculos puros se reutilizan con contratos, entradas, código y entorno idénticos. Las lecturas y acciones externas se ejecutan de nuevo. El estado físico y la procedencia de simulación se mantienen separados.

## Documentación

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
