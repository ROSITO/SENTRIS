# SENTRIS
# 🚀 SaaS Cybersécurité PME --- README Complet

Ce projet propose une plateforme de cybersécurité pensée pour les PME :
simple, intelligente, continue et actionnable.\
L'objectif est d'agir comme un **DSI cybersécurité automatisé**, capable
d'auditer, détecter, corriger et anticiper.

------------------------------------------------------------------------

# 1. Vision

Les PME manquent de temps, de compétences et de budget pour se protéger
correctement. Elles deviennent des cibles idéales pour les ransomwares,
le phishing massif ou les mauvaises configurations cloud.

Ce SaaS ne doit pas être un énième tableau de bord.\
C'est un **chef d'orchestre** qui : - observe, - corrèle, - priorise, -
guide, - et corrige automatiquement.

------------------------------------------------------------------------

# 2. Problématiques ciblées

-   Postes non patchés.\
-   MFA absent.\
-   Ports exposés sans raison.\
-   Mots de passe compromis.\
-   Droits cloud mal configurés.\
-   Aucune vision pour la direction.\
-   Aucun outil simple de remédiation.

------------------------------------------------------------------------

# 3. Fonctionnalités principales

## 3.1 Audit continu

Analyse permanente de : - exposition internet (DNS, ports, certificats,
technologies), - configuration Microsoft 365 / Google Workspace, -
sécurité des postes, - comptes dormants, - fuites d'identifiants.

## 3.2 Priorisation intelligente

Le système ne montre que les risques réellement exploitables : -
vulnérabilités actives, - MFA manquant, - port critique exposé, -
utilisateur à haut risque, - fuite d'identifiants liée à un compte
actif.

## 3.3 Remédiation guidée

Chaque alerte inclut : - explication simple, - lien direct vers la zone
à corriger, - procédure pas à pas.

## 3.4 Automatisation

Selon les droits accordés : - MFA forcé, - désactivation de comptes, -
suppression de clés API, - correction de configuration cloud, -
application automatique de patchs.

## 3.5 Simulation d'attaque

-   phishing personnalisé,
-   usurpation de domaine,
-   tests d'accès réseau,
-   simulation interne "safe" de ransomware.

## 3.6 Cartographie dynamique

Carte vivante des postes, utilisateurs, droits et risques.

## 3.7 Rapport de direction

Document auto-généré pour cadrer : - l'état réel de la sécurité, - les
actions réalisées, - les risques critiques résiduels, - les priorités
business.

------------------------------------------------------------------------

# 4. Architecture technique

## 4.1 Vue générale

    Frontend (Vue/React)
            |
    API Gateway (GraphQL/REST)
            |
    Backend microservices (Node/Go/Python)
            |
    PostgreSQL / Redis / S3
            |
    Agents (poste + cloud connectors)

## 4.2 Technologies recommandées

### Frontend

-   Vue.js ou React\
-   TailwindCSS\
-   ECharts / Chart.js

### Backend

-   Node.js pour la rapidité d'itération\
-   Go pour les scanners réseau\
-   Python pour la corrélation et l'analyse

### Stockage et orchestration

-   PostgreSQL\
-   Redis\
-   S3-compatible\
-   Kubernetes

### Agents

-   Rust ou Go\
-   Faible empreinte CPU/ram\
-   Transmission chiffrée, rotation automatique des clés

------------------------------------------------------------------------

# 5. Détail des modules

## 5.1 Module Cloud (M365 / Google)

-   MFA
-   droits administrateurs
-   partages externes
-   règles mail dangereuses
-   comptes dormants

## 5.2 Module Exposition Internet

-   Scan DNS
-   Ports ouverts
-   Certificats SSL
-   Détection de technologies vulnérables

## 5.3 Module Postes Clients

-   Patchs manquants
-   Antivirus
-   Chiffrement
-   Versions obsolètes
-   Droits admin abusifs

## 5.4 Module Fuites

-   Recherche automatique Dark Web
-   Surveillance par domaine
-   Vérification mots de passe compromis

## 5.5 Corrélation avancée

Exemple : - Utilisateur sans MFA\
- Poste non patché\
- Accès financier\
- Mot de passe compromis

→ **"Point d'entrée le plus probable pour une attaque."**

## 5.6 Automatisation

-   application baselines CIS,
-   MFA forcé,
-   suppression clés API non utilisées,
-   désactivation comptes inutilisés.

## 5.7 Simulation d'attaque

-   phishing,
-   tests réseau,
-   ransomware simulé.

## 5.8 Rapports dirigeants

-   PDF hebdomadaire,
-   recommandations business,
-   suivi des risques dans le temps.

------------------------------------------------------------------------

# 6. Roadmap Produit

## Phase 0 --- Prototype (2 mois)

-   Scan internet
-   M365 MFA
-   Dashboard simple

## Phase 1 --- MVP (4 mois)

-   Agent Windows
-   Corrélation basique
-   Remédiations guidées
-   Dashboard final

## Phase 2 --- Lancement (6 mois)

-   Agents macOS & Linux
-   Automatisation MFA
-   Simulation phishing
-   Rapport direction complet

## Phase 3 --- Version Pro

-   Baselines CIS auto
-   Simulation ransomware
-   Modèle ML prédictif

## Phase 4 --- Expansion

-   Mode MSSP
-   Marketplace de connecteurs
-   SIEM externes

------------------------------------------------------------------------

# 7. Modèle économique

## Abonnement mensuel

**10 à 14 € / utilisateur / mois**\
(minimum : 10 utilisateurs)

## Extensions

-   Phishing : +2 € / utilisateur\
-   Ransomware simulé : +3 € / utilisateur\
-   Pack RGPD : +100 € / mois\
-   Mode MSSP : prix dégressif

## Services

-   Audit initial : 1490 €\
-   Mise en conformité : 2990 €\
-   Intervention d'urgence : 4990 €

------------------------------------------------------------------------

# 8. Pitch commercial

> **Un copilote cybersécurité pour PME.**
>
> Il analyse l'entreprise en continu, détecte les risques, corrige
> automatiquement ce qui peut l'être et guide le dirigeant sur les
> actions prioritaires.\
> En 24 heures, une PME devient cyber-durcie, sans recruter un seul
> expert.

------------------------------------------------------------------------

# 9. Ébauche UI / UX

## Principes

-   3 écrans maximum
-   actions immédiates
-   zero jargon technique
-   code couleur simple

## Écran 1 --- Vue d'ensemble

-   Score global\
-   3 risques critiques\
-   Carte dynamique\
-   Bouton "Corriger tout"

## Écran 2 --- Liste des risques

-   Vulnérabilités
-   MFA manquant
-   Ports exposés
-   Fuites détectées
-   Bouton "Corriger" sur chaque élément

## Écran 3 --- Historique & validation

-   Actions automatiques
-   Actions manuelles
-   Score dans le temps

------------------------------------------------------------------------

