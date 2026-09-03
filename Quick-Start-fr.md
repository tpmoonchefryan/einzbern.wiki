# Démarrage rapide

[简体中文](Quick-Start) · [English](Quick-Start-en) · [日本語](Quick-Start-ja) · [한국어](Quick-Start-ko) · Français

## Chaîne d'outils

Versions épinglées : **Node 24.16.0**, **pnpm 11.3.0**. Les scripts de cycle de vie des dépendances restent désactivés, donc l'installation n'exécute aucun code tiers.

```sh
pnpm install --offline --frozen-lockfile --ignore-scripts
```

## Laissez le framework se prouver lui-même

```sh
pnpm verify:p1
```

Cette seule commande exécute 24 gates entièrement hors ligne, et le moindre imprévu l'arrête. Le premier passage prend environ 3 minutes.

Pour voir ce qui a été démontré, lisez `verification-map.yaml` : 122 critères, chacun lié à un code de raison observable.

## Construire, puis lister les commandes

```sh
pnpm build
node scripts/tcrn-workflow.mjs commands
```

> [!IMPORTANT]
> `commands` produit le catalogue de commandes stable à l'octet : chaque verbe, chaque drapeau, le type de valeur de chaque drapeau, si le verbe écrit, et sa disponibilité. Cette sortie est la seule autorité sur ce qui existe. La documentation ne l'est pas.

## Votre premier workspace

```sh
# créer et valider
node scripts/tcrn-workflow.mjs validate --workspace <chemin>

# lire la version courante ; la prochaine écriture en a besoin
node scripts/tcrn-workflow.mjs status --workspace <chemin>

# créer un enregistrement de travail
node scripts/tcrn-workflow.mjs work-create \
  --workspace <chemin> --expected-version <la version que vous venez de lire> \
  --at <instant> --project-id <projet> --external-key <clé> \
  --kind Story --status planned --scope "<portée>"
```

`--expected-version` n'est pas une politesse, c'est le contrôle de concurrence lui-même. Si quelqu'un a écrit avant vous, votre écriture est refusée au lieu d'écraser silencieusement. L'ordre est donc toujours **lire la version, puis écrire immédiatement**, sans rien intercaler.

## Recherche

```sh
node scripts/tcrn-workflow.mjs work-list --workspace <chemin> --search "<terme>" --scope-bytes 65536
```

> [!WARNING]
> N'utilisez pas `export` sur une grande chaîne. C'est tout ou rien, et tout ce dont la forme canonique dépasse 1 Mio est refusé (`INPUT_OVERSIZED`). Paginez avec `work-list`, `event-list`, `conference-position-list` et `conference-minutes-list`.

## Les premières erreurs classiques

| Symptôme | Cause | Que faire |
| :--- | :--- | :--- |
| `INVALID_TRANSITION` | Le graphe d'états est `planned → ready → active → done` et ne saute pas | Pour créer quelque chose déjà en cours, fixez son état de naissance avec `work-create --status active` |
| Une écriture est refusée | `--expected-version` portait une valeur périmée | Relisez `status`, puis écrivez immédiatement |
| Les lectures signalent une chaîne corrompue | Vous n'exécutez peut-être pas la copie du moteur que vous croyez | Celle de l'arbre de travail et celle installée sont deux choses, souvent à des versions différentes ; vérifiez laquelle vous avez appelée |
| Les lectures de connaissances sont refusées | Toute écriture dans la chaîne fait juger les lectures de connaissances en retard | Dans un workspace actif, passer `--allow-trailing` est le cas normal, pas une panne à réparer |
