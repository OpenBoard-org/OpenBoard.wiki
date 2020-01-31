Cette page décrit les principaux objectifs des futures versions. Bien que la feuille de route interne pour les développeurs OpenBoard soit en grande partie prédéterminée, toute contribution externe est bienvenue, qu'elle traite des éléments ci-dessous ou quoi que ce soit d'autre.

La liste ci-dessous comprend des éléments sur lesquels nous travaillons activement ou que nous envisageons d'aborder, mais aussi plusieurs que nous ne pourrons peut-être pas travailler par nous-mêmes. Ainsi si vous souhaitez apporter des améliorations à OpenBoard, n'hésitez pas à aller de l'avant !


## 1.3.x

Notre principal objectif est la correction des bugs, qui ne sont pas répertoriés ici, mais dont certains sont répertoriés dans le [journal des modifications](https://github.com/OpenBoard-org/OpenBoard/wiki/Fr:-Journal-des-modifications) sous "bugs connus", et d'autres dans les [issues](https://github.com/OpenBoard-org/OpenBoard/issues).

## 1.4 (22.3.2018)
- Module Podcast sur Linux 
- Grille de fond redimensionnable, et fond ligné
- Amélioration de la fluidité du dessin
- Meilleur panneau de prévisualisation des pages, en mode tableau (autoriser le glissement des pages)

## 1.4.1 (6.7.2018)
- Module podcast corrigé pour macOS
- Mise à jour du widget Calculatrice, nouveau widget (QR code)
- Modification du paquet d'installation pour Ubuntu 16.04
- Nouvelle traduction en galicien et correction en espagnol
- Bouton Dupliquer pour le Masque
- Nouvel élément dans les préférences pour pouvoir inverser l'ordre si 2 écrans projetés

## 1.5 (29.11.2018)
- Un tout nouveau mode Document
- Importer/Exporter des dossiers
- Certification Mac
- Nouvelles traductions
- Mise à jour du widget GraphMe
- ...

## 1.5.1 (13.12.2018)
- Le choix du fond de page n'était pas maintenu entre les pages des documents ni en quittant le logiciel.
- La copie d’une page d’un document vers un autre situé dans un autre dossier déplaçait aussi le document. 
- Le fichier dmg pour macOS ne s’ouvrait pas sur certaines versions de macOS.

## 1.5.2 (22.01.2019)
- Le redimensionnement des zones dans le Mode Documents est sauvegardé.
- Corrections diverses (cf. Journal des modifications pour plus de détails)

## 1.5.3 (10.04.2019)
- Support d'OpenSSL 1.1
- Corrections diverses (cf. Journal des modifications pour plus de détails)
- Support d'Ubuntu 18.04

## 1.5.4 (31.01.2020)
- Une préférence a été ajoutée dans l'onglet Affichage pour afficher/cacher la colonne de date lors d'un tri alphabétique
- La couleur d'un texte s'inverse au changement d'arrière plan (blanc/noir uniquement)
- La dernière couleur utilisée est conservée quand appliquée globalement (jusqu'au prochain changement de document)
- Ajout de la police d'écriture Bstgreek
- Ajout des améliorations sur GETypoLibre (fournies par Neuchâtel)
- Ajout de 4 formes avec la propriété 'pas de remplissage'
- Ajout de deux options permettant la suppression périodique des document placés dans la corbeille (`emptyTrashForOlderDocuments` et `emptyTrashDaysValue`)
- Corrections diverses (cf. Journal des modifications pour plus de détails)


## 1.6.0
- Qt 5.1x
- Support de C+1x
- Windows 64 bits
- ffmpeg pour Windows
- Migration de xpdf vers poppler
- Support d'Ubuntu 20.04
- ...

## Futur (non rangé par priorité)
- Structure de package plus modulaire pour Linux, par exemple pour permettre un package ".deb" propre. Utilise actuellement trop de chemins codés en dur pour les fichiers.
- Meilleure gestion des PDFs