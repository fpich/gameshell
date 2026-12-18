# 🔄 REVUE CONTINUE — GameShell (360 missions relues en conditions étudiant BTS SIO)

> Suivi de la revue mission par mission, en se mettant à la place d'un étudiant BTS SIO.
> Méthode : lire story+goal SANS regarder required_commands/checks → déduire la commande →
> vérifier que le check est atteignable → vérifier que le monde contient les fichiers nécessaires.
> Dernière mise à jour : lot build fix (c0b1453).

## Légende
- ✅ = mission OK (story claire, commande déductible, check atteignable, monde conforme)
- 🔧 = bug corrigé (détails dans la ligne)
- ❌ = bug ouvert (à corriger)
- ⏭️ = pas encore relue

## Progression globale

| Campagne | Relues | OK | Corrigées | Bugs ouverts |
|----------|--------|-----|-----------|--------------|
| 1 — Pirates de l'Espace | 0/100 | 0 | 0 | 0 |
| 2 — Japon Féodal | 0/100 | 0 | 0 | 0 |
| 3 — Nexus Réseau | 0/100 | 0 | 0 | 0 |

## Journal des lots

### Lot 0 — Fix build (c0b1453)
- `std::io::pipe()` (Rust 1.87+) → FFI `pipe()` maison dans `sys.rs::os_pipe()`
- `is_multiple_of` (Rust 1.87+) → `%` dans `lineedit.rs` et `game/mod.rs`
- Baseline : 105/105 cargo test + 57/57 run_tests.sh

### Lot 1 — Campagne 1, chapitre 1 (missions 1.1 → 1.5)
- ⏳ en cours

## Détail par mission

### Campagne 1 — Les Pirates de l'Espace

| Mission | Titre | Verdict | Notes |
|---------|-------|---------|-------|
| 1.1 | Premier contact | ⏭️ | |
| 1.2 | Lire le guide | ⏭️ | |
| 1.3 | Message de l'Amiral | ⏭️ | |
| 1.4 | Qui êtes-vous? | ⏭️ | |
| 1.5 | Heure du vaisseau | ⏭️ | |
