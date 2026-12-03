Services Reseaux Avances Dr. GUEYE

TP : Mise en place du protocole SSH

1 ) installation de ssh

. sudo apt update : pour mettre a jour

. sudo apt install openssh-server : demander a kaly de telecharger le
ssh et tout le package

. sudo systemctl enable ssh : demarre le ssh automatique

. sudo systemctl start ssh : demarre le ssh

NB : puis que jai déjà installer le ssh jai directement commencer par
lutiliser

2)  2.  Connexion SSH depuis le client :

ssh username@adresse_ip_du_serveur : sur ma machine windows je remplace
username par le nom de mon compte kaly linux et ladress pas laddress de
kaly . je peux le verifier en tapant la commande hostname -I :
┌──(djamal㉿kalilinux)-\[\~\]

└─\$ hostname -I

192.168.1.33

3.  Configuration des clés SSH :

```{=html}
<!-- -->
```
1)  Générer une paire de clés SSH sur la machine serveur :

Configuration de l'authentification SSH par clé

Pour réaliser cette manipulation, j'ai utilisé Kali Linux comme serveur
et Windows comme client.

Tout d'abord, j'ai vérifié que le client SSH était disponible sur
Windows, puis j'ai établi une connexion SSH entre les deux machines.

Ensuite, j'ai généré une paire de clés SSH de type ED25519 sur Windows à
l'aide de la commande ssh-keygen -t ed25519.

J'ai récupéré la clé publique avec la commande type
\$env:USERPROFILE.ssh`\id`{=tex}\_ed25519.pub, puis je l'ai copiée dans
le fichier authorized_keys de Kali Linux.

Enfin, j'ai configuré les permissions du dossier .ssh et du fichier
authorized_keys avec les commandes chmod 700 et chmod 600.

Le but de cette manipulation est de permettre à Windows de se connecter
à Kali Linux par authentification SSH à l'aide des clés, sans devoir
saisir le mot de passe du compte à chaque connexion.

4.  Tunnel ssh en ligne de commande

Premierement je dois installer le server apache qui est specialer pour
lhebergement des pages web .

Sudo apt update pour actualiser

Sudo apt install apache2 -y pour installer

Cas pratique :

Mise en place d'un tunnel SSH avec Apache

Pour cette manipulation, j'ai utilisé Kali Linux comme serveur et
Windows comme client.

Tout d'abord, j'ai installé le serveur web Apache sur Kali Linux avec la
commande sudo apt install apache2 -y.

Ensuite, j'ai démarré le service Apache et vérifié son fonctionnement
avec les commandes systemctl status apache2 et curl http://127.0.0.1.
J'ai ainsi confirmé que le serveur web fonctionnait correctement.

Après cela, depuis Windows, j'ai créé un tunnel SSH avec la commande :

ssh -L 1024:127.0.0.1:80 nom_utilisateur@192.168.1.33

Cette commande permet de rediriger le port local 1024 de Windows vers le
port 80 d'Apache sur Kali Linux à travers une connexion SSH sécurisée.

Enfin, j'ai ouvert le navigateur de Windows et accédé à l'adresse
http://127.0.0.1:1024. La page d'accueil Apache s'est affichée
correctement.

Cette manipulation m'a permis de comprendre le fonctionnement d'un
tunnel SSH et la redirection de ports pour accéder à distance à un
service web de manière sécurisée.

TP : Configuration et Utilisation de VNC et NoVNC

Question 1 - 6

Quesion 6-7

Partie 2 : Connexion depuis une Machine Cliente :

Partie 3 : Sécurisation de la Connexion VNC avec un Tunnel SSH

Configuration du Tunnel SSH :

Cette commande ssh -L 5901:127.0.0.1:5901 djamal@192.168.1.33 crée un
tunnel sécurisé entre le port 5901 du client et le serveur, en chiffrant
le trafic VNC. 2. Connexion au Serveur VNC via le Tunnel

Connexion au Serveur VNC via le Tunnel :

Vérification du Chiffrement :

TP : Mise en Place d'un Accès noVNC pour le Contrôle à Distance via un
Navigateur Web

Étape 1 : Installation du Serveur VNC et de noVNC

Installation de Websockify

sudo apt install python3-pip -y

sudo pip3 install websockify

Étape 2 : Configuration du Serveur VNC

> **Remarque :** Le document original contient 22 image(s)/capture(s)
> d'écran. Elles ne sont pas intégrées dans cette conversion Markdown
> textuelle.
