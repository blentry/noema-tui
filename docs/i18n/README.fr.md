<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Processus d’ingénierie explicites</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.fr.md">Noyau</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.fr.md">Composants</a> &nbsp; / &nbsp; <strong>Visionneuse en mode terminal</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <strong>Français</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**Une vue terminal du travail d’ingénierie explicite et de ses preuves.**

Ce dépôt définit le contrat de conception du visualiseur. Il ne fournit pas d’application installable. Le noyau Noema permet d’exécuter les processus et de consulter leurs enregistrements.

Le visualiseur présente racine choisie, révisions, types et liaisons, appels réels, questions, artefacts, vérifications et sources réutilisées. Le noyau assure exécution, stockage, reprise et évaluation des preuves.

Les questions distinguent `choice`, `fact`, `assumption` et `evidence`. État du processus, verdict et acceptation sont affichés séparément, avec les événements d’origine, conditions, conflits et références SHA-256 complètes.

Les cinq entrées sont `open_project`, `discover`, `advance`, `inspect` et `operate`. Pour `advance`, `action` vaut `start`, `resume` ou `revise`, et `mode` vaut `preview` ou `run`.

`discover` utilise `offset` et `limit` pour renvoyer des listes compactes `components` et `leads` dans un ordre déterministe, avec les informations de pagination dans `pages`. Le champ facultatif `metadata.aliases` accepte des termes de recherche multilingues. Après sélection explicite, `inspect(component=ref, libraries=[...])` renvoie la définition complète, l’IR typé et les fichiers associés. Les inspections de composant, d’exécution et d’opération sont mutuellement exclusives. Chaque page contient au plus 100 éléments. `match` décrit la requête normalisée, les descripteurs contributeurs, le rang et les filtres exacts de concept ou de relation.

`advance` renvoie par défaut une vue compacte avec des pointeurs vers le dossier complet. De petits scalaires peuvent garder leur valeur exacte, sans troncature silencieuse. `detail=true` renvoie le résultat canonique complet sans modifier l’empreinte d’idempotence. L’aperçu partage la sémantique des liaisons et du contrôle à l’exécution, sans calcul scientifique ni modification des réponses, caches ou états matériels. Il distingue entrées ou choix manquants, résultats de calcul différés et erreurs. Seule la branche choisie consomme les entrées nécessaires. Une valeur explicite invalide est une erreur, et `None` est une valeur fournie soumise au schéma.

Les méthodes typées utilisent `{"inputs":{slot:offered},"outputs":{slot:offered}}`. Après complétion par identité, les deux correspondances doivent être des bijections totales. Aucune conversion d’unité ou de protocole n’est déduite. `extract` choisit un cadre réellement terminé avec `invocation="root"` par défaut ou un chemin imbriqué enregistré, puis fixe récursivement les choix dynamiques et les sources. Ouvrir une entrée retire ensemble sa valeur par défaut et sa source. `open_methods` utilise des chemins locaux exacts, y compris les appels imbriqués, et refuse les positions numériques.

L’évaluation porte sur le cycle de vie et un audit des coûts face à du code ordinaire utilisant les mêmes sources. Elle ne comprend aucune étude de modèles payants et ne démontre aucun gain d’efficacité humaine ou d’IA.

`operate` propose `inspect_lead` pour lire une source choisie, `select_lead` pour la sélectionner explicitement comme `reference`, `method` ou `evidence`, et `recheck` pour réévaluer les preuves enregistrées sans exécution scientifique. Sources et conditions sont conservées. Les affirmations du projet destinataire exigent leur propre évaluation applicable.

Un registre SQLite local conserve exécutions, événements, questions et jugements. SHA-256 identifie les octets. Les calculs purs se réutilisent avec des contrats, entrées, code et environnement identiques. Les lectures et actions externes sont exécutées à nouveau. État physique et provenance simulée restent distincts.

## Documentation

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
