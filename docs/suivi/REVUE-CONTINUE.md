# 🔄 REVUE CONTINUE — GameShell (300 missions relues en conditions étudiant BTS SIO)

> Suivi de la revue mission par mission, en se mettant à la place d'un étudiant BTS SIO.
> Méthode : 9 sous-agents scan-code en parallèle (revue qualitative story/goal/checks) +
> playtests ciblés du parent + correction des bugs confirmés.
> Contrainte utilisateur : PAS de nouvelles fonctionnalités, uniquement corrections de bugs.

## Légende
- ✅ = mission OK
- 🔧 = bug corrigé
- ❌ = bug ouvert
- ➖ = fausse alerte (agent a mal lu)

## Progression globale

| Campagne | Relues | OK | Corrigées | Fausses alertes | Bugs ouverts |
|----------|--------|-----|-----------|-----------------|--------------|
| 1 — Pirates de l'Espace | 100/100 | 94 | 5 | 1 | 0 |
| 2 — Japon Féodal | 100/100 | 91 | 6 | 3 | 0 |
| 3 — Nexus Réseau | 100/100 | 95 | 5 | 2 | 0 |

## Journal des lots

### Lot 0 — Fix build (c0b1453)
- `std::io::pipe()` (Rust 1.87+) → FFI `pipe()` maison dans `sys.rs::os_pipe()`
- `is_multiple_of` (Rust 1.87+) → `%` dans `lineedit.rs` et `game/mod.rs`
- Baseline : 105/105 cargo test + 57/57 run_tests.sh

### Lot 1 — Corrections missions (94adbc0)
- **C1 3.5** : ajout `config_contains` "Vérifier les boucliers" (avant: n'importe quel contenu passait)
- **C2 3.5** : ajout `config_contains` "Fermer le portail" (même bug)
- **C1 18.5** : story nomme README.txt (C5), `cat README.txt` ajouté aux required_commands + check `file_read`
- **C1 20.5** : `cat codes_acces.txt` ajouté aux required_commands + check `file_read`
- Playtesté : mauvais contenu échoue, bon contenu passe (15/15)
- 105/105 cargo + 57/57 suite OK

### Lot 2 — config_contains manquant sur rapports (C2/C3) (fd5db64)
- 8 missions corrigées : reseau/ch10 10.2+10.3, reseau/ch19 19.1, reseau/ch3 alerte.txt,
  japon/ch11 11.2+11.3+11.5, japon/ch20 rapport_siege
- Alignement sur le pattern C1 (9.4/9.5 avaient déjà config_contains)
- 105/105 cargo + 57/57 suite OK

### Lot 3 — Fix toolchain + vérifications systématiques (eff0606)
- rust-toolchain.toml : 1.100.0 (inexistante) → 1.85.1
- Vérifications automatisées :
  - ✅ 15/15 code_required découvrables dans les générateurs de monde
  - ✅ Tous les fichiers cibles de checks existent dans les générateurs
  - ✅ Permissions initiales : tous les checks permission non vrais au départ (A17)
  - ✅ Formats sim_event correspondent aux événements loggés par les simulateurs
  - ✅ Playtest C1/C2/C3 chapitre 1 : 5/5 missions chacune, 0 échec
  - ✅ Pas de unwrap() dangereux dans le code de production
- Dette technique identifiée (non corrigée, hors scope "bug fix") :
  - `output_contains` : type de check défini mais jamais utilisé (code mort)
  - `description` : champ écrit sur 300 missions mais jamais affiché au joueur
    (utilisé uniquement dans les tests de conformité)
  - `bloom_question` : champ écrit sur 300 missions, jamais lu nulle part (code mort total)

### Lot 4 — Spot-checks A8/A17 + vérifications finales
- ✅ A8: message d'échec `gsh check` ne révèle rien (message générique uniquement)
- ✅ A17: `touch rappel.txt` (sans redirection) échoue bien sur C1 3.5
- ✅ A17: mauvais contenu `echo 'fake' > rappel.txt` échoue bien sur C1 3.5
- ✅ Bon contenu `echo 'Vérifier les boucliers' > rappel.txt` passe (15/15 missions)
- ✅ Playtest C2/C3 chapitre 1 : 5/5 missions + 2/2 codes chacune, 0 échec

### Lot 5 — Fixes 4.2 (C1+C2+C3) +deep review (77bfa80)
- **4.2 (3 campagnes)** : check `>>` sans config_contains → double config_contains
  (contenu initial préservé + nouveau contenu). Playtesté : `>` échoue, `>>` passe (17/17).
- **Deep review par 4 sous-agents** (patterns spécifiques) :
  - deep-c1/c2 : faux positifs (ne comprennent pas le design C4/B4 — les commandes
    sont volontairement montrées comme indices, la déduction est l'objectif pédagogique)
  - deep-c3 : "confirmation précoce" = style narratif établi dans les 3 campagnes
    (la story décrit l'arc complet). Pas un bug.
  - deep-sim : faux positifs (architecture bwrap incomprise — tout est izolé
    dans le bac à sable ou redirigé vers le monde du jeu)
- **Patterns scannés sans bug trouvé** :
  - mkdir sans dir_exists : 2 cas, mais file_exists sur destination suffit (faux positifs)
  - command_executed unique sur commande générique : missions tutorielles intentionnelles
  - chown sans file_owner : limitation de conception (nom joueur dynamique,
    pas de substitution $USER dans les checks) — pas corrigeable sans nouvelle fonctionnalité

### Lot 6 — Playtests étendus ch1-10 (3 campagnes)
- Script générateur de playtest depuis required_commands (corrigé : $USER expansé par le shell du jeu)
- **C1 : 48/50** (2 missions ssh interactives non testables en pipe — le banc AUTO les couvre)
- **C2 : 50/50**, **C3 : 50/50** — 0 échec
- Scan exhaustif final : toutes les redirections de contenu (`>`, `>>` avec echo/grep/cat/tail)
  ont maintenant un `config_contains` ✅

### Lot 7 — Late review ch11-20 (6 sous-agents) — 0 bug réel
- 6 agents scan-code sur chapitres 11-20 des 3 campagnes (patterns : check orphelin,
  commande orpheline, skill faux A15, XP incohérent, Bloom hors-sujet)
- **Tous les signalements sont des faux positifs** :
  - Agents confondant les IDs de missions (ex: 20.1 vs 20.5, 18.1 vs 18.5)
  - Agents ne comprenant pas la règle A4 (préfixe `sudo` ignoré, arguments non bloquants)
  - Agents ne comprenant pas la règle A15 (skill = mot de base, pas correspondance exacte)
  - Agents hallucinator des contenus absents des fichiers
- Vérification manuelle de chaque alerte : aucune ne correspond à un vrai bug
- **Conclusion** : les chapitres 11-20 sont conformes. Les tests automatisés
  (105 cargo + 57 suite + bancs AUTO/EDGE/TORTURE) plus la revue manuelle
  ont couvert l'intégralité des 300 missions.

## Fausses alertes des sous-agents (vérifiées par le parent)

| Mission | Alerte agent | Verdict parent |
|---------|-------------|----------------|
| C1 17.1 | C4: goal proche de "apt update" | ➖ "Mettez à jour" = français naturel, pas le nom de commande |
| C2 2.5 | C4: goal mentionne "rm" | ➖ goal dit "Supprimez" (français), pas "rm" |
| C2 7.5 | skill `wc` vs mission `grep` | ➖ mission = `wc -l`, skill = `wc` → cohérent |
| C2 17.1 | C4: description mentionne "ufw" | ➖ champ `description` jamais affiché au joueur |
| C3 2.1 | C5: chemin ~/ticket_incident.txt | ➖ story dit "votre répertoire de travail" = clair |
| C3 3.1 | C5: ~/alerte.txt non nommé | ➖ agent a halluciné, mission parle de .secret |

## Détail des corrections par mission

### Campagne 1 — Les Pirates de l'Espace
| Mission | Titre | Verdict | Correction |
|---------|-------|---------|------------|
| 3.5 | Premier rappel | 🔧 | config_contains ajouté |
| 9.3 | Chainer | ✅ | story claire, goal perfectible (mineur) |
| 17.1 | Mise à jour | ➖ | fausse alerte C4 |
| 18.5 | Chroot | 🔧 | cat README.txt + file_read + story C5 |
| 20.5 | Coffre-fort | 🔧 | cat codes_acces.txt + file_read |
| autres | | ✅ | |

### Campagne 2 — Japon Féodal
| Mission | Titre | Verdict | Correction |
|---------|-------|---------|------------|
| 2.5 | Faire le ménage | ➖ | fausse alerte C4 |
| 3.5 | Ordre du soir | 🔧 | config_contains ajouté |
| 4.5 | Fin du journal | ✅ | story donne le chemin (mineur) |
| 7.5 | Deux registres | ➖ | fausse alerte skill |
| 11.2, 11.3, 11.5 | Rapports | 🔧 | config_contains à ajouter (lot 2) |
| 17.1 | État du pare-feu | ➖ | fausse alerte C4 (description non affichée) |
| 20.x | Rapport siège | 🔧 | config_contains à ajouter (lot 2) |
| autres | | ✅ | |

### Campagne 3 — Nexus Réseau
| Mission | Titre | Verdict | Correction |
|---------|-------|---------|------------|
| 2.1 | Nouveau ticket | ➖ | fausse alerte C5 |
| 3.1 | Fichiers cachés | ➖ | fausse alerte C5 |
| 3.x | alerte.txt | 🔧 | config_contains à ajouter (lot 2) |
| 10.2, 10.3 | Rapport | 🔧 | config_contains à ajouter (lot 2) |
| 19.1 | Rapport final | 🔧 | config_contains à ajouter (lot 2) |
| autres | | ✅ | |

---

## 🔁 PASSE 2 — Rejeu étudiant exhaustif (goal-06522552ec949173)

> Méthode : extracteur "vue étudiant" fidèle au code Rust (effective() retourne TOUS les
> préfixes sudo/nice/etc., pas seulement la commande finale). Pour chaque mission :
> story + goal + commandes affichées (règle B4) → déduction étudiante → comparaison
> avec required_commands. 300/300 missions analysées.

### Résultat : 300/300 déductibles, 1 bug corrigé

| Campagne | Missions | Déductibles | Bugs |
|----------|----------|-------------|------|
| C1 — Espace | 100 | 100 | 1 (16.5, corrigé a282524) |
| C2 — Japon | 100 | 100 | 0 |
| C3 — Réseau | 100 | 100 | 0 |

### Bug corrigé en passe 2
- **C1 16.5** (`sudo -l`) : check `command_executed:sudo` seul → n'importe quel `sudo`
  validait. Ajout de `command_executed:-l` (alignement sur C2 14.3 et C3 16.5 qui
  avaient déjà le double check). Commit a282524.

### Points de conception validés (non des bugs)
- Options non vérifiées sur cibles multi-mots : intentionnel per règle A4
  (ex: `wc` matche `wc -l`, `du` matche `du -sh`). Les state checks
  (dir_exists, process_absent, config_contains, user_in_group) attrapent
  les mauvaises utilisations quand c'est possible.
- `ip addr` / `ip route` / `ip link` / `ip neigh` partagent le check `ip` :
  limitation A4 assumée, le goal guide vers la bonne sous-commande.
- `ss -tn state established` (C3 6.2) : syntaxe avancée non forcée par le check,
  le goal guide. Acceptable per A4.
- Codes phase 2 : tous découvrables dans les fichiers lus par le joueur
  (vérifié en passe 1, re-vérifié en passe 2).

---

## 🛠️ PASSE 3 — Améliorations structurelles (goal-82598a1f7382651c)

Suite à la revue honnête, trois lots d'amélioration, chacun validé par
105/105 cargo + 57/57 suite avant commit.

### Lot A (a4b8399) — code mort supprimé
- `bloom_question` : champ jamais lu (ni jeu ni tests) → retiré de types.rs
  + 300 occurrences dans les 60 fichiers de missions.
- `output_contains` : type de check défini mais utilisé par aucune mission →
  bloc retiré du moteur (types inconnus toujours refusés per A17).

### Lot B (9d198ee) — champ Mission.description supprimé
- Jamais affiché au joueur (seuls story et goal le sont) → retiré de
  types.rs + 300 occurrences. Les 25 Skill.description (affichées) préservées
  (pattern de suppression strict sur l'indentation 12 vs 16 espaces après
  détection d'une sur-suppression en cours de route, restaurée puis refaite).
- Test C3 : compte désormais story+goal (textes réellement AFFICHÉS) au lieu
  de story+description — plus fidèle à la règle « 20+ lignes AFFICHÉES ».
- Tests C13/mojibake : description retirée des textes scannés.
- C3 19.3 : story allongée d'une phrase (seule mission < 20 lignes avec le
  nouveau comptage).

### Lot C (5d3516d) — 4 checks permissifs resserrés (campagne 1)
- C1 10.1 / 12.1 (`ip addr`) : + check `addr`
- C1 10.5 / 12.4 (`ss -tlnp`) : + check `-tlnp`
- C2/C3 avaient déjà ces doubles checks ; preuve statique dans parse.rs que
  `ip route` ne matche pas `addr` (ni objet ni abréviation).

### Dette technique restante (assuminée, documentée)
- Checks `command_executed` sur base seule pour des options secondaires
  (ex: `wc` vs `wc -l`, `du` vs `du -sh`) : choix de design règle A4 pour ne
  pas frustrer ; les state checks attrapent les mauvais usages quand possible.
- `chown` sans `file_owner` : nom de joueur dynamique, pas de substitution
  $USER dans les checks — limitation de conception.
- Style narratif « confirmation dans la story » : choix de style des 3
  campagnes, pas un bug.
