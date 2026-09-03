# Limites connues

[简体中文](Known-Limits) · [English](Known-Limits-en) · [日本語](Known-Limits-ja) · [한국어](Known-Limits-ko) · Français

Ce sont des décisions de conception et des frontières mesurées, pas une liste de tâches.

## Topologie et volume des workspaces

| Limite | Détail |
| :--- | :--- |
| **Un écrivain par workspace** | Chaque modification est sérialisée sur un bail à l'intérieur de l'arbre de contrôle du workspace ; un concurrent échoue en fermeture et réessaie. Le parallélisme se situe au-dessus de la couche de stockage : plusieurs workspaces, pas plusieurs écrivains. |
| **Partitionner par projet ou Initiative** | Un workspace ralentit à partir de quelques milliers d'événements, et une commande unique franchit la seconde vers 6 600 (extrapolation sur Apple M3 ; échantillons bruts dans `docs/verification/2026-07-20-event-chain-ceiling-samples.json`). Les lectures paient le même coût que les écritures, et la chaîne n'a pas de compactage. Un workspace partagé par toute une organisation est exactement la forme que cette conception pénalise. |
| **`export` est tout ou rien** | Il refuse tout ce dont la forme canonique dépasse 1 Mio (`INPUT_OVERSIZED`). Lisez une grande chaîne avec les verbes de pagination. |
| **Plusieurs workspaces parallèles est une forme supportée** | Rien ne les enregistre ni ne les découvre. Chacun est un domaine indépendant à écrivain unique, et ils peuvent partager un même clone du framework et une même racine de confiance. |

## Sauvegarde et portabilité

| Limite | Détail |
| :--- | :--- |
| **Reprise vers le chemin d'origine uniquement** | Cinq identités racines sont épinglées à l'init et revérifiées à chaque résolution (`WORKSPACE_SCHEMA_INVALID`). Sauvegardez où vous voulez ; restaurez sur place. |
| **L'arbre de contrôle se restaure d'un bloc** | Les magasins de connaissances et d'artefacts sont liés à l'empreinte de haute eau de la chaîne d'événements ; en restaurer un seul le rend inutilisable (`KNOWLEDGE_HIGH_WATER_MISMATCH`). |
| **git est un témoin d'intégrité, pas un outil de reprise** | git ne peut pas reconstruire les répertoires vides dont les magasins ont besoin. La vraie reprise passe par le manifeste d'instantané. |
| **Ne copiez jamais des fichiers de magasin entre workspaces** | Chaque magasin est lié à l'historique de son propre workspace. Le transfert entre workspaces n'a aujourd'hui qu'une surface de planification : `exchange-plan`, `exchange-dry-run` et `exchange-validate` existent ; le verbe d'exécution, non. |

## Relocalisation

La famille de relocalisation (`relocation-plan` / `inspect` / `vacate` / `adopt` / `abort`) est la **seule** manière légitime pour un workspace gouverné de changer de machine. Le moteur épingle cinq racines absolues, si bien qu'une copie identique à l'octet à tout autre chemin est refusée par les trois verbes de lecture — déplacer les octets sans déplacer le lien produit un arbre illisible, et non une seconde autorité vivante.

Trois propriétés sont régulièrement surestimées et doivent être prises telles quelles :

> [!WARNING]
> - C'est une **autorisation, pas une authentification**. Rien ne prouve qui a lancé la commande.
> - Le registre est **supprimable**, et aucun test d'un seul côté ne peut virer au rouge là-dessus. Détecter une divergence est une capacité de la contrepartie, pas du moteur.
> - Un `relocation-abort` **après** que la destination a adopté n'est pas un retour en arrière : c'est une divergence, produite avec des verbes légaux et sans octet endommagé.

Le registre a un plafond de 16 entrées, consommées par tentative, sans verbe de compactage. Une entrée d'adoption n'est écrite que dans la copie de destination et n'est jamais renvoyée. Les longueurs de registre des deux côtés sont donc *censées* différer : n'écrivez jamais un prédicat de clôture comparant des longueurs de registre. « Revenir en arrière » coûte un nouveau saut, pas une annulation.

La discussion complète est dans `docs/adr/0003-workspace-relocation.md` du dépôt. Lisez sa section « quatre plafonds » plutôt qu'un résumé.

## Ce que cela ne gouverne pas

- **L'arbre source de votre produit.** Le bail à écrivain unique gouverne la chaîne d'événements du workspace. Deux Agents modifiant `src/foo.ts` en même temps ne sont protégés par rien ici.
- **La chaîne d'approvisionnement de votre produit.** Le guard réseau couvre le processus qui exécute les commandes de projet P1. Le shell de votre Agent et le build de votre produit sont en dehors. Zéro dépendance d'exécution est une propriété de **ce framework**, pas de ce que vous construisez avec.
- **La justesse de votre code.** Le registre des critères garantit qu'une capacité **déclarée** conserve une preuve exécutable, et qu'une surenchère fait échouer le build. Il ne peut pas vous dire si l'ensemble des déclarations a été bien choisi. Ce que l'on revendique relève irréductiblement du jugement humain.
- **Identité et temps.** L'attestation d'acteur enregistre l'identifiant d'acteur **déclaré**, pas un identifiant authentifié. La chaîne prouve l'ordre, pas la vérité de l'horloge murale. Elle détecte les altérations en son sein, mais elle n'est pas ancrée hors du système de fichiers où elle vit.
