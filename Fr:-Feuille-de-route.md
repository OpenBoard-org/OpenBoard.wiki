Cette page décrit les principaux objectifs des futures versions. Bien que la feuille de route interne pour les développeurs OpenBoard soit en grande partie prédéterminée, toute contribution externe est bienvenue, qu'elle traite des éléments ci-dessous ou quoi que ce soit d'autre.

La liste ci-dessous comprend des éléments sur lesquels nous travaillons activement ou que nous envisageons d'aborder, mais aussi plusieurs que nous ne pourrons peut-être pas travailler par nous-mêmes. Ainsi si vous souhaitez apporter des améliorations à OpenBoard, n'hésitez pas à aller de l'avant !


## 1.3.x

Notre principal objectif est la correction des bugs, qui ne sont pas répertoriés ici, mais dont certains sont répertoriés dans le [journal des modifications](https://github.com/OpenBoard-org/OpenBoard/wiki/Fr:-Journal-des-modifications) sous "bugs connus", et d'autres dans les [issues](https://github.com/OpenBoard-org/OpenBoard/issues).

## 1.4

- Module Podcast sur Linux [Terminé]
- Grille de fond redimensionnable, et fond ligné [Terminé]
- Amélioration de la fluidité du dessin [En cours]
- Meilleure interface utilisateur pour le mode documents (permettre le tri des documents par nom, etc.)
- Meilleur panneau de prévisualisation de la page, en mode tableau (aperçu en direct des pages + autoriser le glissement des pages)

## Futur (non rangé par priorité)

- Elaboration de la version 64 bits sur Windows, et changement aisé entre les versions 32/64 bits ; support de msvc2015.
- Structure de package plus modulaire pour Linux, par exemple pour permettre un package ".deb" propre. Utilise actuellement trop de chemins codés en dur pour les fichiers.
- Supprimer toutes les références à Qt Webkit, qui a été supprimé à partir de Qt 5.6. Doit être remplacé par WebEngine.
