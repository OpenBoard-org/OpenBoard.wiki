## Version 1.6.4

### Nouvelles fonctionnalités
- Ajouté la possibilité de zooémer en utilisant ctrl/cmd + la moelette de la souris, d'effectuer un défilement vertical avec la molette de la souris, et d'effectuer un défilement horizontal avec  alt + la molette de la souris, grace à @letsfindaway
- Mise à jour des traductions en chinois simplifié, grace à @wcxu21 
- Mise à jour des traductions en basque, grace à @alexgabi

### Corrections
- Corrigé une anomalie où un PDF importé dans OpenBoard, puis exporté en tant que PDF, pouvait avoir le PDF original à l'intérieur mis à l'échelle de manière incorrecte, avec l'aide de @letsfindaway
- Amélioré les performances à la construction de la liste des polices de caractère disponible, grace à @letsfindaway 

### Problèmes connus
- Quand l'écran "maître" n'est pas l'écran le plus à gauche, le menu principal d'OpenBoard n'apparaîtra pas où il faudrait. Il s'agit d'un bug Qt (cf. https://bugreports.qt.io/browse/QTBUG-84462 pour plus de détails)
- Avec OpenBoard ne pouvant plus être lancé plusieurs fois en même temps, double-cliquer sur un fichier ubz alors qu'OpenBoard est déjà lancé ne l'ouvrira pas.
#### Linux
- La barre des tâches Gnome située à gauche devrait être placée en bas pour contourner une erreur avec la palette OpenBoard inaccessible si placée au dessus. (cf. https://bugreports.qt.io/browse/QTBUG-81341 pour plus de détails).
#### MacOS
- Pour permettre à une vidéo de ne pas jouer immédiatement après le glisser-déposer, nous avons du arrêter l'opération "play puis pause" que nous opérions jusqu'à maintenant pour charger la première image. Cela implique que le lecteur d'adapte pas sa taille à celle qu'occupera la vidéo une fois le bouton "play" cliqué.
- La lecture des vidéos ne fonctionne pas sur Mac M1 avec macOS 12

## Version 1.6.3

### Corrections
- Corrigé un bug où utiliser la règle rendait le totalement dessin inopérant, grace à @vivianecs et @letsfindaway 

### Problèmes connus
- Quand l'écran "maître" n'est pas l'écran le plus à gauche, le menu principal d'OpenBoard n'apparaîtra pas où il faudrait. Il s'agit d'un bug Qt (cf. https://bugreports.qt.io/browse/QTBUG-84462 pour plus de détails)
- Avec OpenBoard ne pouvant plus être lancé plusieurs fois en même temps, double-cliquer sur un fichier ubz alors qu'OpenBoard est déjà lancé ne l'ouvrira pas.
#### Linux
- La barre des tâches Gnome située à gauche devrait être placée en bas pour contourner une erreur avec la palette OpenBoard inaccessible si placée au dessus. (cf. https://bugreports.qt.io/browse/QTBUG-81341 pour plus de détails).
#### MacOS
- Pour permettre à une vidéo de ne pas jouer immédiatement après le glisser-déposer, nous avons du arrêter l'opération "play puis pause" que nous opérions jusqu'à maintenant pour charger la première image. Cela implique que le lecteur d'adapte pas sa taille à celle qu'occupera la vidéo une fois le bouton "play" cliqué.

## Version 1.6.2

### Nouvelles fonctionnalités
- Ajout d'une barre de progression au démarrage lors du chargement des documents
- Meilleure gestion de l'export au format PDF :
  -   Restauration du support complet des PDFs (versions 1.0 à 1.4) à l'export et autorisation de support partiel pour les versions supérieures (1.5 à 1.7) : Un bug introduit en 1.5.2 empêchait l'utilisation de cette méthode pour les version 1.0 à 1.4. Aussi, auparavant, les pages PDF exportées étaient aplaties en images de haute résolution, si le PDF importé initialement était d'un format > 1.4, ou si une erreur se produisait durant l'export
  - les PDFs exportés sont maintenant beaucoup plus légers et le texte contenu dans le PDF exporté à nouveau sélectionnable/parcourable.
  - si une erreur se produit durant l'export, la méthode précédente (images aplaties de chaque page) est utilisée.
- Ajout de plusieurs messages lors d'opérations longues pour notifier l'utilisateur lors d'opération potentiellement longues.
- Il est maintenant possible de double-cliquer sur un document OpenBoard (`.ubz`) afin de lancer OpenBoard et d'ouvrir le document par la même occasion, sur chaque plateforme officiellement supportée.
- Doublé la taille des flèches en Mode Bureau, rendant plus facile de cliquer sur elles avec un stylet, grace à @temaps
- Mise à jour des traductions en Russe de l'application GraphMe, grace à @temaps
- Mise à jour des traductions en Polonais, grace à @marcin-serwin
- Mise à jour des traductions en Hongrois, grace à @ovari 
- Mise à jour des traductions en Portugais Brésilien, grace à @alexrsoares
- Mise à jour des traductions en Chinois Traditionnel, grace à @SiderealArt
- Ajouté la possibilité d'exporter la couleur et le quadrillage de fond dans les PDFs, via deux nouveaux paramètres (`ExportBackgroundGrid`, `ExportBackgroundColor`), grace à @letsfindaway
- Ajouté une condition à la construction du paquet d'installation pour permettre l'empaquetage d'OpenBoard sur Raspberry 3 et 4, grace à @mothsART

### Corrections
- Apporté de multiples corrections autour de la génération des aperçus de page
- Fixé plusieurs anomalies concernant la sélection en Mode Documents
- Fixé plusieurs anomalies après insertion d'images ou d'un dossier d'images
- Fixé  "mode Bureau : comportements incorrects après avoir cliqué sur la bibliothèque en mode stylo"
- Fixé "une boite de texte ou une annotation revient à sa position précédente après un déplacement (dans certains cas)"
- Fixé "Effacer à la gomme plusieurs traits puis juste après effacer complètement le tableau conduit à un crash au changement de page"
- Fixé "La loupe rectangulaire sur le poste maître apparaît comme ronde sur l'écran élève en mode étendu"
- Fixé "Mode Documents: Impossible de supprimer un document directement après ouverture"
- Fixé "Différence de comportement entre un nouveau masque et un masque dupliqué"
- Fixé "il est possible de lancer plusieurs instances d'OpenBoard"
- Fixé "Texte erroné sous l'icône corbeille"
- Fixé "Décalage de l'affichage au beamer après avoir utilisé les boutons précédents et suivants"
- Fixé "comportement incorrect après "Effacer un fond PDF puis annuler""
- Fixé "actualisation incorrecte des boutons sur lecture vidéo et audio"
- Fixé "Pas de message d'erreur lorsqu'on crée plusieurs fichiers de même nom dans un même dossier."
- Fixé "Crash à la suppression de plusieurs documents de la corbeille"
- Fixé "curseur d'épaisseur de ligne non mis à jour dans les onglets Maternelle et Millimétré" dans l'application Papier, et suppression de liens externes
- Fixé un bug où la police sélectionnée par défaut dans la boite de dialogue n'était pas la bonne
- Fixé "crash lors de suppression de toutes les pages d'une document". Aussi, il n'est plus possible d'essayer de supprimer toutes les pages d'un document. Il faut sélectionner le document et le supprimer lui pour ce faire.
- Fixé "Impossible de reprendre la lecture après la première lecture"
- Fixé "plantage lors de copie de plusieurs pages d'un doc à un autre"
- Fixé "Importation PDF : rajout d'une page blanche non désirée"
- Fixé "Génération des aperçus d'un document à plusieurs reprises sans raison"
- Fixé "Crash après effacer le fond PDF + annuler + rétablir + clic sur chemin de fer"
- Fixé "Aperçus Mode Tableau : la barre apparaissant lors du glisser-déposer ne s'adapte pas correctement à la taille de l'aperçu"
- Fixé "Boîtes de texte : perte de curseur lors d'une sauvegarde automatique"
- Fixé "Apparition aléatoire d'un second écran empêchant toute action en mode Bureau"
- Fixé "Aperçus mode Tableau : Déclenchement du glisser-déposer au clic sur l'aperçu si la sauvegarde de la page prend beaucoup de temps"
- Fixé "Perte d'objets svg après avoir copié une page vers une autre"
- Fixé "Après rotation, flèches de redimensionnement mal orientées"
- Fixé "Dimension du stylo non conforme à l'affichage"
- Fixé "Pas d'aperçu de la dernière page d'un doc importé dans un doc existant"
- Fixé "Copie d'une page dans un autre doc : pas de vignettes dans le chemin de fer puis crash"
- Fixé "Crash si double-clic sur .ubx"
- Fixé "Problèmes duplication de page en mode Documents"
- Fixé "Pas possible d'insérer successivement plusieurs fichiers en fin de document"
- Fixé "Problème de visibilité du document actif en mode Documents dans certains cas"
- Fixé "Le bouton renommer ne fonctionne pas juste après être passé en mode Documents, ou l'édition n'est pas proposée sur le document sélectionné"
- Fixé "Crash en cas de suppression de plusieurs pages du document actif en mode Tableau
- Fixé "Compiler avec poppler >= 22.01", grace à @letsfindaway 
- Fixé "Coordonnées avec l'écran élève à gauche", grace à @letsfindaway
- Fixé "cursor shown on a ruler using pen tool", grace à @letsfindaway
- Fixé "suppression de profil sRGB incorrect de données iCCP dans des fichiers PNG", grace à @letsfindaway
- Fixé "redimensionnement de palette et outil", thanks to @letsfindaway

#### Linux 

- Fixé "Pas d'icône pour des fichiers ubz"
- Fixé plusieurs plantages arrivant pendant la suppression de plusieurs pages d'un coup

#### MacOS

- Fixé une anomalie ou le clavier virtuel système n'était pas utilisable pour macOS > 10.13. Le nouveau clavier "Accessibility Keyboard" est maintenant utilisé pour les versions macOS > 10.13.
- Fixé une erreur où la vidéo commençait juste après le glisser-déposer.
- Corrigé le numéro de version affiché dans le Finder.

### Problèmes connus
- Quand l'écran "maître" n'est pas l'écran le plus à gauche, le menu principal d'OpenBoard n'apparaîtra pas où il faudrait. Il s'agit d'un bug Qt (cf. https://bugreports.qt.io/browse/QTBUG-84462 pour plus de détails)
- Avec OpenBoard ne pouvant plus être lancé plusieurs fois en même temps, double-cliquer sur un fichier ubz alors qu'OpenBoard est déjà lancé ne l'ouvrira pas.
#### Linux
- La barre des tâches Gnome située à gauche devrait être placée en bas pour contourner une erreur avec la palette OpenBoard inaccessible si placée au dessus. (cf. https://bugreports.qt.io/browse/QTBUG-81341 pour plus de détails).
#### MacOS
- Pour permettre à une vidéo de ne pas jouer immédiatement après le glisser-déposer, nous avons du arrêter l'opération "play puis pause" que nous opérions jusqu'à maintenant pour charger la première image. Cela implique que le lecteur d'adapte pas sa taille à celle qu'occupera la vidéo une fois le bouton "play" cliqué.

## Version 1.6.1
### Nouvelles fonctionnalités
* Mise à jour de Qt vers la version 5.15.0
* Le pointeur laser est maintenant configurable dans le fichier prévu à cet effet, grâce à @letsfindaway. Vous pouvez changer sa valeur en modifiant le paramètre `PointerDiameter` dans la section `[Board]`
* Il est maintenant possible de dessiner des lignes intermédiaires sur le quadrillage de fond, grâce à @letsfindaway. Vous pouvez activer cette option en passant le paramètre `EnableIntermediateLines` à `true` dans le fichier de configuration. 
* Une nouvelle application appelée "Axes" a été ajoutée grâce à @letsfindaway. Vous pouvez l'activer en passant le paramètre `EnableToolAxes` à `true` dans le fichier de configuration. 
* Une nouvelle application appelée "Papier" (déjà disponible auparavant dans certaines écoles) a été ajoutée, grâce à François Le Cléac'h
* Une nouvelle option permettant d'activer ou désactiver le nouveau travail sur l'amélioration des performances de rendu PDF lors d'un zoom (activé par défaut) a été ajoutée.
* Ajouté 4 formes dans la bibliothèque
* Portage de la bibliothèque QScriptEngine vers QJSonDocument, grâce à @JBBgameich
* Mise à jour des traductions en russe , grâce à @mariiaalt
* Ajouté un paramètre `zoomBehavior` pour tester certaines fonctionnalités concernant les performances de rendu PDF, grâce à @jpapale

### Nouvelles corrections
* Il n'était plus possible d'effectuer une sélection au dessus d'un fond d'écran PDF. Dans certains cas, annuler l'action précédente pouvait  provoquer le détachement du PDF en tant que fond.
* Ajouté les raccourcis clavier sur le panel d'aperçu des pages ou "chemin de fer"
* Les mouvements d'objet n'étaient pas mémorisés en utilisant l'outil "doigt magique" dans certains cas.
* La couleur de stylo sélectionnée n'était plus visible dans la barre principale.
* Dans une boîte de texte, un réajustement de la taille de la boîte était appliqué même si seule la couleur du texte était modifiée.
* Correction potentielle pour la superposition des écrans (arrive parfois sur certaines configurations Linux).
* Les métadonnées n'étaient pas correctement sauvegardées quand la dernière action était de supprimer une page en mode Tableau. 
* Corrigé deux erreurs concernant les fichiers UBX, où l'import pouvait échouer si certains dossiers et fichiers portaient le même nom. 
* Corrigé une erreur où le renommage d'un dossier pouvait casser la hiérarchie des dossiers. 
* Corrigé les noms affichés en bas des couleurs dans la barre principale. 
* Corrigé une erreur où modifier la taille des widgets modifiait tout le contenu proportionnellement plutôt que d'agrandir la taille de la fenêtre.
* Corrigé une erreur où OpenBoard pouvait planter si un glisser/déposer quelconque était relâché sur le panel d'aperçu des pages.
* Corrigé une erreur où les données n'étaient pas correctement sauvegardées après plusieurs modifications de l'alignement du texte.
* Corrigé une erreur avec les raccourcis sur certaines dispositions de claviers allemandes, grâce à @letsfindaway.
* Corrigé une erreur où modifier l'outil en cours d'utilisation pendant que le bouton principal était pressé pouvait résulter en un plantage, grâce à @letsfindaway
* Corrigé une erreur où le cercle de prévisualisation de la gomme ne disparaissait pas après le relâchement du bouton, grâce à @letsfindaway
* Corrigé deux erreurs où la métadonnée `pageCount` pouvait être corrompue
* Corrigé un certain nombre de variables non initialisées, grâce à @multun
* Corrigé certaines traductions en polonais grâce à @marcin-serwin
#### Linux
* La dépendance libavcodec-extra est maintenant moins restrictive (le paquet OpenBoard peut ainsi être plus facilement installé sur Kubuntu 20.04)
#### Windows
* L'installation de vc_redist a été remplacée par deux nouveaux, afin de prévenir toute erreur de type "msvcrt10x.dll est manquante" 
* Ajouté les codecs système LAV_Filters à l'installation, nécessaires à Qt pour lire des fichiers multimédia.
#### OSX
* Corrigé le mode Bureau, grâce à @jpapale
* Corrigé la capture d'écran en mode bureau, pour les écrans avec un devicePixelRatio différent de 1
* Corrigé une erreur où le glisser/déposer était cassé avec Qt 5.15 ou des versions de macOS supérieures ou égales à 10.15, si QMimeData::setUrls était remplis avec des urls vides.
* Demande de permission pour l'utilisation du micro.

### Problèmes connus
#### Linux
* La barre des tâches Gnome située à gauche devrait être placée en bas pour contourner une erreur avec la palette OpenBoard inaccessible si placée au dessus. (cf. https://bugreports.qt.io/browse/QTBUG-81341 pour plus de détails).

## Version 1.5.4
### Nouvelles fonctionnalités
* Une préférence a été ajoutée dans l'onglet Affichage pour afficher/cacher la colonne de date lors d'un tri alphabétique
* La couleur d'un texte s'inverse au changement d'arrière plan (blanc/noir uniquement)
* La dernière couleur utilisée est conservée quand appliquée globalement (jusqu'au prochain changement de document)
* Ajout de la police d'écriture Bstgreek
* Ajout des améliorations sur GETypoLibre (fournies par Neuchâtel)
* Ajout de 4 formes avec la propriété 'pas de remplissage'
* Ajout de deux options permettant la suppression périodique des document placés dans la corbeille (`emptyTrashForOlderDocuments` et `emptyTrashDaysValue`)

### Corrections
* Amélioration du comportement de nommage des documents ("/" est accepté pour les documents et remplacé par "-" pour les dossiers)
* Un plantage pouvait se produire quand le document actif était écrasé à l'import
* Améliorations dans la sélection d'un autre document quand celui actuellement sélectionné est supprimé
* Correction d'un bug où un texte pouvait être en mode édition sans être sélectionné
* Corrections multiples sur les boîtes de texte
* La métadonnée 'Modifié le' ne se mettait pas à jour dans le Mode Documents quand un document était mis à la corbeille
* Amélioration du comportement du défilement sur le chemin de fer (panel de gauche)
* Amélioration sur la gestion des clics sur le chemin de fer (panel de gauche)
* la Couleur de fond du cercle de prévisualisation du stylo a été changée afin d'être plus visible sur fond blanc
* Les documents renommés n'étaient pas automatiquement réordonnés
* Sur Windows, le numéro de version n'apparaissait pas dans le panel "Applications et fonctionnalités) 
* Amélioration de la traduction allemande grâce à @gektor-de
* Correction sur la traduction allemande grâce à @odo2063 
* Correction d'une fuite mémoire importante à l'utilisation du podcast grâce à @bartoszek
* Amélioration du test de version ffmpeg (non spécifique à une distribution) grâce à @bartoszek 
* Correction UI pour les thèmes système sombres gràce à @JBBgameich
* Ajout d'une couleur de fond à QMenu, QPushButton et QComboBox grâce à @JBBgameich
* Mise à jour de la traduction slovaque grâce à @jrynik 


### Problèmes connus
* L'utilisation du gras sur les polices d'écriture peut ne pas fonctionner sur MacOS (10.14+)
* Une certaine lenteur dans le déplacement par glisser-déposer des documents/dossiers dans la nouvelle version peut être expérimentée sur MacOS.
* Sur macOS Yosemite (10.10), installer la version signée pourrait ne pas fonctionner. Si tel est le cas, merci d'utiliser la version non signée fournie avec cette version 1.5.4.


## Version 1.5.3
### Nouvelles fonctionnalités
* Le support d'OpenSSL 1.1 a été ajouté pour les trois plateformes. Un grand merci à @super7ramp pour son aide.
### Corrections
* Des problèmes de dimensionnement pouvaient être expérimentés lors de l'exportation d'un document au format PDF.
* Une image pouvait disparaître lors d'une duplication de page suivie de la suppression de celle-ci sur l'une des deux pages.
* Une image pouvait disparaître lors d'une duplication de page dans le Mode Documents.
* Lors de la duplication d'un groupe d'objets de types différents, l'ordre des couches n'était pas préservé.
* Utiliser "Transformer en outil" sur une animation flash pouvait provoquer un crash.
* Les pages web sécurisées ne se chargeaient pas, avec le navigateur interne sur Windows.
* Des barres obliques pouvaient être utilisées dans les noms de dossier.
* L'extension du fichier de traduction Ukrainien est maintenant uk, au lieu de ua. Un grand merci à @glixx de l'avoir signalé.


### Problèmes connus
* Cette refonte du mode Document était un développement complexe et plusieurs petits bugs cosmétiques peuvent encore se manifester, notamment des problèmes de focus.
* Une certaine lenteur dans le déplacement par glisser-déposer des documents/dossiers dans la nouvelle version peut être expérimentée sur macOS.
* Sur macOS Yosemite (10.10), installer la version signée pourrait ne pas fonctionner. Si tel est le cas, merci d'utiliser la version non signée fournie avec cette version 1.5.3.

## Version 1.5.2
### Nouvelles fonctionnalités
* Le redimensionnement de la zone des dossiers et documents dans le Mode Document est maintenant sauvegardé.
### Corrections
* Le nouveau document créé automatiquement à l'ouverture d'OpenBoard, s'il n'est pas utilisé, est maintenant supprimé d’OpenBoard.
* OpenBoard plantait à la suppression d'une page depuis le mode Tableau, si l'utilisateur n'était pas passé au moins une fois par le Mode Document au préalable.

### Problèmes connus
* Cette refonte du mode Document était un développement complexe et plusieurs petits bugs cosmétiques peuvent encore se manifester, notamment des problèmes de focus.
* Les dossiers dans la corbeille de votre installation OpenBoard 1.4 sont renommés _Trash:nom_du_dossier dans la version 1.5 et se retrouvent dans Mes Documents. Ils peuvent être mis à la corbeille. 
* Une certaine lenteur dans le déplacement par glisser-déposer des documents/dossiers dans la nouvelle version peut être expérimentée sur macOS.

## Version 1.5.1
### Corrections
* Le choix du fond de page n'était pas maintenu entre les pages des documents ni en quittant le logiciel.
* La copie d’une page d’un document vers un autre situé dans un autre dossier déplaçait aussi le document. 
* Le fichier dmg pour macOS ne s’ouvrait pas sur certaines versions de macOS.

### Problèmes connus
* Cette refonte du mode Document était un développement complexe et plusieurs petits bugs cosmétiques peuvent encore se manifester, notamment des problèmes de focus.
* Les dossiers dans la corbeille de votre installation OpenBoard 1.4 sont renommés _Trash:nom_du_dossier dans la version 1.5 et se retrouvent dans Mes Documents. Ils peuvent être mis à la corbeille. 
* Une certaine lenteur dans le déplacement par glisser-déposer des documents/dossiers dans la nouvelle version peut être expérimentée sur MacOS.
* Le nouveau document créé automatiquement à l'ouverture OpenBoard, s'il n'est pas utilisé, n'est pas supprimé d’OpenBoard si un autre document a été modifié.


## Version 1.5.0
### Nouvelles fonctionnalités
#### Un tout nouveau mode Document
Une refonte majeure du mode Document a été effectuée.

##### Structure arborescente pour les documents
Vous pouvez maintenant créer des structures imbriquées pour organiser votre travail. Le dossier "Documents sans titre" n'est plus pertinent et, s'il existe d'une précédente installation, peut être supprimé. Il est possible d'ajuster la taille de la zone des documents en jouant avec le séparateur vertical situé entre elle et la zone des aperçus.

##### Tri des Documents 
Les documents peuvent être triés, en utilisant le menu déroulant "Type de tri" et l’icône "Ordre de tri" à côté, par date de création, date de modification, ou ordre alphabétique. Une seconde colonne affiche la date de création ou de modification.

##### Des icônes pour les dossiers et documents
De nouvelles icônes ont été ajoutées dans la zone des documents pour améliorer la lisibilité et aider à la navigation.

##### Importer un document ubz
L’importation d’un document ubz s’effectue toujours à sa place initiale dans la hiérarchie des dossiers. Si un document du même nom existe déjà à cet endroit, OpenBoard affiche une fenêtre pour renommer le document importé.

##### Exporter/Importer un dossier
Il est maintenant possible d'exporter un dossier entier (le dossier "Mes Documents" inclus), en utilisant la nouvelle option "Exporter au format OpenBoard (UBX)" dans le menu Exporter. La hiérarchie exportée est conservée à l'importation. Dans ce cas, si des documents du même nom existent déjà aux mêmes endroits, OpenBoard affiche pour chacun d'eux une fenêtre pour renommer les documents importés.

#### Certification Mac
OpenBoard pour MacOS est maintenant signé numériquement, lui permettant d'être reconnu par Gatekeeper.

#### Nouvelles traductions
Des traductions pour l'ukrainien et le hongrois ont été amorcées et ajoutées aux langages supportés.

#### Widgets
Une nouvelle version du widget GraphMe a été intégrée.

### Corrections
* Il n'était plus possible de redimensionner librement le masque.
* L'onglet du panel Bibliothèque pouvait disparaître dans certains cas.

### Problèmes connus
* Cette refonte du mode Document était un développement complexe et plusieurs petits bugs cosmétiques peuvent encore se manifester, notamment des problèmes de focus.
* Les dossiers dans la corbeille de votre installation OpenBoard 1.4 sont renommés _Trash:nom_du_dossier dans la version 1.5 et se retrouvent dans Mes Documents. Ils peuvent être mis à la corbeille. 
* Une certaine lenteur dans le déplacement par glisser-déposer des documents/dossiers dans la nouvelle version peut être expérimentée sur MacOS 

## Version 1.4.1
### Nouvelles fonctionnalités
* Le module podcast utilise maintenant la bibliothèque FFMPEG sous Mac
* Nouvelle version du widget Calculator
* Nouveau widget QR code (grâce à basilstotz)
* Nouvelle traduction en Galicien
* Nouvelle option dans les préférences permettant d'inverser l'ordre de deux écrans projetés (option cachée par défaut)
* Le widget Mask peut maintenant être dupliqué, comme les autres widgets
### Corrections
* Le son d'un podcast ne devrait plus boucler sur des enregistrements longs
* Modification script d'installation pour Ubuntu 16.04 (meilleure gestion de dépendances)
* Corrections pour la traduction en espagnol

## Version 1.4.0
### Nouvelles fonctionnalités
#### Lissage des traits de stylo et surligneur 
Un important travail de lissage et de simplification des traits a été effectué pour réduire la complexité des tracés et donner plus de fluidité à l’écriture. La taille des nouveaux documents OpenBoard annotés est ainsi fortement réduite.
#### Simplification de l’accès aux objets de la librairie
Suppression de la vue détaillée pour les apps, les interactivités, les images, les sons, les vidéos. Ces éléments sont simplement glissés depuis le tiroir de la librairie. Pour placer maintenant une image en fond de page, la glisser sur la page puis utiliser le menu de l’image.
#### Taille du quadrillage de fond d’écran ajustable
La fenêtre de sélection d’arrière-plan offre l’option d’un fond ligné ainsi que l’ajustement de l’espacement du quadrillage ou des lignes.
Cette option est enregistrée dans chaque page du document et la création d’une nouvelle page quadrillée garde le quadrillage choisi précédemment. Mais il est aussi possible d’avoir des fonds de tailles différentes pour chaque page d’un document. Un bouton permet de revenir à l’espacement par défaut d’OpenBoard.
Cette taille est initialisée au démarrage d’OpenBoard pour correspondre à environ 1 cm à l’écran. La taille en pixels dépend donc de la résolution de l’écran sur lequel OpenBoard est lancé. Mais dès ce moment, c’est la taille en pixels qui est enregistrée et utilisée. Contrairement aux versions précédentes d’OpenBoard, la taille du quadrillage par rapport au contenu de la page est donc conservée lors de l’import d’un document sur une autre machine. 
Les outils de géométrie (règle, triangle et compas) sont également ajustés selon la taille du quadrillage, pour qu’un carré corresponde à 1 cm sur l’outil. 
#### Onglet Quadrillage dans les préférences 
Il est maintenant possible de choisir la couleur (parmi une liste) et l’intensité du quadrillage pour les arrière-plans blancs et noirs. Le réglage de l'intensité n'est pas effectif pour des niveaux de zoom inférieurs à ~0,7.
#### Chemin de fer
Les vignettes peuvent maintenant être réordonnées avec le stylet / la souris, d’où la disparition des boutons flèche haut et flèche bas. La taille des icônes de suppression et duplication a été doublée.
#### Module « podcast » (enregistrement d’écran) sur Linux
L’enregistrement d’écran débarque enfin sur Linux, avec une interface identique aux versions Windows et MacOS. L’encodage de la vidéo se fait au moyen des librairies ffmpeg, au format h264 / AAC dans un conteneur MP4 
#### Outil crayon
Dès une certaine taille (fixée dans les préférences), il y a un cercle pointillé représentatif.
#### Mise à jour
La réactivation de la fonction indiquant la disponibilité d’une mise à jour (dès la 1.3.6) a fait apparaître une ligne dans le menu d’OpenBoard (Contrôler la mise à jour). Cette ligne n’est pas utile en situation d’école et un nouveau paramètre dans le fichier de configuration permet de la supprimer.
#### Widgets Planète-Sankore
Le site planete-sankore.org n'étant plus accessible, les apps de recherche de médias (image, audio, vidéo et  flash) ont dû être supprimées.
#### Widget Horloge
Le Widget Horloge présent dans Open-Sankore a été ajouté à la bibliothèque.

### Corrections
- Zoom et déplacement : au sein d’un document, seul le zoom d’une page donnée était conservé, pas le déplacement par l’outil main dans la page. 
- Il y avait perte de la propriété de visibilité / invisibilité en mode écran étendu. 
- Plusieurs corrections apportées sur des groupes contenant des objets invisibles ou verrouillés.
- Boîtes de texte : le redimensionnement par la poignée gauche d'une boite de texte vide causait un déplacement de la boîte.
- Boîtes de texte : perte de curseur en glissant une image ou une forme sur une boîte de texte alors que le curseur était actif.
- Boîtes de texte : crash en saisissant la boîte de texte avec l'outil texte sur la bordure et en le déplaçant.
- Crash en effaçant une partie d'un trait de compas ainsi que la croix centrale (d'un seul coup de gomme).
- Il y avait une perte de données dans le cas où il n’y avait qu’un document.

### Problèmes connus
#### Module podcast Linux
   * La performance est fortement dépendante de la configuration, éviter donc les trop hautes résolutions sur des machines peu performantes.
   * Les dernières images d’un enregistrement peuvent ne pas être ajoutées à la vidéo.
   * Enregistrement lent en mode bureau. 
  
#### Module podcast Mac
   * Le son se répète parfois en boucle.
   * Problèmes de désynchronisation son et image si l’utilisateur interrompt ses annotations.

#### Navigateur web interne
Nombreuses erreurs, particulièrement avec les sites en https. La question se posera dans un avenir proche du maintien ou non, pour des raisons de sécurité, du navigateur interne.

#### Perte de données
La plupart des erreurs entraînant une perte de document ont été résolues. Toutefois, dans certains contextes (utilisation en réseau, machines lentes), certaines fonctionnalités liées à la sauvegarde de données peuvent ne pas fonctionner comme attendu. Par exemple, il est possible que la duplication d’un document se fasse avant que la demande de sauvegarde du document dupliqué ait été traitée par le processus qui en est responsable. Il faut alors supprimer la nouvelle page et rejouer l’opération.
##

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