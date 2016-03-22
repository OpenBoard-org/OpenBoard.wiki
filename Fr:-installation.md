# Installation d'OpenBoard

## Installeurs
Des installeurs sont fournis pour Windows (>= 7), OS X (>= 10.9) et Ubuntu (14.04 et 16.04).


#### Ubuntu 14.04

OpenBoard 1.3 dépend de Qt 5.5, qui n'est pas fourni dans les dépôts standard d'Ubuntu 14.04. Il est par contre disponibles dans le [PPA beineri](https://launchpad.net/~beineri). 

Avant d'installer OpenBoard, il suffit d'éxecuter les commandes suivantes pour installer Qt:

    sudo add-apt-repository ppa:beineri/opt-qt551-trusty
    sudo apt-get update
    sudo apt-get install qt-latest


## Depuis le code source

#### OpenBoard-ThirdParty
Les librairies tierces, du dépôt [OpenBoard-ThirdParty](https://github.com/DIP-SEM/OpenBoard-ThirdParty), doivent être compilées avant OpenBoard. Des instructions de compilation sont incluses dans le répertoire de chaque librairie.

#### OpenBoard
OpenBoard peut être compilé avec qmake, soit dans Qt Creator, soit dans le terminal:

    qmake OpenBoard.pro -spec=macx-clang
    make

(Remplacez `macx-clang` par `linux-g++` ou `win32`, selon votre plateforme.)


#### Compilation sur Windows

- Attention à installer la version de Qt compilée avec `msvc2010`, ainsi que Visual Studio C++ 2010.
- Les librairies tierces (xpdf, freetype et quazip) doivent être compilées dans le même mode (`release` ou `debug`) qu'OpenBoard. MSVC n'aime pas linker un binaire en mode `release` avec un autre en mode `debug`.

#### Compilation sur Linux

Pour avoir accès à toutes les fonctionnalités, Qt 5.5 doit être lié avec gstreamer 1.0. Il est recommandé d'utiliser les paquets disponibles sur le PPA beineri (comme décrit ci-dessus), ou de compiler Qt depuis la source avec l'option `-gstreamer 1.0`.

Compiler sans cette option rendra impossible la lecture des fichiers multimedia. Ceci est dû à un bug de Qt -- deux librairies (multimedia et webkit) sont liées par défaut à deux versions différentes de gstreamer (0.1 et 1.0), ce qui cause des conflits lors de l'exécution.