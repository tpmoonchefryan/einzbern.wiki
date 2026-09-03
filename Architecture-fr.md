# Architecture

[简体中文](Architecture) · [English](Architecture-en) · [日本語](Architecture-ja) · [한국어](Architecture-ko) · Français

Cinq couches, de bas en haut. Les basses sont gelées ; les hautes sont inertes par défaut.

```mermaid
flowchart LR
    subgraph P2["P2 · protocole V1 gelé"]
        WM[work-model-v1]
        KM[knowledge-model-v1]
        EX[exchange-v1]
        XT[extensions : dépendance · conférence<br/>affectation · gate de décision]
    end
    subgraph P3["P3 · moteur natif fichiers"]
        EV[journal d'événements chaîné par hash]
        LS[bail écrivain unique + déclaration de reprise]
        VW[vues déterministes]
    end
    subgraph P47["P4-P7 · couches de capacités"]
        KC[cœur de connaissances]
        PF[profil et persona]
        CR[routeur de contexte]
        CM[modes de compatibilité]
    end
    subgraph P6["P6/P6B · adaptateurs d'hôte"]
        CX[adaptateur Codex]
        CL[adaptateur Claude Code]
    end
    REL[P8 · jeu de publication reproductible]
    P2 --> P3 --> P47 --> P6
    P3 --> REL
    P47 --> REL
```

## Ce que gouverne chaque couche

| Couche | Portée | Propriété clé |
| :--- | :--- | :--- |
| **P2 protocole** | Modèle de travail, modèle de connaissances, format d'échange | Additif seulement. `work-model-v1` est gelé ; chaque extension s'enregistre elle-même et ne touche pas un schéma accepté. |
| **P3 moteur** | Chaîne d'événements, bail, vues | Uniquement des fichiers. Un écrivain par workspace ; un concurrent échoue en fermeture et réessaie. |
| **P4-P7 capacités** | Cœur de connaissances, profil, routeur de contexte, modes de compatibilité | Construites sur le moteur, sans jamais écrire de fichiers en le contournant. |
| **P6/P6B hôtes** | Adaptateurs Claude Code et Codex | Inertes par défaut ; une étape d'activation explicitement approuvée est requise, et elle est révocable. |
| **P8 publication** | Jeu d'artefacts reproductible | Reconstruit et comparé octet par octet par `pnpm verify:p8`. |

## La chaîne d'événements

Chaque modification d'un workspace est un événement portant `priorHash`, `payloadHash` et `eventHash`. Modifiez une entrée de l'historique et tous les hash suivants cessent de correspondre ; la relecture refuse.

La chaîne est en ajout seul et il n'y a pas de compactage. Une conséquence en découle directement : **la chaîne a un plafond de volume**, voir [Limites connues](Known-Limits-fr).

Les écritures utilisent le CAS : chacune déclare la version sur laquelle elle se base (`--expected-version`), et une divergence est refusée.

## Forme du stockage

Les événements sont stockés en NDJSON dans des segments roulés à l'octet, avec des index annexes (index de segments, index d'étiquettes, index temporel, manifeste). Les lectures passent par un instantané plus une relecture de queue, et non par une relecture intégrale à chaque fois.

Les plafonds de segment et les intervalles d'instantané sont configurables, pas des constantes en dur.

## L'inertie est le défaut

> [!IMPORTANT]
> Un adaptateur d'hôte ne fait strictement rien après installation, jusqu'à ce que quelqu'un approuve explicitement l'activation. Codex exige en plus que chaque définition de hook précise soit approuvée une par une. Installer n'équivaut jamais à activer.

Cette couche est couverte par 13 critères de preuve d'inertie, voir [Critères et gates](Criteria-and-Gates-fr).

## Il n'y a qu'un seul transport

La CLI est le seul transport. La façade MCP ajoutée en `v0.6.0` a été retirée en `v0.11.18`, et `scripts/tcrn-workflow-mcp.mjs` n'est plus dans l'arbre. Toute consigne nommant ce fichier décrit un fichier qui n'existe pas.
