<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Konzeptphase</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.de.md">Kern</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.de.md">Komponenten</a> &nbsp; / &nbsp; <strong>Terminalansicht</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <strong>Deutsch</strong> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**Verfolgen Sie im Terminal, wie die Antwort auf eine technische Frage zustande kam.**

Die geplante Terminalansicht zeigt den Verlauf einer Fragestellung vom ursprünglichen Ziel über Änderungen und Ausführungen bis hin zu den einzelnen Prüfungen. Als Ingenieur treffen Sie Ihre Entscheidungen in Codex. Die Terminalansicht liest dieselben Projektdaten.

> [!NOTE]
> Dieses Repository beschreibt den Entwurf und die Schnittstelle. Eine installierbare Terminalanwendung gibt es noch nicht. Um Noema schon jetzt zu nutzen, beginnen Sie mit dem Kern. [Schnellstart](https://github.com/blentry/noema/blob/main/docs/i18n/README.de.md)

## Ein Beleg im Terminal

Diese Ansichtsskizze zeigt eine Preiskorrektur. Die beiden Leistungsverläufe stammen aus früheren Simulationen. Nur die Stromrechnung wurde neu berechnet. [Vergleich mit und ohne Speicher](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  Korrigierter Tarif

  Nettoenergiekosten
    Mit Speicher     51.25
    Ohne Speicher    51.00
    Einsparung       −0.25

  completed    accepted = true
  reused = 2   work = 1
```

Die Berechnung hat die Prüfungen bestanden. Auch mit dem korrigierten Tarif kostet der Betrieb mit Speicher rund 0.25 mehr. Diese Aussage gilt nur für die vorgegebenen Leistungsverläufe und Preise.

## Ansichten und Quellen

| Ansicht | Quelle |
| --- | --- |
| Projekt und offene Fragen | `open-project` · `inspect(task=...)` |
| Änderungen und Wiederverwendung | `base` · `changes` · `work` · `reused` |
| Methoden und frühere Ergebnisse | `discover` · `history` · `explore` |
| Feste und anpassbare Entscheidungen | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| Plan und Zuordnung der Eingaben | `positionRecord` · `stageInput` · `inputValues` |
| Nachweise für Aktivitäten und Aussagen | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| Zurückgezogene Revisionen und neue Nachweise | `impact` · `recheck` · `current_decisions` |

## Ergebnisse einordnen

| Eintrag | Bedeutung |
| --- | --- |
| `ready` | Der Plan hat die Machbarkeitsprüfung bestanden. Die Ausführung kann noch ausstehen. |
| `partial` | Unabhängige Teilergebnisse liegen vor. Die ursprüngliche Frage ist noch offen. |
| `waiting / limit` | Prüfen Sie, ob eine Übergabe oder eine Aktion aussteht oder das Budget erschöpft ist. |
| `completed` | Der Lauf ist beendet. Prüfen Sie die Kontrollergebnisse und die dokumentierte Abnahmeentscheidung. |
| `accepted: true` | Die angegebenen Anforderungen sind im dokumentierten Geltungsbereich erfüllt. |
| `accepted: null` | Die Gesamtbewertung steht noch aus. Einzelne Aussagen können bereits belegt sein. |

Ein Gegenbeispiel kann eine Frage entscheiden. Die Terminalansicht soll die Antwort zusammen mit den Nachweisen und deren Geltungsbereich anzeigen. Sie soll auch Widersprüche und fehlende Informationen kenntlich machen und frühere Beobachtungen von neuen Aktivitäten unterscheiden.

## Schnittstellenvertrag

- Verwenden Sie denselben Arbeitsbereich und dieselbe Bibliothek wie Codex. Geben Sie bei jedem Aufruf in `project_root` einen absoluten Pfad an. Die Projekte haben unterschiedliche UUIDs.
- Fixieren Sie den ausgewählten Beleg. Verfolgen Sie mit `inspect(receipt=..., view="records")` die Einträge in `rounds` bis zu den tatsächlichen Plänen und Ausführungen in `plans` und `executions`. Zeigen Sie `coverage` getrennt von der Abnahmeentscheidung an.
- Vergleichen Sie mit `current=true` die Werte von `then` und `now` für jede Ausführung in `recheck`. Die ursprünglichen Bewertungen und die vollständigen IRIs der Materialien sollen sichtbar bleiben.
- Überlassen Sie Planung, Wiederaufnahme, dauerhafte Speicherung und Bewertung der Nachweise dem Kern. Die Terminalansicht zeigt dem Ingenieur die Übergaben und offenen Fragen an.

[Architektur](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [MCP-Referenz](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Leitfaden für Komponentenautoren](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [Nachweise](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
