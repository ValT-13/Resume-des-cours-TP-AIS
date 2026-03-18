# Dossier de Cours : Saison C1 - Gestion de Projet

---

## 1. Qu'est-ce qu'un Projet ?
Un projet est une **entreprise temporaire** (début et fin définis) initiée dans le but de fournir un produit, un service ou un résultat **unique**, avec des ressources limitées (budget, humain, temps).

### Caractéristiques d'un projet IT
* **Objectif clair :** Répondre à un besoin métier.
* **Contraintes :** Techniques (interopérabilité), financières, de sécurité et de délais.
* **Livrables :** Documentation, infrastructure fonctionnelle, code, etc.

---

## 2. Le Cycle en V (Méthode Classique)
Modèle d'organisation structuré et prévisible où chaque phase de conception correspond à une phase de vérification.

### Les étapes clés
1. **Analyse des besoins & Spécifications :** Ce que veut le client.
2. **Conception (Générale et Détallée) :** Comment on va le construire.
3. **Réalisation :** La phase de "build".
4. **Tests (Unitaires, Intégration, Validation) :** Vérifier que ça marche.
5. **Recette & Déploiement :** Livraison finale.

* **Avantages :** Structure rassurante, documentation complète, idéal pour les gros déploiements d'infrastructure (ex: migration de datacenter).
* **Limites :** "Effet tunnel" (le client ne voit le résultat qu'à la fin), manque de flexibilité face au changement.

---

## 3. L'Approche Agile & le Manifeste
L'Agilité n'est pas une méthode mais une philosophie basée sur 4 valeurs et 12 principes. Elle privilégie la collaboration avec le client et la réactivité au changement plutôt que la planification rigide.

### Scrum : Le framework Agile le plus utilisé
Scrum organise le travail en cycles courts appelés **Sprints** (1 à 4 semaines).

* **Les Rôles :**
    * **Product Owner (PO) :** Porte la vision du produit et priorise les besoins.
    * **Scrum Master :** Garant de la méthode, lève les obstacles.
    * **Equipe de réalisation :** Ceux qui font le travail.
* **Les Artefacts :**
    * **Product Backlog :** Liste de toutes les tâches à faire.
    * **Sprint Backlog :** Tâches sélectionnées pour le Sprint en cours.
    * **Incrément :** Le produit partiel mais fonctionnel à la fin du Sprint.
* **Les Rituels :** Sprint Planning, Daily Scrum (15 min par jour), Sprint Review, Retrospective.

---

## 4. Outils de Structuration et de Suivi
Pour ne pas se perdre, on utilise des outils visuels :

### PBS (Product Breakdown Structure)
Découpage graphique du produit final en sous-produits (ex: Serveurs, Réseau, Documentation). On se concentre sur **QUOI** livrer.

### WBS (Work Breakdown Structure)
Découpage du projet en tâches et sous-tâches. On se concentre sur **COMMENT** faire.

### Kanban & Communication
* **Tableau Kanban :** Visualisation du flux de travail (À faire / En cours / Terminé).
* **Parties prenantes (Stakeholders) :** Il est crucial d'identifier qui influence le projet (Direction, Utilisateurs, Fournisseurs) pour adapter la communication.
* **REX (Retour d'Expérience) :** Analyse à la fin du projet pour identifier les succès et les échecs afin de s'améliorer.

---

## 5. DevOps
Le DevOps est la fusion des cultures **Développement (Dev)** et **Opérations (Ops)**.
* **Objectif :** Livrer plus vite et plus souvent avec une meilleure qualité.
* **Piliers :** Automatisation (CI/CD), Supervision, Culture collaborative.

---

## 6. Analyse et Gestion des Risques
Le risque est un événement incertain qui, s'il survient, impacte négativement le planning, le budget, la qualité ou la sécurité.

### Composantes du risque
Un risque se définit par trois éléments :
* **La Cause :** L'origine (ex: matériel vieillissant).
* **L'Événement :** Ce qui pourrait se passer (ex: panne serveur).
* **La Conséquence :** L'impact (ex: arrêt de la production).

### Évaluation de la Criticité
Pour prioriser les actions, on utilise le calcul suivant : 
**Criticité = Probabilité (1 à 3) x Impact (1 à 3)**
* **1-2 (Vert) :** Risque acceptable.
* **3-6 (Orange) :** Risque à surveiller.
* **9 (Rouge) :** Action immédiate requise.

### Stratégies de traitement
1. **Évitement :** Supprimer la cause du risque.
2. **Atténuation (Réduction) :** Réduire la probabilité ou l'impact (ex: installer un onduleur).
3. **Transfert :** Déplacer la responsabilité sur un tiers (ex: assurance, outsourcing).
4. **Acceptation :** Décider de ne rien faire car le coût du traitement est trop élevé par rapport au risque (tout en continuant de surveiller).

---

## 7. Sécurité du Système d'Information (SI)
Un projet doit toujours s'intégrer dans la politique de sécurité globale de l'entreprise (**Security by Design**).

### Concepts Clés
* **Menace :** Action potentielle nuisible (ex: ransomware, inondation).
* **Vulnérabilité :** Faiblesse exploitable (ex: OS non mis à jour).
* **Incident :** L'événement réel avec impact négatif.

### SMSI (Système de Management de la Sécurité de l'Information)
Référentiel (souvent basé sur l'ISO 27001) qui permet de piloter la sécurité via une boucle d'amélioration continue :
* **Identification :** Actifs critiques et risques.
* **Maintien :** Déploiement des mesures et sensibilisation.
* **Amélioration :** Actions correctives et préventives.

### Méthode EBIOS RM
Méthode de l'ANSSI pour évaluer les risques. Elle fonctionne par ateliers pour identifier les scénarios de menace (qui peut attaquer, pourquoi et comment) afin de déterminer les mesures prioritaires.

---

## 8. Continuité et Reprise (PCA / PRA)
Ces plans garantissent la survie de l'organisation en cas de sinistre majeur.

* **PCA (Plan de Continuité d'Activité) :** Mesures pour **maintenir** les activités critiques sans interruption (ex: redondance en temps réel).
* **PRA (Plan de Reprise d'Activité) :** Mesures pour **reconstruire** et redémarrer après un arrêt (ex: restauration depuis des sauvegardes).

### Points de vigilance en projet
* **Redondance :** Éliminer les **SPOF** (Single Point of Failure) au niveau matériel, réseau et applicatif.
* **Sauvegardes :** Définir quoi sauvegarder, la fréquence et **tester obligatoirement la restauration**.
* **Supervision :** Prévoir dès la conception les seuils d'alerte et les dashboards pour le futur passage en production ("le RUN").

---

## 9. Synthèse des Livrables Projet (Bilan)
Pour valider un projet, les documents suivants sont souvent exigés :
* **DAF (Dossier d'Architecture Final)**.
* **Dossier d'Exploitation** (procédures pour les techniciens).
* **Documentation de bascule** (PRA/PCA).
* **REX (Retour d'Expérience)** : Analyse des succès et échecs pour les projets futurs.