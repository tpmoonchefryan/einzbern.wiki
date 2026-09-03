# Référence des commandes

[简体中文](Command-Reference) · [English](Command-Reference-en) · [日本語](Command-Reference-ja) · [한국어](Command-Reference-ko) · Français

> [!IMPORTANT]
> La liste faisant autorité n'est pas sur cette page. C'est ce que produit `commands`.

```sh
node scripts/tcrn-workflow.mjs commands
```

Elle produit le catalogue de commandes stable à l'octet : chaque verbe, chaque drapeau, le type de valeur de chaque drapeau, si le verbe écrit, et sa disponibilité. La documentation peut prendre du retard sur le code ; ce catalogue, non. Lire le nom d'un verbe dans un document et en déduire ses drapeaux est la manière standard d'écrire une commande qui n'a jamais été valide.

Pour un verbe en particulier :

```sh
node scripts/tcrn-workflow.mjs <verbe> --help
```

## Volume

137 verbes, dont **65 écrivent** et 72 sont en lecture seule. Le catalogue indique le `mutates` de chaque verbe.

> [!WARNING]
> Sondez avec des lectures, jamais avec des écritures. Lancer un verbe mutant sur une chaîne vivante « pour voir ce qu'il fait » n'est pas de l'exploration : les transitions terminales ne reviennent pas. Si un verbe mutant doit vraiment être exercé, faites-le dans un workspace jetable, puis jetez-le.

## Par usage

| Usage | Famille de verbes | Nombre |
| :--- | :--- | ---: |
| Enregistrements de travail | `work-*` (create / list / show / annotate / transition / batch / draft / delete) | 8 |
| Connaissances | `knowledge-*` (create / list / body / promote / retire / rebase / freshness …) | 16 |
| Conférences et gates de décision | `conference-*`, `gate-*` | 11 |
| Adaptateur Claude Code | `claude-adapter-*` | 15 |
| Adaptateur neutre vis-à-vis de l'hôte | `adapter-*` | 12 |
| Persona et profil | `persona-*`, `profile-*` | 12 |
| Migration et relocalisation de workspace | `migration-*`, `relocation-*` | 9 |
| Artefacts et instantanés | `artifact-*`, `snapshot-*` | 9 |
| Réglages | `settings-*`, `machine-settings-*`, `storage-*` | 8 |
| Projets | `project-*` | 4 |
| Plans de modèle | `model-plan-*` | 5 |
| Compatibilité et échange | `compatibility-*`, `exchange-*` | 7 |
| Baux | `lease-*` | 3 |
| Autres | `commands`, `init`, `export`, `event-list`, `status`, `validate` … | le reste |

## Trois disciplines

**Lire la version, puis écrire immédiatement.** Chaque verbe mutant prend `--expected-version`. N'intercalez rien entre la lecture de la version et l'émission de l'écriture, sinon vous écrivez contre une valeur périmée et l'écriture est refusée.

**Le graphe d'états ne saute pas.** Un enregistrement existant parcourt `planned → ready → active → done`. Pour qu'un nouvel enregistrement démarre en cours, utilisez `work-create --status active` plutôt que d'essayer de sauter de `planned` à `active` : le moteur renvoie `INVALID_TRANSITION`.

**N'utilisez pas `export` sur une grande chaîne.** C'est tout ou rien, et tout ce dont la forme canonique dépasse 1 Mio est refusé (`INPUT_OVERSIZED`). Paginez plutôt : `work-list`, `event-list`, `conference-position-list`, `conference-minutes-list`. `event-list` renvoie textuellement les trois hash de chaque événement, de sorte qu'un consommateur peut re-dériver la chaîne entière page par page.

## Ce que le catalogue ne porte pas

Le catalogue liste les drapeaux et leurs types de valeur, mais pas leurs **valeurs légales**. Celles-ci se lisent dans les sources. Les transitions de statut en sont un cas : `planned → ready → active → done` est le chemin d'un enregistrement qui existe déjà, tandis que `work-create --status` fixe directement l'état de naissance — un élément déjà en cours démarre donc à `ready` ou `active` plutôt que d'y être conduit pas à pas.
