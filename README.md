# Mes recettes pour Monsieur Cuisine Connect

Ce dépôt est prévu pour la version de Toque qui ajoute la source GitHub.

## Recettes de famille

- [Velouté de lentilles corail, pois chiches et tomates aux épices](recettes/soupes/veloute-lentilles-corail-pois-chiches-tomates.json) — 4 personnes, testé le 26 décembre 2026 sur Monsieur Cuisine Connect.

## Exemples de format

Les deux exemples ci-dessous n’ont pas été essayés sur un robot.

| [Sauce au yaourt et au citron](recettes/entrees/sauce-citron.json) | [Verrines framboise et granola](recettes/desserts/verrines.json) |
| --- | --- |
| ![Sauce au yaourt dans un bol bleu](images/sauce-citron.jpg) | ![Verrines de fromage blanc, framboises et granola](images/verrines-framboise.jpg) |
| Lili Citron | Malo Granola |

Ces deux illustrations ont été générées par IA. Les garnitures sont décoratives.

## Suivre ce carnet en famille

Sur chaque robot équipé de la [variante GitHub de Toque](https://github.com/alexandredubois/MrCuisineVibeConnect/tree/github-recipes), ouvrir **Réglages → Recettes → GitHub → Relier un dépôt** et saisir `alexandredubois/mes-recettes`. Chaque membre de la famille peut ajouter d’autres dépôts publics avec ce même bouton. La lecture se fait sans compte sur le robot.

**Lili Citron** et **Malo Granola** sont des pseudos fictifs utilisés pour les deux exemples. Le champ facultatif `"author"` indique qui signe la recette. Ce nom est public et peut différer du compte qui héberge le dépôt. On peut le rechercher sur le robot.

## Ajouter une recette sur GitHub

1. Dans le dossier `recettes/`, ouvre la fiche la plus proche et copie son contenu.
2. Choisis « Add file » puis « Create new file ». Donne au fichier un nom comme `desserts/creme-citron.json`.
3. Colle le modèle. Change l’identifiant `id`, le pseudo `author`, le titre, les quantités et les étapes. Utilise un identifiant unique de 1 à 80 caractères, commençant par une lettre ou un chiffre, avec uniquement des lettres ASCII, des chiffres, des tirets ou des tirets bas. Garde cet identifiant quand tu corriges une recette.
4. Enregistre sur la branche par défaut. Le robot vérifie les changements environ une minute après l’ouverture de Toque, puis toutes les heures quand Toque est à l’écran et le robot disponible. Le bouton « Synchroniser » permet de lancer la vérification à la demande.

## Ajouter une photo

Dépose une image dans [images/](images/) avec le même nom que l’identifiant de la recette. Par exemple, pour `"id": "verrines-framboise"`, utilise `images/verrines-framboise.jpg`. Aucun autre champ n’est nécessaire.

Pour choisir un nom différent, ajoute le champ `"image": "images/sauce-citron.jpg"` comme dans la fiche de la sauce. Le chemin part de la racine du dépôt. Respecte les majuscules et les minuscules. Pour que la recherche automatique fonctionne, utilise une extension en minuscules.

Les formats acceptés sont JPEG (.jpg, .jpeg), PNG et WebP jusqu’à 6 Mio par fichier. Préfère une photo horizontale avec le plat au centre. L’image est publique dès le dépôt sur GitHub. Retire les données de localisation avant de publier.

## Format et limites

Chaque fichier UTF-8 suit le [format de Toque](https://github.com/Wuki60/MrCuisineVibeConnect/blob/main/docs/RECIPES.md). Il contient au moins une recette, avec un identifiant explicite et du texte à chaque étape. Utilise des nombres entiers pour les grammes et les réglages. Pour adapter les quantités au nombre de personnes, renseigne les ingrédients avec les champs `qty`, `unit` et `name`.

Le robot accepte également un fichier `recettes.json` à la racine. Limites de cette version pour la tablette du Connect : 100 fichiers, 256 Kio par fichier, 2 Mio au total, 500 recettes, 200 étapes par recette. L’arborescence GitHub doit tenir dans 1 Mio.

Si le catalogue est vide, incohérent ou inaccessible, le robot conserve la dernière version validée. Retirer un fichier d’un catalogue qui reste valide retire ses recettes lors de la prochaine synchronisation. Pour tout retirer, utilise « Délier ». Les autres dépôts ne sont pas affectés. Les copies créées via « Ma version » restent sur le robot.

Tout le contenu de ce dépôt est public. N’y ajoute ni jetons, ni coordonnées, ni recettes ou photos que tu n’as pas le droit de diffuser.
