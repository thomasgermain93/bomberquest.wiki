# Architecture

## Vue d’ensemble
- Frontend web (React/TS)
- Mécaniques de combat et rendu des héros côté client
- Données de contenu centralisées (bestiaire, héros, etc.)

## Zones clés (indicatif)
- `src/pages/` : pages et vues
- `src/game/` : logique/rendu gameplay
- `src/data/` : source de vérité des contenus

## Règles d’évolution
- Changements ciblés (éviter les refactors massifs sans besoin)
- Chaque comportement gameplay sensible doit être traçable en issue/PR
