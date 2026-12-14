<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Стадия проектирования</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.ru.md">Ядро</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.ru.md">Компоненты</a> &nbsp; / &nbsp; <strong>Просмотр в терминале</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <strong>Русский</strong>
</p>

---

**Просмотр в терминале всех этапов решения инженерной задачи.**

По замыслу разработчиков в терминале можно будет проследить ход решения одной задачи от исходной цели до изменений, запусков и отдельных проверок. Инженер принимает решения в Codex. Программа просмотра читает те же записи проекта.

> [!NOTE]
> В этом репозитории описаны устройство приложения и его интерфейс. Терминальное приложение пока нельзя установить. Чтобы воспользоваться Noema уже сейчас, начните с ядра. [Быстрый старт](https://github.com/blentry/noema/blob/main/docs/i18n/README.ru.md)

## Квитанция в терминале

На эскизе показано, как меняется расчёт после корректировки цены. Оба графика мощности получены при предыдущих запусках модели. Заново рассчитана только плата за электроэнергию. [Сравнение затрат с накопителем и без него](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  Скорректированный тариф

  Итоговая плата за электроэнергию
    С накопителем     51.25
    Без накопителя    51.00
    Экономия          −0.25

  completed    accepted = true
  reused = 2   work = 1
```

Расчёт прошёл проверки. После пересмотра тарифа плата за электроэнергию с накопителем по-прежнему примерно на 0.25 выше. Этот вывод относится только к предоставленным графикам мощности и ценам.

## Режимы просмотра и источники данных

| Режим просмотра | Источник |
| --- | --- |
| Проект и открытые вопросы | `open-project` · `inspect(task=...)` |
| Изменения и повторное использование результатов | `base` · `changes` · `work` · `reused` |
| Методы и предыдущие результаты | `discover` · `history` · `explore` |
| Фиксированные и изменяемые решения | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| План и привязка входных данных | `positionRecord` · `stageInput` · `inputValues` |
| Подтверждения действий и утверждений | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| Отзыв версий и новые данные | `impact` · `recheck` · `current_decisions` |

## Как читать результат

| Запись | Значение |
| --- | --- |
| `ready` | План прошёл проверку на выполнимость. Возможно, его ещё не запустили. |
| `partial` | Доступны результаты по независимым частям задачи. Исходный вопрос остаётся открытым. |
| `waiting / limit` | Проверьте, требуется ли передача работы, есть ли незавершённые действия и не исчерпан ли бюджет. |
| `completed` | Выполнение завершено. Изучите результаты проверок и запись о приёмке. |
| `accepted: true` | Заявленные требования выполнены в зафиксированных границах применимости. |
| `accepted: null` | Итоговая оценка пока не дана. Отдельные утверждения уже могут быть подтверждены. |

Контрпример может дать окончательный ответ на вопрос. Программа должна показывать ответ вместе с подтверждающими данными и границами их применимости. Важно отразить противоречия и пробелы в данных, а также различать прежние наблюдения и действия, выполненные заново.

## Контракт интерфейса

- Используйте то же рабочее пространство и ту же библиотеку, что и Codex. При каждом вызове передавайте абсолютный путь в `project_root`. У каждого проекта свой UUID.
- Закрепите выбранную квитанцию. С помощью `inspect(receipt=..., view="records")` проследите связь каждого раунда из `rounds` с его фактическими планами `plans` и запусками `executions`. Показывайте `coverage` отдельно от результата приёмки.
- При `current=true` сравните `then` и `now` в разделе `recheck` для каждого запуска. Исходные оценки и полные IRI материалов должны оставаться видимыми.
- Планирование, восстановление, сохранение записей и оценку подтверждающих данных выполняет ядро. Программа просмотра показывает инженеру, где требуется передача работы и какие вопросы ещё предстоит решить.

[Архитектура](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [Справочник по MCP](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Руководство для авторов](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [Подтверждающие данные](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
