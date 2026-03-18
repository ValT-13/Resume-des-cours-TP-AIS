# Dossier de Cours : Saison B3 - Supervision & Monitoring

---

## 1. Introduction à la Supervision
La supervision consiste à surveiller en continu l'état des systèmes, des applications et des infrastructures informatiques.

### Supervision vs Monitoring
* **Monitoring :** Se concentre sur la **collecte de données** brutes en temps réel (ex: le CPU est à 80%).
* **Supervision :** C'est l'étape supérieure. Elle **analyse** les données collectées pour prendre des décisions, déclencher des alertes (alerting) ou automatiser des actions correctives (ex: redémarrer un service si le monitoring indique qu'il est tombé).

### Les enjeux
* **Disponibilité :** Garantir que les services sont accessibles 24h/24.
* **Performance :** Identifier les goulots d'étranglement avant qu'ils ne ralentissent les utilisateurs.
* **Sécurité :** Détecter des comportements anormaux (ex: pic de trafic inhabituel).
* **Anticipation :** Planifier les investissements (ex: voir que le disque dur sera plein dans 3 mois).

---

## 2. Le Protocole SNMP (Simple Network Management Protocol)
SNMP est le "langage universel" de la supervision réseau. Il permet de gérer et surveiller des équipements variés (switchs, routeurs, serveurs, imprimantes) à distance.

### Architecture SNMP (3 composants)
1. **Le Manager (Serveur de supervision) :** Il interroge les équipements et centralise les données (ex: Zabbix, Centreon, Nagios).
2. **L'Agent :** Un petit logiciel installé/activé sur l'équipement à superviser qui répond aux questions du Manager.
3. **La MIB (Management Information Base) :** Une base de données (sorte d'annuaire) qui liste toutes les informations que l'équipement peut donner. Chaque info a un identifiant unique appelé **OID** (Object Identifier), représenté par une suite de chiffres (ex: `.1.3.6.1.2.1.1.5.0` pour le nom du système).

### Les versions du protocole
* **SNMPv1 :** Historique, peu sécurisé (mot de passe en clair).
* **SNMPv2c :** Le plus utilisé aujourd'hui. Plus performant, mais toujours pas de chiffrement (sécurité par "communauté").
* **SNMPv3 :** La version recommandée. Apporte l'**authentification** et le **chiffrement** des échanges.

### Fonctionnement : Polling vs Traps
* **Polling (Requêtes GET) :** Le Manager demande périodiquement à l'Agent : "Quel est ton état ?". C'est le mode par défaut.
* **Traps (Alertes) :** L'Agent envoie spontanément une alerte au Manager si un événement grave survient (ex: une alimentation grille, un port de switch tombe).

---

## 3. Gestion des Incidents et Alerting
### Seuils et Criticité
Pour éviter d'être inondé de notifications inutiles, on définit des seuils :
* **Warning (Avertissement) :** Le seuil est atteint mais le service fonctionne (ex: disque rempli à 80%).
* **Critical (Critique) :** Le service est interrompu ou va l'être imminemment (ex: CPU à 100%, service Apache arrêté).

### Bonnes pratiques
* **Éviter le "bruit" :** Trop d'alertes tue l'alerte. Il faut affiner les seuils pour ne recevoir que les incidents qui nécessitent une action humaine.
* **Escalade :** Si l'alerte n'est pas traitée par le technicien de niveau 1 après 30 min, elle est envoyée au niveau 2.
* **Auto-remédiation :** Programmer le système pour qu'il tente de relancer un service automatiquement avant d'appeler l'administrateur.

---

## 4. Outils de supervision courants
* **Zabbix :** Très puissant, tout-en-un, idéal pour les serveurs et le réseau.
* **Centreon :** Basé sur le moteur Nagios, très populaire en France pour ses tableaux de bord.
* **Grafana :** Principalement utilisé pour la visualisation de données (beaux graphiques) en complément d'autres outils comme Prometheus.