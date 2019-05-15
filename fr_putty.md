# PuTTY

## Description
PuTTY est un client SSH.
 
## Utilisation
Dans le cadre de medInria **`PuTTY`** apporte la génération des clés SSH.<br/>
**IMPORTANT** Les clés SSH sont indispensable pour les `parties privées` de medInria et facilite grandement les `transactions avec github`.

## Pages relatives
 * [Téléchargement](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.71-installer.msi)
 * [Page officielle](https://www.putty.org/)

## Instalation
### Procédure
Suivez l'instalation par défault de PuTTY.
### Post instalation
Dans une console dans le répertoir de l'utilisateur courant executtez la commande `mkdir .ssh`<br/>
[[/img/devenv/windows/sshKey.PNG|alt="création du dossier de clé ssh"]]<br/><br/>
Executez `PuTTYgen`.<br/><br/>
[[/img/devenv/windows/putty/puttygen_1.PNG|alt="Execution du generateur de clé SSH"]]<br/><br/>
Générez une paire de clé publique/privé en cliquant sur `Generate`, puis agitez la sourie dans le cadre `Key`.<br/>
[[/img/devenv/windows/putty/puttygen_2.PNG|alt="Génération des clés SSH"]]<br/><br/>
Entrez une passphrase et copiez/collez la clé publique OpenSSH dans votre compte github si vous en disposez d'un.<br/>
[[/img/devenv/windows/putty/puttygen_3.PNG|alt="Passphrase de protection des clés SSH"]]<br/><br/>
Sauvgardez les cles dans le dossier .ssh<br/><br/>
[[/img/devenv/windows/putty/puttygen_4.PNG|alt="Execution du generateur de clé SSH"]]<br/><br/>

### Attention<br/>
Il est important de resté cohérant dans les nom des clés.

## Instalation suivante
L'instalation suivante est celle de `Git for Windows`.<br/>
**[Git](fr_git)**
 
