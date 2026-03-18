# Dossier de Cours : Saison SC4 - Conteneurs & Orchestration

---

## 1. Introduction à la Conteneurisation (Docker)
Docker permet d'isoler une application et ses dépendances dans un conteneur léger.
* **Philosophie :** "It works on my machine, then we'll ship your machine."
* **Image :** Le modèle immuable (la recette).
* **Conteneur :** L'instance vivante de l'image (le plat servi).

### Commandes de base Docker
* `docker pull [image]` : Télécharge une image depuis DockerHub.
* `docker run -d -p 80:80 --name [nom] [image]` : Lance un conteneur en arrière-plan avec redirection de port.
* `docker ps` : Liste les conteneurs actifs (`-a` pour tous).
* `docker exec -it [nom] bash` : Entre dans le terminal d'un conteneur.
* `docker rm -f [nom]` : Supprime un conteneur.
* `docker rmi [image]` : Supprime une image.

---

## 2. Docker Build & Docker Compose
### Le Dockerfile (Créer sa propre image)
Instructions clés :
* `FROM` : Image de base.
* `RUN` : Commande exécutée lors de la construction.
* `COPY` : Copie de fichiers locaux vers l'image.
* `WORKDIR` : Répertoire de travail.
* `CMD` : Commande par défaut au démarrage du conteneur.

### Docker Compose (Applications multi-conteneurs)
Utilise un fichier `docker-compose.yml` pour orchestrer plusieurs services (ex: Web + Base de données).
* **Commandes :**
    * `docker compose up -d` : Démarre toute l'application.
    * `docker compose down` : Arrête et supprime les ressources.
* **Concepts :**
    * **Volumes :** Persistance des données (éphémère par défaut).
    * **Networks :** Isolation réseau entre les services.
    * **Variables d'env :** Fichier `.env` pour la configuration.

---

## 3. Orchestration avec Docker Swarm
Swarm est l'outil de clustering natif de Docker pour gérer plusieurs serveurs (nœuds).
* **Managers :** Dirigent le cluster et gèrent l'état.
* **Workers :** Exécutent les tâches.
* **Quorum :** Nombre minimal de managers actifs pour maintenir le cluster vivant.

### Commandes Swarm
* `docker swarm init` : Initialise le cluster.
* `docker swarm join --token [TOKEN] [IP]` : Ajoute un nœud au cluster.
* `docker service create --replicas 3 -p 80:80 [image]` : Déploie un service hautement disponible.
* `docker node ls` : Liste les nœuds du cluster.
* `docker stack deploy -c docker-compose.yml [nom_stack]` : Déploie une app complète sur le cluster.

---

## 4. Conteneurs Système : LXC & LXD
Contrairement à Docker (1 conteneur = 1 processus), LXC/LXD simule un système Linux complet (avec init, services, ssh, etc.).

### LXC (Linux Containers)
* Technologie de base utilisée par Proxmox.
* Plus léger qu'une VM car il partage le noyau de l'hôte.

### LXD (Le gestionnaire moderne)
Surcouche à LXC ajoutant une API, une gestion réseau et stockage avancée.
* **Commandes LXD (outil `lxc`) :**
    * `lxc launch images:debian/12 [nom]` : Crée et lance un conteneur.
    * `lxc list` : Affiche les conteneurs.
    * `lxc exec [nom] -- bash` : Accède au terminal.
    * `lxc config set [nom] limits.cpu 2` : Limite les ressources.
    * `lxc snapshot [nom] [nom_snap]` : Crée un instantané.

---

## 5. Comparatif : VM vs Docker vs LXC
| Caractéristique | Machine Virtuelle (VM) | Docker (App) | LXC/LXD (Système) |
| :--- | :--- | :--- | :--- |
| **Isolation** | Forte (Noyau propre) | Moyenne (Partage noyau) | Moyenne (Partage noyau) |
| **OS** | N'importe lequel | Linux (principalement) | Linux uniquement |
| **Poids** | Lourd (Go) | Très léger (Mo) | Léger (~100 Mo) |
| **Démarrage** | Minutes | Secondes | Secondes |
| **Usage** | Isolation totale / Multi-OS | Microservices / CI-CD | Serveurs légers / Labs |