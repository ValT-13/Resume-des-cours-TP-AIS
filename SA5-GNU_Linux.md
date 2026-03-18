# Dossier de Cours : Saison A5 - GNU/Linux

---

## 1. Introduction et Histoire
### Qu'est-ce que Linux ?
[cite_start]Linux n'est pas un système d'exploitation complet, c'est un **noyau** (kernel) créé en 1991 par Linus Torvalds[cite: 22, 23]. [cite_start]Pour obtenir un OS utilisable, on y ajoute les outils du projet **GNU** (créé par Richard Stallman), d'où l'appellation correcte **GNU/Linux**[cite: 26].

### Les Distributions
[cite_start]Une distribution est un ensemble de logiciels libres assemblés autour du noyau Linux[cite: 28].
* [cite_start]**Grandes familles** : Debian (parent de Ubuntu, Mint), Arch Linux, Red Hat (parent de Fedora)[cite: 31].
* [cite_start]**Différence majeure** : Le gestionnaire de paquets (`apt` pour Debian, `pacman` pour Arch, `rpm/dnf` pour Red Hat)[cite: 37].

---

## 2. Architecture et Composants du Système
[cite_start]Un système Linux est un assemblage de "briques" logicielles[cite: 21]:
* **Le Shell** : L'interpréteur de commandes (CLI). [cite_start]Le plus courant est **Bash**[cite: 24, 25].
* [cite_start]**Init / Gestionnaire de services** : Le premier programme lancé (souvent `systemd`)[cite: 21].
* [cite_start]**Environnement de bureau (DE)** : Gnome, KDE Plasma, XFCE, etc.[cite: 58].
* [cite_start]**Gestionnaire de fenêtres (WM)** : Gère le placement des fenêtres (ex: i3, Compiz)[cite: 60, 61].
* [cite_start]**Serveur Graphique** : Xorg ou Wayland[cite: 21].

---

## 3. Notions de Base et Ligne de Commande (CLI)
### Le Système de Fichiers
Contrairement à Windows, il n'y a pas de lettres de lecteurs (C:, D:). [cite_start]Tout part de la **racine `/`**[cite: 43].
* [cite_start]**Chemin absolu** : Part de la racine (ex: `/home/user/doc.txt`)[cite: 43].
* [cite_start]**Chemin relatif** : Part du dossier actuel (ex: `Documents/doc.txt`)[cite: 43].

### Éditeurs de texte en CLI
Indispensables pour modifier les fichiers de configuration :
* [cite_start]**Vim** : Puissant mais complexe (système de modes)[cite: 56].
* [cite_start]**Nano** : Plus simple et intuitif pour les débutants[cite: 57].

---

## 4. Gestion des Utilisateurs et Groupes
### Fichiers de configuration critiques
* [cite_start]`/etc/passwd` : Liste les comptes utilisateurs, leur UID (ID numérique), GID (ID de groupe) et shell par défaut[cite: 66].
* [cite_start]`/etc/shadow` : Contient les mots de passe chiffrés et les règles d'expiration[cite: 67].
* [cite_start]`/etc/group` : Liste les groupes et leurs membres[cite: 65].

### Commandes de gestion
* [cite_start]`useradd` / `userdel` : Ajouter ou supprimer un utilisateur[cite: 65].
* [cite_start]`groupadd` : Créer un nouveau groupe[cite: 65].
* [cite_start]`usermod -aG [groupe] [user]` : Ajouter un utilisateur à un groupe secondaire[cite: 65, 71].
* [cite_start]`id` : Afficher l'UID et les groupes de l'utilisateur actuel[cite: 71].

---

## 5. Permissions et Droits d'Accès
[cite_start]Le système Unix utilise trois types de droits : **r** (lecture), **w** (écriture), **x** (exécution)[cite: 76]. [cite_start]Ils s'appliquent au Propriétaire (**u**), au Groupe (**g**) et aux Autres (**o**)[cite: 79].

### Modification des droits (`chmod`)
* [cite_start]**Syntaxe symbolique** : `chmod u+x script.sh` (donne l'exécution au propriétaire)[cite: 79].
* **Syntaxe octale** (r=4, w=2, x=1) :
    * [cite_start]`chmod 644 fichier` (rw-r--r--) : Classique pour un fichier[cite: 80].
    * [cite_start]`chmod 755 dossier` (rwxr-xr-x) : Classique pour un répertoire ou binaire[cite: 80].

### Modification du propriétaire (`chown`)
* [cite_start]`chown [user]:[group] [fichier]` : Change le propriétaire et le groupe[cite: 77].
* [cite_start]`chown -R [user] [dossier]` : Change le propriétaire récursivement dans tout le dossier[cite: 77].

---

## 6. Administration avec Sudo
[cite_start]`sudo` (Substitute User Do) permet d'exécuter des commandes avec les privilèges d'un autre utilisateur (généralement **root**) sans quitter sa session[cite: 82, 85].

### Configuration : `/etc/sudoers`
* [cite_start]**NE JAMAIS éditer directement** : Utilisez toujours la commande `visudo` pour vérifier la syntaxe avant de sauvegarder[cite: 86].
* [cite_start]**Ajouter un admin** : Sous Debian/Ubuntu, il suffit souvent d'ajouter l'utilisateur au groupe `sudo` : `usermod -aG sudo [user]`[cite: 91].

### Commandes utiles
* [cite_start]`sudo -l` : Liste les droits sudo autorisés pour l'utilisateur actuel[cite: 91].
* [cite_start]`sudoedit [fichier]` : Éditer un fichier protégé de manière sécurisée[cite: 94].
* [cite_start]`tail -f /var/log/auth.log | grep sudo` : Surveiller les logs des commandes passées via sudo[cite: 93].

---

## 7. Gestion du Hardware et des Périphériques
Sous Linux, "tout est fichier". Les périphériques sont représentés dans le dossier `/dev`.

### Surveillance des ressources
* `top` ou `htop` : Monitoring en temps réel du CPU, de la RAM et des processus.
* `free -h` : État de la mémoire vive (utilisée, libre, cache, swap).
* `df -h` : Occupation de l'espace disque sur les partitions montées.
* `lsblk` : Affiche la topologie des disques et des blocs.
* `vmstat 1` : Statistiques sur la mémoire, les processus et les interruptions.

### Identification du matériel
* `lspci -v` : Liste tous les périphériques PCI (cartes réseau, GPU, contrôleurs).
* `lsusb -v` : Liste tous les périphériques USB connectés.
* `dmesg` : Affiche les messages du noyau (très utile pour voir si un périphérique est détecté au branchement).
    * `dmesg -w` : Suit les messages du noyau en direct.

### Modules du noyau (Drivers)
* `lsmod` : Liste les modules actuellement chargés en mémoire.
* `modinfo [nom_module]` : Affiche les détails d'un module (version, auteur).
* `sudo modprobe [nom_module]` : Charge un module et ses dépendances.
* `sudo modprobe -r [nom_module]` : Décharge un module proprement.

---

## 8. Gestion des Paquets et Logiciels
Chaque famille de distribution possède son propre gestionnaire pour installer, mettre à jour et supprimer des logiciels.

### Famille Debian / Ubuntu (outil `apt`)
* `sudo apt update` : Actualise la liste des paquets disponibles dans les dépôts.
* `sudo apt upgrade` : Met à jour tous les paquets installés vers la dernière version.
* `sudo apt install [paquet]` : Installe un nouveau logiciel.
* `sudo apt remove [paquet]` : Désinstalle un logiciel.
* `sudo apt search [mot_clé]` : Cherche un paquet dans les dépôts.
* `sudo dpkg -i [fichier.deb]` : Installe un paquet local manuellement.

### Famille Red Hat / Fedora / CentOS (outil `dnf` ou `yum`)
* `sudo dnf check-update` : Liste les mises à jour disponibles.
* `sudo dnf upgrade` : Applique les mises à jour.
* `sudo dnf install [paquet]` : Installe un logiciel.
* `sudo rpm -ivh [fichier.rpm]` : Installe un paquet local RPM.

### Famille Arch Linux (outil `pacman`)
* `sudo pacman -Syu` : Synchronise les dépôts et met à jour le système.
* `sudo pacman -S [paquet]` : Installe un paquet.

---

## 9. Compilation de programmes depuis les sources
Parfois, un logiciel n'existe pas en paquet ou on veut une version spécifique. On compile alors le code source (souvent en C).

### Prérequis (Build Tools)
* Debian/Ubuntu : `sudo apt install build-essential`
* Red Hat : `sudo dnf groupinstall "Development Tools"`

### Workflow classique (Le trio gagnant)
1. `./configure --prefix=/usr/local` : Vérifie les dépendances et prépare la compilation.
2. `make -j$(nproc)` : Lance la compilation (utilise tous les cœurs du CPU).
3. `sudo make install` : Copie les fichiers compilés dans le système.

---

## 10. Journaux du Système (Logs)
C'est l'outil n°1 pour le dépannage.

### Méthode classique (Fichiers texte dans `/var/log/`)
* `/var/log/syslog` (ou `/var/log/messages`) : Journal général du système.
* `/var/log/auth.log` (ou `/var/log/secure`) : Tentatives de connexion, sudo, SSH.
* `tail -f /var/log/syslog` : Affiche les nouvelles lignes de log en temps réel.

### Méthode moderne (`systemd-journald`)
* `journalctl -xe` : Affiche les dernières erreurs avec des explications détaillées.
* `journalctl -f` : Suit les logs en temps réel (équivalent de `tail -f`).
* `journalctl -u [nom_service]` : Affiche uniquement les logs d'un service spécifique (ex: `ssh`).
* `journalctl --since "10 min ago"` : Filtre les événements des 10 dernières minutes.

---

## 11. Téléphonie IP avec Asterisk
Asterisk est un autocommutateur téléphonique privé (PBX) open-source.

### Concepts clés
* **SIP (Session Initiation Protocol)** : Protocole de signalisation pour établir les appels.
* **Dialplan** : Le "cerveau" d'Asterisk. Il définit ce qui arrive à un appel lorsqu'il entre (rediriger, messagerie, musique d'attente).
* **Fichiers de configuration importants** :
    * `/etc/asterisk/sip.conf` (ou `pjsip.conf`) : Configuration des comptes utilisateurs (extensions).
    * `/etc/asterisk/extensions.conf` : Configuration du Dialplan (les règles de routage).

### Exemple simple de Dialplan (extensions.conf)
```ini
[interne]
exten => 100,1,Answer()         ; Répondre
exten => 100,2,Playback(hello)  ; Jouer un son
exten => 100,3,Hangup()         ; Raccrocher