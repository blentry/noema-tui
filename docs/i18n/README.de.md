<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Explizite Engineering-Prozesse</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.de.md">Kern</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.de.md">Komponenten</a> &nbsp; / &nbsp; <strong>Terminalansicht</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <strong>Deutsch</strong> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**Eine Terminalansicht expliziter Engineering-Arbeit und ihrer Belege.**

Dieses Repository beschreibt den Entwurfsvertrag des Betrachters. Eine installierbare Anwendung ist nicht enthalten. Mit dem Noema-Kern lassen sich Prozesse ausführen und Aufzeichnungen lesen.

Der Betrachter zeigt gewählte Wurzel, Revisionen, Typen und Bindungen, tatsächliche Aufrufe, Fragen, Artefakte, Prüfungen und wiederverwendete Quellen. Der Kern übernimmt Ausführung, Speicherung, Wiederaufnahme und Belegbewertung.

Fragen unterscheiden `choice`, `fact`, `assumption` und `evidence`. Prozessstatus, Urteil und Akzeptanz erscheinen getrennt. Ursprüngliche Ereignisse, Bedingungen, Konflikte und vollständige SHA-256-Referenzen bleiben erhalten.

Die fünf Zugänge sind `open_project`, `discover`, `advance`, `inspect` und `operate`. Bei `advance` ist `action` gleich `start`, `resume` oder `revise` und `mode` gleich `preview` oder `run`.

`discover` liefert mit `offset` und `limit` kompakte Listen `components` und `leads` in deterministischer Reihenfolge. Seiteninformationen stehen unter `pages`. Das optionale `metadata.aliases` enthält mehrsprachige Suchbegriffe. Nach ausdrücklicher Auswahl liefert `inspect(component=ref, libraries=[...])` die vollständige Definition, typisierte IR und Materialien. Komponenten-, Lauf- und Operationsabfragen schließen sich gegenseitig aus. Eine Seite enthält höchstens 100 Einträge. `match` erläutert normalisierte Abfrage, beitragende Beschreibungsfelder, Rang sowie exakte Konzept- oder Relationsfilter.

`advance` liefert standardmäßig eine kompakte Ansicht mit Zeigern auf den vollständigen Datensatz. Kleine Skalare können ihren exakten Wert enthalten, Werte werden nicht still gekürzt. `detail=true` liefert das vollständige kanonische Ergebnis, ohne den Idempotenz-Digest zu ändern. Die Vorschau nutzt dieselbe Bindungs- und Kontrollsemantik wie die Ausführung, ohne wissenschaftlichen Code auszuführen oder Antworten, Caches oder Materialzustände zu ändern. Fehlende Eingaben oder Entscheidungen, aufgeschobene Rechenergebnisse und Fehler bleiben getrennt. Nur der gewählte Zweig verbraucht benötigte Eingaben. Explizite ungültige Werte sind Fehler, und `None` ist ein bereitgestellter Wert, der dem Schema entsprechen muss.

Typisierte Methoden verwenden `{"inputs":{slot:offered},"outputs":{slot:offered}}`. Nach Ergänzung gleichnamiger Ports müssen beide Zuordnungen vollständige Bijektionen bilden. Einheiten- oder Protokollumrechnungen werden nicht abgeleitet. `extract` wählt über `invocation="root"` als Standard oder einen aufgezeichneten verschachtelten Pfad einen tatsächlich abgeschlossenen Frame und fixiert dynamische Entscheidungen und Quellen rekursiv. Das Öffnen einer Eingabe entfernt Standardwert und Quelle zusammen. `open_methods` verwendet genaue lokale Pfade einschließlich verschachtelter Aufrufe und lehnt numerische Positionen ab.

Die Bewertung umfasst Lebenszyklusprüfungen und einen Kostenaudit gegenüber gewöhnlichem Code mit denselben Quellen. Sie enthält keine kostenpflichtige Modellstudie und belegt keine Effizienzsteigerung für Menschen oder KI.

`operate` bietet `inspect_lead` zum Lesen einer ausgewählten Quelle, `select_lead` für ihre ausdrückliche Verwendung als `reference`, `method` oder `evidence` und `recheck` zur Neubewertung aufgezeichneter Belege ohne wissenschaftliche Ausführung. Quellen und Bedingungen bleiben erhalten. Aussagen im empfangenden Projekt benötigen eine eigene anwendbare Bewertung.

Ein lokales SQLite-Protokoll speichert Läufe, Ereignisse, Fragen und Urteile. SHA-256 identifiziert die Bytes. Reine Berechnungen können bei identischen Verträgen, Eingaben, Code und Umgebung wiederverwendet werden. Lesezugriffe und externe Aktionen werden neu ausgeführt. Physischer Zustand und Simulationsherkunft bleiben getrennt.

## Dokumentation

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
