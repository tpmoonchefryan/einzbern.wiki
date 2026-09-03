# Chaîne de confiance et publications

[简体中文](Trust-and-Releases) · [English](Trust-and-Releases-en) · [日本語](Trust-and-Releases-ja) · [한국어](Trust-and-Releases-ko) · Français

## Une vérification manuelle, puis un refus automatique

Les utilisateurs extérieurs n'exécutent pas directement une version téléchargée. Ils passent d'abord par `tcrn-workflow-helper`, un amorceur d'un seul fichier, sans dépendance.

```sh
shasum -a 256 bootstrap/trusted-bootstrap.mjs
# ee61a092b96b16ca1207d5a259a493b4ab3354d1aba52cc6536dd1a474dd8d1b
```

Cette empreinte est publiée à trois endroits : le README de l'amorceur, son `SECURITY.md`, et les notes de version GitHub. Une fois ce seul fichier vérifié, les octets de version acceptés sont décidés par la cryptographie et non par une personne.

> [!IMPORTANT]
> Il n'y a pas de `--force`, parce que l'option n'existe pas. Ce n'est ni un commutateur désactivé par défaut, ni une opération dangereuse derrière une confirmation. Elle est absente du programme.

## Ce qu'est le lien

La version acceptée de Workflow est épinglée par cinq éléments à la fois : URL du dépôt, version, commit, objet d'arbre et objet d'étiquette annotée, tous vérifiés contre un vrai clone Git. Les identifiants d'objets Git sont des empreintes de contenu, donc le lien s'authentifie lui-même.

Les empreintes de l'archive et de la provenance acceptées sont compilées dans l'amorceur lui-même. Toute autre archive échoue en fermeture avec `IDENTITY_MISMATCH`. Chaque amorceur n'accepte qu'une seule archive, donc une version antérieure échoue elle aussi à la comparaison : c'est cela, l'anti-retour en arrière.

## La publication est une étape distincte

> [!CAUTION]
> Tous les tests locaux au vert ne signifie **pas** que cela peut sortir. Push, étiquetage, déploiement, publication, diffusion externe et revendication d'un compte tiers réel sont chacun une étape indépendante, jamais déduite des tests locaux.

Une version est une étiquette annotée immuable accompagnée d'un jeu d'artefacts reproductible (archive de sources canonique, SBOM, provenance, sommes de contrôle, notes de version), reconstruit et comparé octet par octet par `pnpm verify:p8`.

## Ce que protège l'amorceur

| Garantie | Comment |
| :--- | :--- |
| **Artefacts reproductibles** | La CI reconstruit l'archive de compétence, l'archive de sources et le SBOM depuis un clone propre et affirme que les empreintes correspondent à celles publiées |
| **Défense contre les archives hostiles** | Traversée de chemin, chemins absolus, caractères de contrôle, chemins non NFC, doublons et collisions de casse, liens, fichiers spéciaux, altération d'empreinte par entrée, plafonds d'entrées et d'octets — tout est refusé avant l'extraction |
| **L'environnement réel n'est jamais touché** | Les opérations d'installation n'opèrent qu'à l'intérieur de racines jetables `tcrn-helper-test-*` ; tout chemin comportant un composant `.claude` ou `.codex` est refusé avec `LIVE_LOCATION_FORBIDDEN` avant même de sonder le système de fichiers |
| **Cycle de vie transactionnel** | Chaque modification est une transaction préparée et journalisée dont la reprise après incident est prouvée par une injection réelle de `SIGKILL` ; une opération échouée laisse l'état antérieur identique à l'octet près |

## Versions actuellement acceptées

Workflow `1.0.1`, amorceur `1.0.1`, l'amorceur prenant en charge exactement Workflow `v1.0.1`.

Le registre complet des versions est dans le `CHANGELOG.md` du dépôt.
