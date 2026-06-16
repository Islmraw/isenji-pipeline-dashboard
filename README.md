# Isenji Pipeline Dashboard

> Dashboard analytique mono-fichier, design HUD sci-fi, connecté directement à l'API Notion. Conçu par **[Isenji](https://isenji.fr)**, conseil en automatisation IA.

## Description

Un **unique fichier `index.html`** (aucun build, ouvrez-le dans le navigateur) qui visualise en temps réel un pipeline commercial B2B stocké dans Notion : métriques de la semaine, entonnoir à 9 étapes, graphique d'activité et prospects chauds.

Si les clés ne sont pas renseignées, le dashboard bascule **automatiquement en mode démo** avec des prospects fictifs couvrant toutes les étapes du pipeline — parfait pour une démonstration.

## Fonctionnalités

- **KPI de la semaine** — prospects ajoutés / contactés, taux de réponse, RDV, CA généré
- **Entonnoir 9 étapes** — `À contacter → Email J0 → Relance J+3/J+7 → CHAUD/TIÈDE/FROID → RDV pris → Signé`
- **Graphique d'activité** — barres (Chart.js) regroupées par semaine
- **Colonnes prospects chauds** — CHAUD / RDV pris / Signé
- **Mode démo automatique** — données fictives quand les clés sont des placeholders

## Configuration

En haut du fichier, dans le bloc `<script>` :

```js
const CONFIG = {
  NOTION_API_KEY:    'VOTRE_CLE_ICI',
  NOTION_DATABASE_ID:'VOTRE_DATABASE_ID_ICI',
  TAUX_OUVERTURE:    0,
  REFRESH_INTERVAL:  5 * 60 * 1000
};
```

Tant que `NOTION_API_KEY` vaut `VOTRE_CLE_ICI`, le **mode démo** est actif.

> **Note** — L'appel à l'API Notion se fait côté navigateur ; en hébergement réel, prévoyez un proxy serveur pour éviter les restrictions CORS et ne pas exposer la clé.

## Technologies

- **HTML / Vanilla JS** — zéro dépendance de build
- **Notion REST API** — source de données
- **Chart.js 4** — graphiques
- **Design system HUD** — thème sombre sci-fi (violet/ambre/vert), Google Fonts (JetBrains Mono / Share Tech Mono), effets scanlines / vignette / grille

## Utilisation

Ouvrez simplement `index.html` dans un navigateur. Pour connecter vos données, renseignez `NOTION_API_KEY` et `NOTION_DATABASE_ID` dans le bloc `CONFIG`.

> **Sécurité** — Le dépôt ne contient que des **placeholders** ; aucune clé Notion réelle n'est versionnée.

## Auteur

**Isenji** — Conseil & ingénierie en automatisation IA · [isenji.fr](https://isenji.fr)
