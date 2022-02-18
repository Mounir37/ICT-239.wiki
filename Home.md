# ICT-239
<H1>Installation d'un serveur Web</H1></br>

![Infrastructure Visio](./Infrastructure_visio.png)

Identifiant super admin : </br>
ID : **root**</br>
MDP : **root**</br>
Identifiant utilisateurs :</br>
ID : **cpnv**</br>
MDP : **cpnv**</br>

Version du serveur : Linux Debian 11.2 Bullseye
Adresse IP du serveur : 192.168.44.129

<H2>Premier démarrage de linux :</H2>
Éxecuter cette commande en admin :

**nano /etc/apt/sources.list**
![Nano Linux](./Nano_Linux.png)

Ensuite de base c’est censé ressemblé à ça :
![Sources.list](./sources.list.png)

Ensuite ça doit ressembler à ça avec cette commande :

**deb http://debian.ethz.ch/debian stable main contrib non-free**
![Sources.list fini](./sources.list_fini.png)

Après ça quittez et enregistrez
Ensuite exécutez cette commande :

**apt-get update && apt-get upgrade**

Ensuite installez open-ssh sur la machine debian avec cette commande :

**apt-get install openssh-server**

<H2>Créer un compte admin ne demandant pas de mot de passe pour les actions root:</H2>

**apt-get install sudo**<br/>
**sudo useradd [username]**<br/>
**sudo visudo**<br/>

à la ligne ou le compte root est mis en mot de passe ALL, il faut ajouter en dessous cette commande :

**<username> ALL=(ALL) NOPASSWD:ALL**

Sources:</br>
https://milq.github.io/enable-sudo-user-account-debian/</br>
https://unix.stackexchange.com/questions/56765/creating-a-user-without-a-password
