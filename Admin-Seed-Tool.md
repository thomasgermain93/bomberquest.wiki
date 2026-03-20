# Admin Seed Tool — Outil de test CLI

> **Fichier** : `scripts/admin-seed.mjs`
> **Environnement** : local uniquement (dev server `localhost:8080`)

---

## Présentation

`admin-seed.mjs` est un outil en ligne de commande pour **générer des données de test** et les injecter dans le `localStorage` du navigateur. Il permet de tester rapidement les features qui nécessitent des héros avancés (compétences, fusion, story mode) sans avoir à jouer des heures en local.

L'outil **ne modifie pas** les données Supabase — il fonctionne uniquement sur la save `localStorage` côté navigateur.

---

## Prérequis

- Node.js 18+
- Dev server tournant sur `http://localhost:8080` (via `npm run dev`)

---

## Utilisation

```bash
node scripts/admin-seed.mjs <commande> [options]
```

L'outil affiche un snippet à copier-coller dans la console du navigateur (DevTools → Console) :

```js
localStorage.setItem('bomberquest_save', '...'); location.reload();
```

---

## Commandes

### `full` — Profil complet de test *(recommandé)*

```bash
node scripts/admin-seed.mjs full
```

Génère 14 héros couvrant tous les cas de test :

| Rareté | Niveau | Ce que ça teste |
|--------|--------|-----------------|
| Rare | 1 | Skill verrouillée (unlock Lv.20) |
| Rare | 20 | Skill débloquée |
| Rare | 40 | Rare max level |
| Super Rare | 1 | 2 skills verrouillées |
| Super Rare | 20 | 1 skill dispo, 1 verrouillée |
| Super Rare | 40 | 2 skills débloquées |
| Epic | 20 | 1 skill / 3 |
| Epic | 60 | 3 skills / 3 |
| Legend | 40 | 2 skills / 4 |
| Legend | 100 | Legend max level |
| Super Legend | 80 | 4 skills / 5 |
| Common × 2 | 20 | Fusion (2× Common maxés) |

Compte : **Niveau 50**, **99 999 BomberCoins**, **5 000 Éclats universels**.

---

### `heroes` — Ajouter des héros ciblés

```bash
node scripts/admin-seed.mjs heroes --rarity <rarity> --count <n> --level <n>
```

| Option | Valeur par défaut | Description |
|--------|-------------------|-------------|
| `--rarity` | `rare` | `common`, `rare`, `super-rare`, `epic`, `legend`, `super-legend` |
| `--count` | `3` | Nombre de héros à générer |
| `--level` | Level max de la rareté | Niveau des héros générés |

**Exemples :**

```bash
# 3 Legend au niveau 80
node scripts/admin-seed.mjs heroes --rarity legend --count 3 --level 80

# 1 Super Legend maxé
node scripts/admin-seed.mjs heroes --rarity super-legend --count 1

# 5 Epic au niveau 40
node scripts/admin-seed.mjs heroes --rarity epic --count 5 --level 40
```

---

### `coins` — Définir les BomberCoins

```bash
node scripts/admin-seed.mjs coins --amount <n>
```

```bash
node scripts/admin-seed.mjs coins --amount 999999
```

---

### `level` — Définir le niveau de compte

```bash
node scripts/admin-seed.mjs level --account <n>
```

```bash
# Niveau 99 pour débloquer toutes les régions Story Mode
node scripts/admin-seed.mjs level --account 99
```

---

### `reset` — Réinitialiser la save

```bash
node scripts/admin-seed.mjs reset
```

Affiche la commande pour **effacer complètement** la save localStorage et recharger la page. Utile pour revenir à l'état initial (tutoriel).

---

### `show` — Inspecter la save actuelle

```bash
node scripts/admin-seed.mjs show
```

Affiche la commande pour **lire** la save dans la console du navigateur.

---

## Règles de déverrouillage des skills

| Skill | Niveau requis |
|-------|---------------|
| Skill 1 | Niveau 20 |
| Skill 2 | Niveau 40 |
| Skill 3 | Niveau 60 |
| Skill 4 | Niveau 80 |
| Skill 5 | Niveau 100 |

Le nombre de skills par rareté :

| Rareté | Skills max |
|--------|-----------|
| Common | 0 |
| Rare | 1 |
| Super Rare | 2 |
| Epic | 3 |
| Legend | 4 |
| Super Legend | 5 |

---

## Workflow recommandé

```bash
# 1. Lancer le dev server
npm run dev

# 2. Générer un profil complet
node scripts/admin-seed.mjs full

# 3. Copier le snippet affiché dans la console du navigateur
#    (DevTools → Console → coller → Entrée)

# 4. Le jeu recharge avec les données de test

# 5. Tester la feature

# 6. Reset si besoin
node scripts/admin-seed.mjs reset
```

---

## Notes importantes

- L'outil **écrase la save existante** — sauvegarder si nécessaire avant
- Les données injectées sont en **localStorage uniquement** ; elles n'affectent pas Supabase
- Les utilisateurs connectés : la save cloud prend le dessus au rechargement — utiliser un profil invité (non connecté) pour les tests locaux
- La clé localStorage utilisée : `bomberquest_save`
