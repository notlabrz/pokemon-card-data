# Pokemon Card Data

Base de données de cartes Pokemon TCG pour applications de suivi de collection.

## Sources

Les données sont aspirées depuis [TCGdex](https://tcgdex.dev) et normalisées selon un schéma personnalisé.

## Structure

```
data/
├── sets/
│   ├── index.json              # Liste de tous les sets (chargement initial)
│   ├── {setId}-{lang}.json     # Cartes d'un set dans une langue
├── print-groups/
│   └── index.json              # Mapping cross-langue (EN ↔ FR)
└── search/
    └── index.json              # Index de recherche multilingue
```

## Langues couvertes

- 🇬🇧 EN — Anglais (~150 sets)
- 🇫🇷 FR — Français (~150 sets)
- 🇯🇵 JA — Japonais (~150 sets, sets indépendants)

## Utilisation via CDN (jsDelivr)

```js
// Liste des sets
const sets = await fetch('https://cdn.jsdelivr.net/gh/[user]/pokemon-card-data@latest/data/sets/index.json').then(r => r.json());

// Cartes d'un set spécifique
const baseSet = await fetch('https://cdn.jsdelivr.net/gh/[user]/pokemon-card-data@latest/data/sets/base1-en.json').then(r => r.json());

// Print groups (lien EN ↔ FR)
const groups = await fetch('https://cdn.jsdelivr.net/gh/[user]/pokemon-card-data@latest/data/print-groups/index.json').then(r => r.json());
```

## Mises à jour

Les données sont régénérées via le script `ingest-full.mjs` (voir repo principal de l'app).

## Licence

Les données originales appartiennent à The Pokémon Company / Nintendo. Cette base est mise à disposition à des fins de suivi de collection personnel uniquement.
