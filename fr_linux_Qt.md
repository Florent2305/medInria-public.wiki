# Boost

## Description
Qt est une boîte à outils de widgets libre et open source permettant de créer des interfaces utilisateur graphiques ainsi que des applications multi-plateformes s'exécutant sur diverses plates-formes logicielles et matérielles.
 
## Utilisation
Il sert de base à l'interface graphique de medInria  et assure en plus une abstraction du système d'exploitation par exemple pour le chargement de plugin.

## Pages relatives
 * [Téléchargement](https://www.qt.io/download-thank-you)
 * [Page officielle](https://www.qt.io/)

## Instalation
Deux options s'offre à vous. L'instalation avec l'installeur officiel qui permet de bénéficier des dernière versions de Qt, c'est la **solution fortement recommander** ou l'instalationvia les dépots de pakages apt en ligne de commande.
### Procédure Graphique
Apres avoir télécharger le fichier de l'installeur donnez lui les droits d'execution puis lancez l'installation de Qt soit directement pour une installation local à votre user ou avec sudo pour une installation système.<br/>

Cliquez sur `Skip` à moins que vous ne vouliez travailler avec un compte Qt.<br/>
[[/img/devenv/windows/qt/Qt_1.PNG|alt="Passer la demande de compte Qt"]]<br/><br/><br/><br/>
Sélectionnez le répertoire d'instalation de préférence dans `C:\Qt`.<br/>
[[/img/devenv/windows/qt/Qt_2.PNG|alt="Choisr l'emplacement"]]<br/><br/><br/><br/>
Sélectionnez la version de Qt correspondant au Visual Studio choisi, ici MSVC 2017 64-bits.<br/>
[[/img/devenv/windows/qt/Qt_3.PNG|alt="Choisr l'emplacement"]]<br/><br/><br/><br/>
L'installation prend un certain temps.<br/>
[[/img/devenv/windows/qt/Qt_4.PNG|alt="Choisr l'emplacement"]]<br/><br/><br/>

### Procédure ligne de commande
Installer Qt, dans un terminal exécutez la commande :<br/>
```
sudo apt-get install cmake qt5-default
```


## Installation suivante
Fin des installations
 
