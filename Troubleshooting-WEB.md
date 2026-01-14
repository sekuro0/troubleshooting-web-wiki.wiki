# Troubleshooting WEB

- **Auteur :** Da Silva Marques Lukas
- **Date :** 14‑01‑2026
- **Situation :** 2
- **IAGs :** Aucun

## 1. Signalement du problème

Notre client WoodyToys nous a signalé que le site web principal ne s’affichait plus. Après avoir lancé la maquette GNS3, j’ai démarré les services réseau de base (DHCP, SOA et DNS) avec les commandes `named` et `dhcpd`. Pour repartir sur une configuration propre, j’ai exécuté le script `repair-config.sh` dans le dossier apache2 du serveur `www`, puis relancé Apache avec `apache2 start`. La page restait introuvable.

## 2. Collecte des symptômes

### Test avec la commande `links`

Pour vérifier le site, j’ai lancé le navigateur en ligne de commande `links`. En saisissant `www.woodytoys.lab`, j’obtenais une erreur 404. En revanche, `blog.woodytoys.lab` s’affichait normalement. Cela montrait que le serveur répondait mais pas pour la bonne URL.
<img width="1244" height="888" alt="Capture_decran_2025-05-26_122622" src="https://github.com/user-attachments/assets/dbb56cbf-0a04-479d-b716-53296e5cabaa" />
<img width="1252" height="863" alt="Capture_decran_2025-05-26_122601" src="https://github.com/user-attachments/assets/969856d1-253f-4e02-891a-4b59f5222e64" />
<img width="1194" height="813" alt="Capture_decran_2025-05-26_122543" src="https://github.com/user-attachments/assets/e293e395-a524-41c1-b07a-bb07e12b3736" />
<img width="1229" height="804" alt="Capture_decran_2025-05-26_122513" src="https://github.com/user-attachments/assets/dedc63fd-a54d-46c3-a7f1-6b77d4e3a70c" />


### Capture avec Wireshark

Afin de comprendre ce qui se passait, j’ai relancé `links http://www.woodytoys.lab` tout en capturant le trafic entre le switch et le PC du directeur avec Wireshark. L’analyse du flux TCP montre que le serveur cherche un fichier `index.html` inexistant et renvoie donc une erreur.

### Vérification des ports avec `netstat`

Pour m’assurer que le serveur web écoute bien, j’ai exécuté `netstat -ptnlu`. Cette commande liste les connexions et les ports ouverts : le port 80 (port HTTP par défaut) était bien actif. Le problème ne venait donc pas du port.

## 3. Diagnostic

Les indices précédents pointent vers une page d’index mal déclarée plutôt qu’un souci de port. J’ai édité le fichier de configuration `/etc/apache2/sites-available/www-woodytoys-lab.conf` avec nano et constaté que la directive `DirectoryIndex` indiquait `home.html` au lieu de `index.html`. Dans le dossier `/var/www/html/www`, le seul fichier présent était `index.html`. Il s’agissait donc simplement d’un mauvais chemin.

## 4. Solution proposée

J’ai modifié la directive pour utiliser `index.html` et redémarré Apache. Après cette modification, l’exécution de `links http://www.woodytoys.lab` affiche correctement la page d’accueil, preuve que l’erreur provenait uniquement du mauvais nom de fichier dans la configuration.
