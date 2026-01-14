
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


<img width="472" height="52" alt="Capture d&#39;écran 2026-01-14 211341" src="https://github.com/user-attachments/assets/a30f0fa0-d45f-46aa-8bc1-7386fbf8464c" />
<img width="572" height="374" alt="Capture d&#39;écran 2026-01-14 212226" src="https://github.com/user-attachments/assets/4dc2307b-66ed-4b97-9f30-74ef72377c61" />

<img width="514" height="58" alt="Capture d&#39;écran 2026-01-14 211404" src="https://github.com/user-attachments/assets/62665bac-862a-4b75-abf5-2b179bbd8097" />
<img width="1072" height="376" alt="Capture d&#39;écran 2026-01-14 211419" src="https://github.com/user-attachments/assets/1de025b6-b3fe-47cf-ba85-7aee4d3921ba" />



### Capture avec Wireshark

Afin de comprendre ce qui se passait, j’ai relancé `links http://www.woodytoys.lab` tout en capturant le trafic entre le switch et le PC du directeur avec Wireshark. L’analyse du flux TCP montre que le serveur cherche un fichier `index.html` inexistant et renvoie donc une erreur.
<img width="574" height="366" alt="Capture d&#39;écran 2026-01-14 212154" src="https://github.com/user-attachments/assets/55057853-b769-4e76-b58f-3f5e8a84de99" />


### Vérification des ports avec `netstat`

Pour m’assurer que le serveur web écoute bien, j’ai exécuté `netstat -ptnlu`. Cette commande liste les connexions et les ports ouverts : le port 80 (port HTTP par défaut) était bien actif. Le problème ne venait donc pas du port.

## 3. Diagnostic

Les indices précédents pointent vers une page d’index mal déclarée plutôt qu’un souci de port. J’ai édité le fichier de configuration `/etc/apache2/sites-available/www-woodytoys-lab.conf` avec nano et constaté que la directive `DirectoryIndex` indiquait `home.html` au lieu de `index.html`. Dans le dossier `/var/www/html/www`, le seul fichier présent était `index.html`. Il s’agissait donc simplement d’un mauvais chemin.

## 4. Solution proposée

J’ai modifié la directive pour utiliser `index.html` et redémarré Apache. Après cette modification, l’exécution de `links http://www.woodytoys.lab` affiche correctement la page d’accueil, preuve que l’erreur provenait uniquement du mauvais nom de fichier dans la configuration.
