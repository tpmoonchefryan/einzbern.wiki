# Structure du dépôt

[简体中文](Repository-Layout) · [English](Repository-Layout-en) · [日本語](Repository-Layout-ja) · [한국어](Repository-Layout-ko) · Français

| Chemin | Contenu |
| :--- | :--- |
| `packages/core/` | Moteur, adaptateurs, cœur de connaissances, profils, routeur, échange (TypeScript, vérifié par un compilateur épinglé) |
| `packages/cli/` | La CLI gouvernée, 137 verbes |
| `packages/protocol/` | Couche protocole et limites canoniques |
| `packages/mcp/` | Surface MCP en lecture seule |
| `schemas/` · `specs/` | Schémas de protocole V1 gelés et texte de spécification |
| `tests/` | La suite de preuves scellée, 133 fichiers |
| `scripts/` | Point d'entrée CLI, tâches de vérification, vérificateur de guards, générateurs d'artefacts, gates de confidentialité et de politique |
| `scripts/policy/` | Déclarations de politique lisibles par machine : liste blanche des sources, inclusion des gates, couverture documentaire, registre des guards |
| `fixtures/` | Vecteurs de protocole déterministes, corpus hostiles, références du registre d'exigences |
| `docs/` | Architecture, confiance de publication, politique de versions, notes de version |
| `verification-map.yaml` | Le registre des critères. Pour savoir ce qui est réellement démontré, commencez ici |

## Deux frontières faciles à franchir par accident

> [!CAUTION]
> **Seul le moteur peut écrire dans un arbre de contrôle.** Tout ce qui est sous `.tcrn-workflow/` est dans la forme canonique en octets du moteur. Un éditeur qui reformate à l'enregistrement, un linter, ou un Agent qui saisit un outil d'écriture de fichier brise la chaîne — et ensuite la *lecture* cesse aussi de fonctionner. Inspecter ces fichiers ne pose aucun problème ; les enregistrer, jamais. Un arbre distant n'est pas une exception : `cat >`, `sed -i` ou `rsync` via SSH est le même acte avec le même résultat.

> [!WARNING]
> **Les fichiers racine sont en liste blanche dans les deux sens.** `scripts/policy/source-allowlist.json` échoue en fermeture sur un fichier suivi mais non listé *et* sur un fichier listé mais inexistant. Ajouter un document racine implique d'ajouter son entrée dans le même changement.

## Un dépôt ne va jamais chercher dans l'arbre d'un frère

Lancer ses scripts, lire ses fichiers, ou désigner sa copie de quelque chose comme votre propre autorité : ce sont des dépendances. La direction allant du moteur vers un projet produit est explicitement interdite.

L'intégration a une autre forme : `workflow` détient l'état d'intégration sous forme de règles déclaratives — est-ce activé, quelle adresse, quel point de terminaison pour quelle action — et c'est l'Agent, seul client des deux systèmes, qui touche réellement quoi que ce soit.

Le test est de savoir si ce dépôt se comporte différemment lorsque l'autre est absent. Une citation de provenance, une chaîne de commande qu'un classificateur lit, et un outil générique pointé sur un répertoire échouent tous à ce test et ne sont donc pas des dépendances.
