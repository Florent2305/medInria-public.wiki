# Tortoise Git

## Description
Tortoise Git provides graphical management for Git and have an excellent integration with-in Windows Explorer. <br/>
He is the strict equivalent for Git Tortoise SVN for SVN.
 
## Use
As part of medInria ** `Tortoise Git` ** brings a lot of graphic flexibility and provides TortoiseGitPlink. <br/>

## Related pages
 * [Download] (https://download.tortoisegit.org/tgit/2.8.0.0/TortoiseGit-2.8.0.0-64bit.msi)
 * [Official page] (https://tortoisegit.org/)

## Installation
### Process

Run the installer. <br/> <br/>
Select `TortoiseGitPlink`. <br/>
[[/Img/devenv/windows/tortoise/tortoise_1.PNG|alt="TortoiseGitPlink "]] <br/>
Choose the Tortoise language, English is recommended to keep the consistency with the usual vocabulary of GIT. <br/>
[[/Img/devenv/windows/tortoise/tortoise_2.PNG|alt="Langue "]] <br/>
Specify, the location of the Git executable if this is not automatically filled, by default the path should be `C: \ Program Files \ Git \ bin`. <br/>
[[/img/devenv/windows/tortoise/tortoise_3.PNG|alt="Git bin Path "]] <br/> <br/>
Enter your name or nickname and your developer email. <br/>
[[/Img/devenv/windows/tortoise/tortoise_4.PNG|alt="Identité "]] <br/>
Make sure that SSH is set to `TortoiseGitPlink` and` Credential helper` on `manager`. <br/>
It may be a good idea to continue customizing the installation with `Advanced ...`. <br/>
[[/img/devenv/windows/tortoise/tortoise_5.PNG|alt="Athentication and credential store "]] <br/> <br/>

### Post installation
Open the `System Properties` of Windows. <br/>
[[/Img/devenv/windows/sshVar_1.PNG]] <br/>
Click on `Environment variables ...`. <br/>
[[/img/devenv/windows/sshVar_2.PNG|alt="System Properties "]] <br/> <br/>
Click on the `New ...` button at the bottom to create a new system variable. <br/>
[[/img/devenv/windows/sshVar_3.PNG|alt="Environmental variables "]] <br/> <br/>
Name the variable `GIT_SSH` and set it to the full path to` TortoiseGitPlink.exe`. <br/>
[[/img/devenv/windows/sshVar_4.PNG|alt="New System Variable "]] <br/> <br/>

### Warning
 * Wrong options can make the source download embed in CMakes and ultimately in Visual Studio inoperative. <br/>
 * The creation of the variable `GIT_SSH` is essential for Git to be able to use ssh key authentication on a console or integrate with compiler chains.

## Next step
Clone the git repository of medInria.