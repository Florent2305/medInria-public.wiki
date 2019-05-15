# Git for Windows

## Description
Git for Windows est, comme son nom l'indique, le client Git.
 
## Utilisation
Dans le cadre de medInria **`Git for Windows`** permet de versionner le code source et d'éffectuer les transactions avec GitHub.<br/>

## Pages relatives
 * [Téléchargement](https://github.com/git-for-windows/git/releases/download/v2.21.0.windows.1/Git-2.21.0-64-bit.exe)
 * [Page officielle](https://gitforwindows.org/)

## Instalation
### Procédure
Executez l'instaleur de `Git for Windows`.<br/><br/>
[[/img/devenv/windows/git/git_1.PNG|alt=""]]<br/><br/>
Sélectionnez votre éditeur prérférer pour que GIT puisse l'utiliser, par exemple Notepad++ si vous l'avez déjà installer.<br/>
[[/img/devenv/windows/git/git_2.PNG|alt="Sélection de l'éditeur de texte"]]<br/><br/>
Sélectionnez `Git from the command line and also from 3rd-party sofware` et ne surtout pas utiliser `Use Git from Git Bash only`.<br/>
[[/img/devenv/windows/git/git_3.PNG|alt="Rendre Git accessible aux autres logiciels types CMake et Visual"]]<br/><br/>
Sélectionnez `Use the native Windows Secure Channel Library`.<br/>
[[/img/devenv/windows/git/git_4.PNG|alt="Windows Secure Channel Library"]]<br/><br/>
Sélectionnez `Checkout Windows-style, commit Unix-style line endings`.<br/>
[[/img/devenv/windows/git/git_5.PNG|alt="Styles des fin de lines"]]<br/><br/>
Il est fortement recommander d'utiliser l'option `Use Windows' default console windows`, ceci présente une bonne intégration avec CMake et Visual Studio.<br/>
[[/img/devenv/windows/git/git_6.PNG|alt="Option de console"]]<br/><br/>
Finalisation de l'instalation.<br/>
[[/img/devenv/windows/git/git_7.PNG|alt="fin"]]<br/><br/>

### Attention<br/>
De mauvaise option peuve rendre le téléchargement de source intégrer aux CMakes et donc infiné à Visual Studio inopérand.

## Instalation suivante
L'instalation suivante est celle de `Tortoise Git`.<br/>
**[Tortoise](fr_tortoise)**
 
