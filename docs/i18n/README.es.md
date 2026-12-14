<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>En fase de diseño</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.es.md">Núcleo</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.es.md">Componentes</a> &nbsp; / &nbsp; <strong>Visor para la terminal</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <strong>Español</strong> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**Una vista en la terminal del trabajo que sustenta la respuesta a una pregunta de ingeniería.**

El visor propuesto permite seguir una pregunta desde el objetivo inicial a través de los cambios, las ejecuciones y las comprobaciones individuales. El ingeniero toma las decisiones en Codex. El visor lee los mismos registros del proyecto.

> [!NOTE]
> Este repositorio describe el diseño y la interfaz. Todavía no hay una aplicación de terminal que se pueda instalar. Para usar Noema hoy, empieza por el núcleo. [Inicio rápido](https://github.com/blentry/noema/blob/main/docs/i18n/README.es.md)

## Un comprobante en la terminal

Este boceto de la interfaz muestra una corrección de precio. Las dos series de potencia proceden de simulaciones anteriores. Solo se ha vuelto a calcular la factura. [Comparación con y sin almacenamiento](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  Tarifa revisada

  Cargos netos por energía
    Con almacenamiento    51.25
    Sin almacenamiento    51.00
    Ahorro                −0.25

  completed    accepted = true
  reused = 2   work = 1
```

El cálculo superó las comprobaciones. Con la tarifa revisada, el almacenamiento sigue suponiendo un coste adicional de aproximadamente 0.25. Esta conclusión solo se aplica a las series de potencia y los precios proporcionados.

## Vistas y fuentes

| Vista | Fuente |
| --- | --- |
| Proyecto y preguntas pendientes | `open-project` · `inspect(task=...)` |
| Cambios y reutilización | `base` · `changes` · `work` · `reused` |
| Métodos y resultados previos | `discover` · `history` · `explore` |
| Opciones fijas y ajustables | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| Plan y vinculación de entradas | `positionRecord` · `stageInput` · `inputValues` |
| Evidencia de las actividades y afirmaciones | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| Retirada de revisiones y nueva evidencia | `impact` · `recheck` · `current_decisions` |

## Cómo interpretar un resultado

| Registro | Significado |
| --- | --- |
| `ready` | El plan superó las comprobaciones de viabilidad. La ejecución puede seguir pendiente. |
| `partial` | Ya hay resultados de tareas independientes. La pregunta original sigue abierta. |
| `waiting / limit` | Comprueba si se requiere una intervención, si hay una acción pendiente o si se ha agotado el presupuesto. |
| `completed` | La ejecución ha terminado. Consulta las comprobaciones y el registro de aceptación. |
| `accepted: true` | Se cumplieron los requisitos especificados dentro del alcance registrado. |
| `accepted: null` | El dictamen general sigue pendiente. Es posible que ya haya evidencia que respalde algunas afirmaciones. |

Un contraejemplo puede resolver una pregunta. El visor debe mostrar juntos la respuesta, la evidencia y su alcance. También debe señalar los conflictos y la información que falta, y distinguir las observaciones anteriores de las actividades realizadas en la ejecución actual.

## Contrato de la interfaz

- Usa el mismo espacio de trabajo y la misma biblioteca que Codex. En cada llamada, indica la ruta absoluta del proyecto en `project_root`. Cada proyecto tiene un UUID distinto.
- Fija el comprobante seleccionado. Usa `inspect(receipt=..., view="records")` para recorrer `rounds` e identificar en `plans` y `executions` los planes y las ejecuciones reales de cada ronda. Muestra `coverage` por separado del resultado de aceptación.
- Con `current=true`, compara `then` y `now` para cada ejecución de `recheck`. Mantén visibles los dictámenes originales y los IRI completos de los materiales.
- Deja en manos del núcleo la planificación, la recuperación, la persistencia y la evaluación de la evidencia. El visor muestra al ingeniero las solicitudes de intervención y las preguntas pendientes.

[Arquitectura](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [Referencia de MCP](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Guía de autoría](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [Evidencia](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
