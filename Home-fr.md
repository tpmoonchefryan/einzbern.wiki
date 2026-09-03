# Documentation TCRN Workflow

[简体中文](Home) · [English](Home-en) · [日本語](Home-ja) · [한국어](Home-ko) · Français

**Un framework de gouvernance pour la livraison par Agents IA. Chaque capacité qu'il revendique est liée à un critère réfutable par une machine.**

La page d'accueil du dépôt dit ce que c'est, pour qui, et comment l'installer. Ici, on dit comment s'en servir, de quoi c'est fait, et où cela s'arrête.

<table>
<tr>
<td align="center" width="25%">

### 24
gates P1

</td>
<td align="center" width="25%">

### 122
critères

</td>
<td align="center" width="25%">

### 61
guards

</td>
<td align="center" width="25%">

### 137
verbes CLI

</td>
</tr>
</table>

## Commencez ici

| Page | Contenu |
| :--- | :--- |
| [Démarrage rapide](Quick-Start-fr) | Installer la chaîne d'outils, lancer l'auto-preuve, créer un premier workspace |
| [Architecture](Architecture-fr) | Les cinq couches, et pourquoi la couche protocole est gelée |
| [Référence des commandes](Command-Reference-fr) | Les 137 verbes par usage, et comment produire soi-même la liste faisant autorité |
| [Critères et gates](Criteria-and-Gates-fr) | Ce que gouvernent respectivement les 122 critères, les 24 gates P1 et les neuf groupes d'acceptation |
| [Structure du dépôt](Repository-Layout-fr) | Ce que contient chaque répertoire |
| [Limites connues](Known-Limits-fr) | Plafond de volume, écrivain unique, reprise vers le chemin d'origine uniquement |
| [Questions fréquentes](FAQ-fr) | Ce que cela ne gouverne pas, et plusieurs frontières souvent mal lues |
| [Chaîne de confiance et publications](Trust-and-Releases-fr) | Comment les octets d'une version sont vérifiés, et le rôle de l'amorceur |

## Trois choses à savoir d'abord

> [!IMPORTANT]
> **La liste des capacités, c'est ce que produit `commands`, jamais ce que dit un document.** La documentation peut prendre du retard sur le code ; le catalogue de commandes, non. Lire le nom d'un verbe dans un document et en déduire ses drapeaux est la manière standard d'écrire une commande qui n'a jamais été valide.

> [!WARNING]
> **Le vert et le rouge d'un gate ne sont pas des conseils.** Changez la portée d'un critère sans le re-démontrer et le build échoue. Ce n'est pas une préférence de style, c'est imposé.

> [!NOTE]
> **Push, étiquetage et publication sont des étapes distinctes.** Tous les tests locaux au vert ne signifie pas que cela peut sortir.

## Comment cette documentation est maintenue

Ces pages ne sont pas soumises aux gates : les modifier ne rend aucun dépôt rouge. Chaque chiffre qui y figure est donc mesuré à la source plutôt que repris. Les commandes qui produisent chaque chiffre sont listées sur la page [Critères et gates](Criteria-and-Gates-fr).
