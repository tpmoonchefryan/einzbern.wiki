# Questions fréquentes

[简体中文](FAQ) · [English](FAQ-en) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · Français

### En quoi est-ce différent d'un gestionnaire de tâches avec journal d'audit ?

Un gestionnaire enregistre ce qui s'est passé. Ici, on enregistre qu'une capacité *tient toujours*, et on fait échouer le build lorsqu'elle cesse de tenir. Chacun des 122 critères porte une jambe rouge mesurée nommant le changement qui le fait virer au rouge. Un gestionnaire ne refusera pas un commit parce que votre fonctionnalité est cassée.

### Pourquoi pas de base de données ?

Le workspace, ce sont des fichiers : du JSON canonique plus une chaîne de hash. Trois choses en découlent — vous pouvez l'auditer avec `cat` et `sha256sum`, les exports sont reproductibles à l'octet, et il n'y a aucun service à exploiter. Le coût est un plafond de volume, voir [Limites connues](Known-Limits-fr).

### Les Agents sont naturellement parallèles. Pourquoi n'autoriser qu'un écrivain ?

La contrainte d'écrivain unique gouverne **la chaîne d'événements d'un workspace**, pas le nombre d'Agents que vous faites tourner. La forme parallèle, c'est plusieurs workspaces, chacun un domaine indépendant à écrivain unique, partageant un clone du framework et une racine de confiance.

Sérialiser à l'intérieur d'une chaîne est le prix de la propriété « l'historique est rejouable et détecte les altérations ». Si deux écrivains ajoutent en parallèle, l'ordre chaîné par hash cesse d'être un fait unique, et ce que la chaîne peut prouver disparaît avec lui.

### Que veut dire « zéro dépendance d'exécution » ?

`dependencies` et `optionalDependencies` sont vides dans `package.json`. C'est une propriété de ce framework. Ce dont dépend le projet que vous gérez avec lui ne le concerne pas.

### Hors ligne jusqu'à quel point ?

Le mode développement installe un guard réseau au niveau du processus, et la télémétrie est nulle. Le gate de confidentialité analyse chaque octet suivi, tout l'historique git atteignable et l'archive de publication, à la recherche d'identifiants personnels et de chemins machine.

Le guard couvre le processus qui exécute les commandes de projet P1, pas le shell de votre Agent.

### Puis-je n'en utiliser qu'une partie ?

Oui. La CLI est le seul transport et les 137 verbes fonctionnent séparément. Les adaptateurs d'hôte sont inertes par défaut et ne participent en rien tant qu'ils ne sont pas activés.

### Pourquoi un statut ne peut-il pas passer de `planned` directement à `active` ?

Un enregistrement existant parcourt `planned → ready → active → done`, et sauter renvoie `INVALID_TRANSITION`. Pour qu'un nouvel enregistrement démarre en cours, `work-create --status` fixe directement l'état de naissance : ce n'est pas un contournement, c'est l'autre moitié de la même règle.

### Combien de temps prend une passe complète de gates ?

Les neuf groupes en séquence, environ 31 minutes. En utilisant l'inclusion pour n'exécuter que les quatre gates de tête, environ 17 à 20 minutes.

Des mesures répétées du même commit sur la même machine ont donné entre 490 et 653 secondes, un écart de 163 secondes — **une seule lecture d'horloge ne suffit pas à juger un changement de performance**. Comparez les temps par étape à l'intérieur d'une même passe.

### Pourquoi la documentation contredit-elle la sortie de `commands` ?

Considérez `commands` comme faisant autorité. La documentation peut prendre du retard sur le code ; le catalogue est ce que le moteur impose réellement.

### J'ai modifié la source de push-gate, un test est rouge, et je n'ai changé aucun comportement.

Les preuves de chronométrage par étape sont liées à une empreinte des sources ; une source qui a bougé sans que les preuves soient régénérées est jugée périmée. Relancez push-gate une fois pour les rafraîchir. Une modification sans effet sur le comportement — ajouter un commentaire, par exemple — ne devrait pas faire virer un critère au rouge ; si cela arrive, c'est un défaut du critère lui-même, et cela mérite un ticket.

### La même commande fonctionne à un endroit et signale un verbe absent ailleurs.

Vérifiez d'abord quelle copie du moteur vous avez exécutée. Celle de l'arbre de travail du dépôt et celle installée sont deux choses différentes, souvent à des versions différentes. « Ce verbe existe-t-il » est une question portant sur la copie que vous avez réellement appelée, et `commands` doit être posé à *celle-là*.

### La publication est-elle automatique ?

Non. Push, étiquetage, déploiement, publication et diffusion externe sont chacun une étape indépendante, jamais déduite des tests locaux. Voir [Chaîne de confiance et publications](Trust-and-Releases-fr).
