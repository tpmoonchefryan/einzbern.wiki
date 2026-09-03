# Critères et gates

[简体中文](Criteria-and-Gates) · [English](Criteria-and-Gates-en) · [日本語](Criteria-and-Gates-ja) · [한국어](Criteria-and-Gates-ko) · Français

Trois niveaux, gouvernant des choses différentes.

| Niveau | Ce que c'est | Nombre |
| :--- | :--- | ---: |
| Critères | Entrées de `verification-map.yaml`, chacune liée à un code de raison observable | 122 |
| Gates P1 | Les vérifications que `pnpm verify:p1` exécute en séquence | 24 |
| Groupes d'acceptation | Les gates dont dépend le passage d'un travail à `done` | 9 |

## Les 122 critères

| Catégorie | Nombre | Portée |
| :--- | ---: | :--- |
| `framework-hygiene` | 20 | L'ordre propre au dépôt : liste blanche, format, historique, dépendances |
| `inertness-proof` | 13 | Qu'un adaptateur d'hôte ne fait vraiment rien avant approbation |
| `runtime-capability` | 89 | Ce que le moteur fait réellement |

Chaque critère porte `command`, `expectedReasonCode`, `fixturePaths`, `fixtureDigest`, et une **jambe rouge**.

La jambe rouge énonce quel changement fait virer ce critère au rouge, et cet échec a réellement été observé. **Les 122 en portent une.** Un critère qui ne peut pas virer au rouge ne démontre rien : c'est la même chose que de ne pas avoir le critère.

Le `fixtureDigest` d'un critère est l'empreinte agrégée des fichiers dont il dépend. Si l'un d'eux change, l'empreinte ne correspond plus et `VERIFICATION_MAP_DIGEST_MISMATCH` vire au rouge. C'est l'implémentation machine de « changez la portée et vous devez re-démontrer ».

## Les 24 gates P1

`pnpm verify:p1` exécute, dans l'ordre :

```
format-check  lint  typecheck  build  test  portal  test-trust
archive  sbom  licenses  vulnerabilities  source
no-sibling-dependency  lifecycle  offline  governance
workspace  privacy  roots  ci  verification-map  history  budget  links
```

Le moindre imprévu arrête la passe ; elle ne continue pas.

## Les neuf groupes d'acceptation

Pour qu'un travail atteigne `done`, ces neuf-là sont le critère :

| Groupe | Commande | Dépôt |
| :--- | :--- | :--- |
| `engine-suite` | `pnpm test` | workflow |
| `engine-p1` | `pnpm verify:p1` | workflow |
| `engine-guards` | `pnpm guard-check` | workflow |
| `engine-release` | `node scripts/push-gate.mjs` | workflow |
| `helper-suite` | `pnpm test` | helper |
| `helper-release` | `pnpm push-gate` | helper |
| `platform-layout` | `platform-doctor` | conteneur de plateforme |
| `chain-validate` | `validate` par partition | conteneur de chaîne |
| `product-gates` | `pnpm verify` | dépôt produit |

Les quatre premiers s'incluent mutuellement : `engine-release` exécute en interne `engine-p1`, `engine-guards` et `verify:p8`, et `engine-p1` exécute `engine-suite`. Les enchaîner tous duplique le travail. L'inclusion est écrite dans `scripts/policy/gate-containment.json` comme une déclaration lisible par machine, pas comme un commentaire.

> [!NOTE]
> « Les gates sont passés » désigne ces neuf groupes nommés, jamais les tests auxquels l'auteur s'intéressait par hasard. Un changement inter-dépôts a laissé le `verify` propre à un dépôt au rouge pendant une journée entière, précisément parce que seul le gate que son auteur surveillait avait été exécuté.

## Les guards

```sh
pnpm guard-check
```

Il supprime ou casse chacun des 61 guards enregistrés dans les sources, un à la fois, et exige que le test couvrant ce guard vire au rouge. Les 61 doivent virer au rouge pour que la passe soit validée.

> [!CAUTION]
> `guard-check` modifie réellement l'arbre de travail. Traitez-le comme une opération exclusive : ne le lancez pas en parallèle d'autres gates, et n'éditez pas de fichiers ni ne faites de `git checkout` pendant son exécution, sinon le résultat obtenu est faux.

## D'où vient chaque chiffre

Les chiffres de ces pages ne sont jamais repris ; ils sont mesurés. Les commandes qui les produisent :

| Chiffre | Source de vérité |
| :--- | :--- |
| Nombre de gates P1 | `P1_TASKS.length` dans `scripts/p1-sequence.mjs` |
| Nombre et répartition des critères | `claims` dans `verification-map.yaml`, groupés par `category` |
| Nombre de guards | `scripts/policy/guard-registry.json` |
| Nombre de fichiers de test | `git ls-files 'tests/*.test.mjs'` |
| Nombre de verbes CLI | `node scripts/tcrn-workflow.mjs commands` |
| Nombre de dépendances d'exécution | `dependencies` et `optionalDependencies` dans `package.json` |

## Durée d'une passe

Les neuf groupes en séquence prennent environ 31 minutes. En utilisant l'inclusion pour n'exécuter que les quatre gates de tête, environ 17 à 20 minutes.

Des mesures répétées du même commit sur la même machine ont donné entre 490 et 653 secondes, soit un écart de 163 secondes. **Une seule lecture d'horloge ne suffit pas à juger un changement de performance** ; comparez les temps par étape à l'intérieur d'une même passe.
