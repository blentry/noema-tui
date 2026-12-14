<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>En cours de conception</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.fr.md">Noyau</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.fr.md">Composants</a> &nbsp; / &nbsp; <strong>Visionneuse en mode terminal</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <strong>Français</strong> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**Retrouvez dans le terminal les travaux qui étayent une réponse d’ingénierie.**

La visionneuse envisagée suit une question depuis l’objectif initial jusqu’aux contrôles individuels, en passant par les modifications et les exécutions. L’ingénieur prend ses décisions dans Codex. La visionneuse consulte les mêmes données du projet.

> [!NOTE]
> Ce dépôt décrit la conception et l’interface. L’application pour terminal n’est pas encore disponible à l’installation. Pour utiliser Noema dès maintenant, commencez par le noyau. [Démarrage rapide](https://github.com/blentry/noema/blob/main/docs/i18n/README.fr.md)

## Un reçu dans le terminal

Cette maquette illustre une correction de prix. Les deux courbes de puissance proviennent de simulations antérieures. Seule la facture a été recalculée. [Comparaison avec et sans stockage](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  Tarif révisé

  Coût net de l’énergie
    Avec stockage    51.25
    Sans stockage    51.00
    Économies        −0.25

  completed    accepted = true
  reused = 2   work = 1
```

Le calcul a passé les contrôles. Avec le tarif révisé, le stockage entraîne encore un surcoût d’environ 0.25. Cette conclusion ne vaut que pour les courbes et les prix fournis.

## Vues et sources

| Vue | Source |
| --- | --- |
| Projet et questions en suspens | `open-project` · `inspect(task=...)` |
| Modifications et réutilisation | `base` · `changes` · `work` · `reused` |
| Méthodes et résultats antérieurs | `discover` · `history` · `explore` |
| Choix fixes et ajustables | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| Plan et affectation des entrées | `positionRecord` · `stageInput` · `inputValues` |
| Éléments probants par activité et par affirmation | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| Retraits et nouveaux éléments probants | `impact` · `recheck` · `current_decisions` |

## Interpréter un résultat

| Enregistrement | Signification |
| --- | --- |
| `ready` | Le plan a passé les contrôles de faisabilité. Son exécution peut encore être en attente. |
| `partial` | Des résultats indépendants sont disponibles. La question initiale reste ouverte. |
| `waiting / limit` | Vérifiez si un passage de relais est nécessaire, si une action est en attente ou si le budget est épuisé. |
| `completed` | L’exécution est terminée. Consultez les résultats des contrôles et la décision d’acceptation. |
| `accepted: true` | Les exigences énoncées sont satisfaites dans le périmètre consigné. |
| `accepted: null` | L’évaluation globale reste en suspens. Certaines affirmations peuvent déjà être étayées. |

Un contre-exemple peut trancher une question. La visionneuse devrait présenter ensemble la réponse, les éléments probants et leur portée. Elle devrait signaler les contradictions et les informations manquantes et distinguer les observations antérieures des nouvelles activités.

## Contrat d’interface

- Utilisez le même espace de travail et la même bibliothèque que Codex. À chaque appel, indiquez un chemin absolu dans `project_root`. Chaque projet possède son propre UUID.
- Épinglez le reçu sélectionné. Avec `inspect(receipt=..., view="records")`, suivez chaque étape de `rounds` jusqu’aux plans et exécutions correspondants dans `plans` et `executions`. Affichez `coverage` séparément de la décision d’acceptation.
- Avec `current=true`, comparez `then` et `now` pour chaque exécution dans `recheck`. Gardez visibles les évaluations initiales et l’IRI complet de chaque ressource.
- Confiez au noyau la planification, la reprise, la persistance des données et l’évaluation des éléments probants. La visionneuse indique à l’ingénieur les passages de relais et les questions en suspens.

[Architecture](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [Référence MCP](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Guide de création de composants](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [Éléments probants](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
