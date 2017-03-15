Cette page décrit les principaux objectifs des futures versions. Bien que la feuille de route interne pour les développeurs OpenBoard soit en grande partie prédéterminée, toute contribution externe est bienvenue, qu'elle traite des éléments ci-dessous ou quoi que ce soit d'autre.

La liste ci-dessous comprend des éléments sur lesquels nous travaillons activement ou que nous envisageons d'aborder, mais aussi plusieurs que nous ne pourrons peut-être pas travailler par nous-mêmes. Ainsi si vous souhaitez apporter des améliorations à OpenBoard, n'hésitez pas à aller de l'avant !


## 1.3.x

Notre principal objectif est la correction des bugs, qui ne sont pas répertoriés ici, mais dont certains sont répertoriés dans le [journal des modifications] (https://github.com/OpenBoard-org/OpenBoard/wiki/Fr:-Journal-des-modifications) sous "bugs connus", avec plus dans les [issues] (https://github.com/OpenBoard-org/OpenBoard/issues).

## 1.4

- Podcast module on Linux [Done]
- Resizable background grid, and ruled background [Done]
- Improvements to stroke drawing [In progress]
- Better UI for documents mode (allow sorting of documents by name, etc.)
- Better page preview pane, in board mode (live preview of pages + allow dragging pages around)

## Future, loosely ordered by priority

- Building of 64 bit version on Windows, and easy switching between 32/64bit builds; support of msvc2015
- More modular package structure for Linux, e.g to allow "clean" .deb package. Currently relies too much on hard-coded paths for files
- Remove all references to Qt Webkit, which was removed as of Qt 5.6. Should be replaced by WebEngine.