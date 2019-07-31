# Linux installations en ligne de commande (debian/ubuntu based)

## Description
Sous linux **la plus part** des installations peuvent s'effectuer d'une seule tache en ligne de commande.
 
## Liste des logiciels
### Logiciels obligatoirs
 * **Git**
 * **Compilateurs et debugger C++**
 * **CMake**
 * **Boost**
 * **Valgrind**
### Logiciel recomandé
 * **Ninja** 
 

## Installations

### Git
Dans un terminal exécutez la commande :<br/>
```
sudo apt-get install git
```

### Compilateur et debugger C++
Deux compilateurs possible pour medInria G++ et CLang.
Il est recommander d'utiliser Clang.<br/>
Pour G++, il est probable qu'il soit déjà installer par défault dans votre distibution de linux.<br/>
Installer G++ dans un terminal exécutez la commande :<br/>
```
sudo apt-get install g++
```
<br/>
Pour Clang et en particulier Clang-Tidy est indispansable pour la vérification des règles de codage.<br/>
Installer Clang dans un terminal exécutez la commande :<br/>
```
sudo apt-get install clang clang-tidy
```
<br/>
Pour le debugger, il est probable qu'il soit déjà installer par défault dans votre distibution de linux.<br/>
Installer GDB dans un terminal exécutez la commande :<br/>
```
sudo apt-get install gdb
```

### CMake
Installer CMake, dans un terminal exécutez la commande :<br/>
```
sudo apt-get install cmake cmake-curses-gui cmake-qt-gui
```
**cmake-curses-gui** et **cmake-qt-gui** sont les deuxc interfaces, ligne de commandes et GUI pour contrôler CMake.


### Boost
Installer Boost, dans un terminal exécutez la commande :<br/>
```
sudo apt-get install libboost-all-dev
```

### Valgrind
Installer Valgrind, dans un terminal exécutez la commande :<br/>
```
sudo apt-get install valgrind
```

### Ninja
Ninja remplace make et permet des compilations plus rapides, il est de plus naturellement multi-threads et multi-processus.
Installer Ninja, dans un terminal exécutez la commande :<br/>
```
sudo apt-get install ninja-build
```

## Astuces et conseils
### No LSB modules are available
Supress “No LSB modules are available.” warning: 
```
sudo apt-get install lsb-core 
```
See https://askubuntu.com/questions/230766/how-lsb-module-affects-system-and-can-be-made-available-to-the-system
### OpenGL
Sur certaine distributions légère comme par exemple XUbuntu il est necessaire d'installer exprecement les libs de devellopement OpenGL
```
sudo apt-get install libglew-dev libsdl2-dev libsdl2-image-dev libglm-dev libfreetype6-dev
```

## Résumé des commandes
```
sudo apt-get install git
sudo apt-get install g++ gdb clang clang-tidy 
sudo apt-get install libboost-all-dev
sudo apt-get install cmake cmake-curses-gui cmake-qt-gui
sudo apt-get install valgrind
sudo apt-get install ninja-build
sudo apt-get install libglew-dev libsdl2-dev libsdl2-image-dev libglm-dev libfreetype6-dev
```

## Étape suivante suivante
Installation de Qt et Qt-Creator
**[Qt/Qt-Creator](fr_linux_Qt)**
