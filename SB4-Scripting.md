# Dossier de Cours : Saison SB4 - Scripting & Automatisation

---

## 1. Bases de la Programmation
Un script est un programme interprété (exécuté ligne par ligne sans compilation préalable) chargé d'exécuter des actions prédéfinies pour automatiser des tâches.

### Concepts fondamentaux
* **Variables :** Stockent des données en mémoire (chaînes, nombres, booléens).
* **Conditions (If/Else) :** Permettent au script de prendre des décisions.
* **Boucles (For/While) :** Répètent des actions ou parcourent des listes.
* **Fonctions :** Blocs de code réutilisables pour éviter la répétition.
* **Arguments :** Paramètres envoyés au script lors de son lancement.

---

## 2. Windows : Batch (.bat / .cmd)
Le langage historique de Windows, natif et simple pour des tâches basiques.

### Commandes et syntaxe
* `echo off` : Masque l'affichage des commandes exécutées.
* `set /p variable=Texte` : Demande une saisie utilisateur.
* `if %errorlevel% neq 0` : Gestion d'erreurs (vérifie si la dernière commande a échoué).
* **Planification :** Utilisation de `schtasks` pour créer des tâches en ligne de commande.

---

## 3. Windows : PowerShell (.ps1)
L'outil moderne et puissant de Microsoft, orienté **objet** (et non texte).

### Concepts Clés
* **Cmdlets :** Commandes sous forme `Verbe-Nom` (ex: `Get-Service`, `Stop-Process`).
* **Pipeline (`|`) :** Passe des objets complets d'une commande à une autre.
* **Aide :** `Get-Help`, `Get-Command` et `Get-Member` (pour voir les propriétés d'un objet).
* **Remoting :** Possibilité d'exécuter des scripts sur des serveurs distants.

---

## 4. GNU/Linux : Bash (.sh)
Le standard pour l'administration des systèmes Unix/Linux.

### Syntaxe et usage
* **Shebang :** La première ligne doit être `#!/bin/bash`.
* **Permissions :** Un script nécessite le droit d'exécution (`chmod +x script.sh`).
* **Variables :** Déclaration `NOM="Valeur"`, appel `$NOM`.
* **Redirections :** * `>` : Écrase le fichier.
    * `>>` : Ajoute à la fin du fichier.
    * `2>` : Redirige uniquement les erreurs.

---

## 5. Python : Le Langage Polyvalent (.py)
Bien que le titre professionnel mette l'accent sur Bash et PowerShell, Python est devenu incontournable dans les infrastructures modernes pour sa lisibilité et sa puissance. C'est un langage **interprété**, **orienté objet** et **multi-plateforme**.

### Pourquoi Python en Administration Système ?
* **Lisibilité :** Sa syntaxe proche de l'anglais facilite la maintenance des scripts par d'autres techniciens.
* **Bibliothèques (Modules) :** Des milliers de modules prêts à l'emploi (ex: `os`, `sys`, `requests`, `paramiko` pour le SSH).
* **Multi-plateforme :** Un script écrit sur Windows fonctionnera généralement sur Linux sans modification majeure.

### Concepts de base et Syntaxe
* **Variables :** Pas besoin de déclarer le type (ex: `nom = "Serveur01"`).
* **Indentation :** Cruciale en Python ! C'est l'alignement du texte (espaces/tabulations) qui définit les blocs de code (pas d'accolades comme en C ou Java).
* **Entrée utilisateur :** Utilisation de `input()` pour interagir avec l'opérateur.

### Les structures logiques
* **Conditions :**
    ```python
    if usage_disque > 90:
        print("Alerte : Espace critique !")
    else:
        print("Espace suffisant.")
    ```
* **Boucles :** Idéal pour automatiser des actions sur une liste de serveurs.
    ```python
    serveurs = ["SRV-WEB", "SRV-DB", "SRV-AD"]
    for s in serveurs:
        print(f"Vérification de l'état de {s}...")
    ```

### Cas d'usage en infra
1.  **Parsing de logs :** Analyser des fichiers texte complexes pour extraire des statistiques.
2.  **Appels API :** Interagir avec des services Cloud (Azure/AWS) ou des outils de supervision (Zabbix/Netbox).
3.  **Automatisation réseau :** Configurer des équipements via des bibliothèques comme *Netmiko* ou *Napalm*.

---

## 6. Gestion de versions : Git & GitHub
### Git (Local)
Outil de versioning pour suivre l'historique des modifications.
* `git init` : Initialise un dépôt.
* `git add .` : Prépare les fichiers (Staging).
* `git commit -m "message"` : Enregistre une version.
* `git log` : Affiche l'historique.

### GitHub (Distant)
Plateforme d'hébergement pour collaborer et sauvegarder son code.
* `git clone [url]` : Copie un dépôt distant.
* `git push` : Envoie les modifications vers le serveur.
* `git pull` : Récupère les dernières modifications du serveur.

---

## 7. Planification de Tâches
### Windows
* **Planificateur de tâches (GUI) :** `taskschd.msc`.
* **GPO :** Pour déployer des scripts au démarrage ou à la connexion sur tout un parc.

### Linux (Cron)
* **Crontab :** Fichier de configuration des tâches planifiées.
* **Syntaxe :** `m h dom mon dow commande` (Minutes, Heures, Jour du mois, Mois, Jour de la semaine).
* **Anacron :** Utilisé pour les machines qui ne sont pas allumées 24h/24 (exécute les tâches manquées au démarrage).

---

## 8. Bonnes Pratiques de Scripting
1. **Chemins absolus :** Toujours utiliser `/var/log/mon.log` plutôt que `mon.log`.
2. **Commentaires :** Expliquer le "pourquoi" du code.
3. **Journalisation (Logs) :** Rediriger les sorties vers un fichier pour audit.
4. **Gestion d'erreurs :** Prévoir ce qui se passe si un dossier ou un fichier est manquant.