# Collection des remarques importantes


## Description

 
## 7-Zip
Référez-vous à l'étape de post-installation.<br/>
[7-Zip Attention](fr_7zip#Post installation)

## Boost
Si le répertoire final n'est pas `C:\boost\` CMake pourrait alors ne pas trouver l'emplacement de `boost` tout seul.<br/>
Il faudra alors renseigner manuellement la variable CMake `Boost_INCLUDE_DIR` et vous pouvez ignorer la variable `Boost_DIR`.<br/>
[Boost Attention](fr_boost#Attention)

## Qt
Avec Qt vient l'IDE QtCreator, si vous souhaitez l'utiliser il faudra quand même installer Visual Studio pour avoir le compilateur.<br/>
[Qt Attention](fr_Qt#Attention)

## CMake
Il est déconseillé d'ajouter CMake au path système car il vient avec certaines dll de Qt qui pourrait entrer en conflit avec la version installer de Qt.
Les disfonctionnements provoqués par ce genre de problème sont difficile à identifier clairement, le débogage de cette situation peut-être complexe.
[CMake Attention](fr_CMake#Attention)

## Visual Studio
Si vous utilisez une `version plus récente`, assurez-vous juste que la version n’est pas trop récente, principalement, pour `CMake` et `Qt`.<br/>
[CMake Attention](fr_CMake#Utilisation)