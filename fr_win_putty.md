# PuTTY

## Description
PuTTY est un client SSH.
 
## Utilisation
Dans le cadre de medInria **`PuTTY`** apporte la génération des clés SSH.<br/>
**IMPORTANT** Les clés SSH sont indispensables pour les `parties privées` de medInria et facilitent grandement les `transactions avec Github`.

## Pages relatives
 * [Téléchargement](https://the.earth.li/~sgtatham/putty/0.73/w64/putty-64bit-0.73-installer.msi)
 * [Page officielle](https://www.putty.org/)

## Installation

### Procédure
Suivez l'installation par défaut de PuTTY.

### Post installation
Dans une console dans le répertoire de l'utilisateur courant exécutez la commande `mkdir .ssh`<br/>
[[/img/devenv/windows/sshKey.PNG|alt="création du dossier de clé ssh"]]<br/><br/>
Exécutez `PuTTYgen`.<br/><br/>
[[/img/devenv/windows/putty/puttygen_1.PNG|alt="Execution du générateur de clé SSH"]]<br/><br/>
Générez une paire de clé publique/privé en cliquant sur `Generate`, puis agitez la sourie dans le cadre `Key`.<br/>
[[/img/devenv/windows/putty/puttygen_2.PNG|alt="Génération des clés SSH"]]<br/><br/>
Entrez une passphrase et copiez/collez la clé publique OpenSSH dans votre compte github si vous en disposez d'un.<br/>
[[/img/devenv/windows/putty/puttygen_3.PNG|alt="Passphrase de protection des clés SSH"]]<br/><br/>

Sauvegardez les clés privées dans le dossier `.ssh`, avec l'extension `.ppk`.<br/><br/>
[[/img/devenv/windows/putty/puttygen_4.PNG|alt="Exécution du générateur de clé SSH"]]<br/><br/>

### Attention<br/>
Il est important de rester cohérent dans les noms des clés.

## Installation suivante
L’installation suivante est celle de `Git for Windows`.<br/>
**[Git](fr_win_git)**
 
