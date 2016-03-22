## Paquets

La dernière version, 1.3.0 RC 2, peut être obtenue [ici](https://github.com/DIP-SEM/OpenBoard/releases/tag/v1.3.0-rc2). Des installeurs sont mis à disposition pour Windows (>= 7), OS X (>= 10.9) et Ubuntu (14.04 et 16.04).

Cf. [instructions d'installation](https://github.com/DIP-SEM/OpenBoard/wiki/Fr:-installation).

**Notez que ceci est une version expérimentale.** Elle n'est pas encore considérée comme stable, et ne doit donc pas être déployée à grande échelle. Elle est mise à disposition ici pour que n'importe qui puisse la tester en attendant que nous finissions la version 1.3.

## Nouveautés dans la version 1.3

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
- Option "Go to content source" retirée
- Eléments vidéo et audio: divers changements cosmétiques et fonctionnels
    - La barre de progrès s'affiche au passage du curseur sur la vidéo, puis se cache automatiquement lors de la lecture
    - Les médias peuvent être déplacés par un clic sur la zone grise à droite de la barre de progrès
- Taille minimale du compas rétrécie

#### Documents
- Suppression multiple de documents (sélection avec Ctrl/Cmd et/ou Shift)

#### Changements mineurs
- Nouvelles icônes pour les documents .ubz (Windows/OS X)
- Nouvelles icônes pour boutons "page précédente" / "page suivante"
- Ajout de couleurs de crayon (blanc sur blanc; noir sur noir)
- Option "Add to library" retirée pour les applications
- Recherche Google Images retirée
- Meilleure gestion des paramètres et de la sauvegarde des métadonnées des documents (gains potentiels en performance)


*Détails:
- Niveau en Z des éléments sauvegardé et chargé correctement
- Affichage en Z corrigé (plus de problème lors de passage de page et/ou changement de zoom)
- Niveau Z, et position assignés correctement lors de la duplication d'éléments
- Position des traits de crayon sauvegardée et chargée correctement
- Position d'éléments groupés sauvegardée et chargée correctement