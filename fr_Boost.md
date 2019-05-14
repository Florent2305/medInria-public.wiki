# Boost

## Description
Boost est une collection de bibliothèques logicielles pour le C++.
 
## Utilisation
Dans le cadre de medInria **`Boost`** apporte le support des _polynômes de Legendre_ pour les _harmonique sphérique_.<br/>
Sa mise en oeuvre est présente dans le plugin **`itkDataSHImage`**.

## Pages relatives
 * [Téléchargement](https://dl.bintray.com/boostorg/release/1.70.0/source/boost_1_70_0.7z)
 * [Page officielle](https://www.boost.org/)

## Instalation
### Procédure
Dans un explorateur de fichier, faite un clic droit sur l'archive de boost.<br/>
_Par exemple boost_1_70_0.7z_<br/>

Clikez sur `Extraire les fichiers...`.<br/><br/>
[[/img/devenv/windows/boost/Boost_1.PNG|alt="Extraire les fichiers, menu contextuel"]]<br/><br/><br/><br/>
Effectuer l'extration de préférence dans `C:\`.<br/><br/>
[[/img/devenv/windows/boost/Boost_2.PNG|alt="Choisr l'emplacement"]]<br/><br/><br/><br/>
Renomez si possible le répertoir d'xtration en `C:\boost`.<br/><br/>
[[/img/devenv/windows/boost/Boost_3.PNG|alt="Ancien nom"]]
[[/img/devenv/windows/boost/Boost_4.PNG|alt="Nouveau nom"]]<br/><br/>

### Attention<br/>
Si le répertoir final n'est pas `C:\boost\` CMake pourrait alors ne pas trouver l'emplacement de `boost` tout seul.<br/>
Il faudra alors renseigner manuellement la variable CMake `Boost_INCLUDE_DIR` et vous puvez ignorer la variable `Boost_DIR`.<br/>

## Instalation suivante
L'instalation suivante est celle de Qt5.<br/>
**[Qt](fr_Qt)**
 
