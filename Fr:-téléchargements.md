## Paquets

La dernière version, 1.3.4, peut être obtenue [ici](https://github.com/DIP-SEM/OpenBoard/releases/tag/v1.3.4). Des installeurs sont mis à disposition pour Windows (>= 7), OS X (>= 10.9) et Ubuntu (14.04 et 16.04).

Cf. [instructions d'installation](https://github.com/DIP-SEM/OpenBoard/wiki/Fr:-installation).

Veuillez vous référer aux bugs connus en bas de page avant de rapporter d'éventuels bugs.

## Nouveautés dans la version 1.3.4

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


## Nouveautés dans la version 1.3.3

Quelques corrections importantes de bugs liés à l'importation et à l'exportation (en ubz ou en pdf) de fichiers qui contenaient un PDF.

Correction également d'un bug qui affectait le clavier virtuel. 

## Nouveautés dans la version 1.3.1
Quelques corrections de bugs, notamment en rapport avec le bureau et le mode multi-écrans sur Linux, ainsi qu'une application Google Maps réparée.

## Nouveautés dans la version 1.3.0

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