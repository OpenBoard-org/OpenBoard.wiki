## Version 1.3.6

- Correction de plusieurs problèmes liés au copier-coller et couper-coller d'éléments d'une page ou d'un document à un(e) autre
- Correction : sous Windows, la présence d'une vidéo sur la page pouvait faire planter OpenBoard au passage en mode document
- Correction : l'effaçage d'un trait à la gomme était mal enregistré
- Correction : la duplication d'un trait pouvait placer le nouveau trait à la mauvaise position
- Correction : après utilisation des fonctions "annuler" et "rétablir", des traits pouvaient être placés à la mauvaise position
- Correction : des traits de compas consécutifs n'étaient pas enregistrés
- Correction : l'export PDF d'un document pouvait tronquer certaines pages
- Correction : des éléments verrouillés pouvaient être déplacés lorsqu'ils étaient sélectionnés avec d'autres éléments
- Correction : en mode document, correction de la sélection d'un nouveau document après suppression d'un document dans la corbeille
- Légère amélioration de la couleur du quadrillage sur fond noir
- L'outil masque peut désormais être redimensionné non-proportionnellement.
- Ajout de vérification automatique des mises à jour. Ceci peut être activé sous l'onglet "A propos" dans la fenêtre de préférences, et la vérification peut être demandée manuellement via le menu principal.

## Version 1.3.5

- Correction : le texte pouvait s'afficher à des tailles différentes d'une plateforme à l'autre, même avec la même police et taille de police. A partir de cette version, tout document créé ou modifié devrait s'afficher identiquement sur toutes les plateformes (tant qu'il est ouvert avec OpenBoard 1.3.5 minimum)
- Correction : en mode document, la suppression d'un document par drag-n-drop pouvait faire planter OpenBoard
- Correction : les éléments audio/vidéo ne pouvaient pas être sélectionnés par un rectangle de sélection
- Mode document: possibilité de déplacer une sélection multiple
- Ajout d'un paramètre dans les fichiers de configuration pour la couleur du quadrillage de fond de page *
- Ajout de la traduction Basque (crédit: Inigo Gebara)
- Mise à jour de la traduction Allemande (crédit: EmPeWe)
- Couleur du cercle du marqueur corrigé en mode bureau
- Correction : En mode bureau, avec le mode multi-écran désactivé, l'écran était parfois tout de même cloné
- Correction : en mode document, OpenBoard pouvait planter lors de la suppression de pages d'un document
- Correction : les groupes d'objets et les traits ne conservaient pas leur verrouillage à l'enregistrement du document
- Correction : les groupes d'objets ne conservaient pas leurs transformations (déplacement/rotation) à l'enregistrement du document
- Ajout d'un rayon minimum pour le rapporteur, pour qu'il ne puisse pas être redimensionné jusqu'à être inutilisable
- Taille du compas diminuée légèrement
- Taille minimum de l'équerre diminuée
- Correction : un groupe déplacé en cliquant dessus directement (pas sur le cadre) perdait son déplacement à l'enregistrement
- Correction : les objets verrouillés pouvaient être déplacés (en cliquant dessus directement, pas en déplaçant le cadre)
- Correction : La position des groupes de traits était mal enregistrée
- Correction : sur Linux et Windows, sur des écrans à basse résolution, les boutons des boîtes de texte pouvaient dépasser de leur cadre
- Correction : crash à la fermeture du logiciel avec une page vide, mais modifiée (p. ex si un élément avait été ajouté à la page puis supprimé)
- Correction : sur Windows, l'importeur Open-Sankoré ne se lançait pas

(*) Ceci permet à l'utilisateur de changer la couleur ou l'opacité du quadrillage, par exemple s'il n'est pas assez visible sur un écran à bas contraste ou un projecteur.
Les paramètres se trouvent sous la catégorie `Board` et sont nommés `CrossColorDarkBackground` et `CrossColorLightBackground` pour les fonds foncés et clairs, respectivement. Les valeurs possibles sont des chaînes de caractères dans n'importe lequel des formats suivants:

- #RGB (Hexadécimal)
- #RRGGBB
- #AARRGGBB
- #RRRGGGBBB
- #RRRRGGGGBBBB
- Mots-clés de couleur SVG (tels que définis par W3C)

N.B: A = alpha (transparence); R = rouge; G = vert; B = bleu

Les valeurs par défaut sont :

    CrossColorDarkBackground=#C82C2C2C
    CrossColorLightBackground=#A5E1FF

### Bugs connus dans la version 1.3.5

- Un élément texte vide peut être déplacé s'il est redimensionné par sa poignée gauche
- Lâcher une image par drag-n-drop sur une boîte de texte active peut causer la disparition du curseur
- Les aperçus de page ne se mettent pas toujours à jour
- Des images ajoutées à un document par copier-coller peuvent disparaître du document
- Des éléments verrouillés peuvent être déplacés s'ils font partie d'une sélection multiple

## Version 1.3.4

De nombreuses corrections de bugs, certains apparus avec la 1.3.3, d'autres plus anciens. 
- OS X: le bug de l'ombre qui apparaissait en effaçant les annotations en mode Bureau est réglé.
- Windows: l'installeur est maintenant silencieux.
- Linux: la détection du réglage de "multi-moniteurs clonés" est réglée pour éviter que le mode multi-écran soit activé dans cette configuration [Note: il reste quelques problèmes avec le réglage multi-moniteurs sur certaines versions de Linux ; voir Bugs connus].
- Boîte de texte: le texte ne peut plus être sélectionné ou édité quand il est marqué comme non-évitable. 
- Boîte de texte: au chargement de la page, la boîte des texte ne garde plus le focus du clavier.
- Panneau de la bibliothèque : le déplacement d'éléments est réglé ainsi que l'imbrication de dossiers.
- Mode Document: les noms de dossier renommés sont correctement sauvegardés.
- La sauvegarde des éléments audio se fait maintenant correctement (v1.3.3 bug)
- Mode Bureau: les cercles de la gomme et du stabylo disparaissent bien quand le curseur "entre" dans la palette d'outils, comme dans le mode Tableau.

### Bugs connus dans la version 1.3.4

Sur Ubuntu 14.04, certains environnement de bureau causent problème dans le mode bureau étendu. Sur MATE, le mode multi-écran est actuellement non fonctionnel, avec les 2 fenêtres d'OpenBoard (maître et élève) apparaissant sur le même écran. Sur KDE, échanger les vues maître et élève dans le menu des préférences peut amener les 2 fenêtres à apparaître sur le même écran, mais cela peut être résolu en décochant puis cochant le mode multi-écran, ou en relançant OpenBoard.


## Version 1.3.3

Quelques corrections importantes de bugs liés à l'importation et à l'exportation (en ubz ou en pdf) de fichiers qui contenaient un PDF.

Correction également d'un bug qui affectait le clavier virtuel. 

## Version 1.3.1
Quelques corrections de bugs, notamment en rapport avec le bureau et le mode multi-écrans sur Linux, ainsi qu'une application Google Maps réparée.

## Version 1.3.0

Ci-dessous, la liste abrégée des modifications depuis la dernière version (1.02.10)

#### Code
- Librairies Qt et code dépendant migrés de Qt4.8 à Qt5.5
    - Migration de Phonon à QtMultimedia, pour les vidéos et audio 
- OS X: utilisation du framework Cocoa au lieu de Carbon
- OS X: migration du module podcast de QuickTime à AVFoundation

#### Application / Général
- Support du clavier virtuel natif sur OS X et Windows (et Onboard sur Linux)
- Ajout d'une 5e couleur de crayon
- Ajout de recherche d'images sur data.abulEdu.org et Pixabay.com

#### Pages (affichage, sauvegarde et chargement)
- Correction de nombreux bugs d'affichage et sauvegarde des positions des éléments sur la page *
- Correction de l'échelle des documents avec PDF, qui était fausse lorsqu'on passait d'une résolution ou taille d'écran à une autre.

#### Eléments graphiques interactifs
- Ajout d'un cercle pointillé autour de la gomme et du surligneur
- Le sélecteur de couleur est désormais utilisable avec le compas
- Option "Aller à la source du contenu" retirée
- Eléments vidéo et audio: divers changements cosmétiques et fonctionnels
    - La barre de progrès s'affiche au passage du curseur sur la vidéo, puis se cache automatiquement lors de la lecture
    - Les médias peuvent être déplacés par un clic sur la zone grise à droite de la barre de progrès
- Taille minimale du compas rétrécie

#### Documents
- Suppression multiple de documents (sélection avec Ctrl/Cmd et/ou Shift)

#### Changements mineurs
- Linux: 
    - OpenBoard s'installe désormais sous `/opt/openboard` au lieu de `/usr/local/OpenBoard-$VERSION`
    - Démarrage possible depuis le terminal via la commande `openboard`
    - Fichiers .ubz ouverts par défaut avec OpenBoard

- Nouvelles icônes pour les documents .ubz (Windows/OS X)
- Nouvelles icônes pour boutons "page précédente" / "page suivante"
- Ajout de couleurs de crayon (blanc sur blanc; noir sur noir)
- Recherche Google Images retirée
- Meilleure gestion des paramètres et de la sauvegarde des métadonnées des documents (gains potentiels en performance)
- OS X: possibilité d'"imprimer" un PDF vers OpenBoard
- Diverses améliorations et corrections de bugs


(*) Détails:
- Niveau en Z des éléments sauvegardé et chargé correctement
- Affichage en Z corrigé (plus de problème lors de passage de page et/ou changement de zoom)
- Niveau Z, et position assignés correctement lors de la duplication d'éléments
- Position des traits de crayon sauvegardée et chargée correctement
- Position d'éléments groupés sauvegardée et chargée correctement

## Compatibilité avec les versions précédentes
Malgré qu'aucun changement rétro-incompatible n'ait été introduit entre les versions 1.02 et 1.3, nous ne pouvons pas garantir que des documents sauvegardés avec la version 1.3 s'afficheront correctement lorsqu'ils sont ouverts avec OpenBoard 1.02. Ceci est dû à divers bugs présents dans cette version 1.02 en rapport avec la sauvegarde de la position des éléments et de la taille des PDF relative à la page, entre autres problèmes.

Ceci dit, les documents créés avec la version 1.02 devraient pouvoir être importés correctement par la version 1.3.

De plus, un importeur pour les documents Open-Sankoré <= 2.0 est fourni (et l'a été depuis OpenBoard v1). L'export des documents OpenBoard vers Open-Sankoré, toutefois, n'est pas garanti.


## Bugs connus dans la version 1.3.0
- Widget Google Maps non fonctionnel
- Divers bugs mineurs avec les boîtes de texte 
- Potentiel crash au moment de quitter avec un document vide
- Sur OS X, après un passage du mode bureau au mode tableau et un retour au mode bureau, OS X dessine des ombres autour des traits. Ces ombres persistent lorsqu'on efface les traits. Une solution rapide est de passer à nouveau au mode tableau et re-passer au mode bureau.
- L'export en PDF d'un document contenant un élément PDF en fond de page et un trait de surligneur sur la même page cause des problèmes d'échelle dans le document PDF créé. Une solution est de redémarrer OpenBoard, de rouvrir le document en question et de l'exporter. A ce moment-là, le document devrait s'exporter correctement.
- OS X: en mode bureau, le dock et le menu restent cachés
- ... liste des bugs [ici](https://github.com/DIP-SEM/OpenBoard/issues?q=is%3Aopen+is%3Aissue+label%3Abug)