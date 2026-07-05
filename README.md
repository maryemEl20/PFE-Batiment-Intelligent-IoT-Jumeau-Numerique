​

# Vers un Bâtiment Administratif Intelligent basé sur l'IoT et le Jumeau Numérique 3D

![Jumeau numérique 3D](media/simulation%203d.png "Jumeau numérique 3D")

**Projet de Fin d'Études — Master d'Excellence en Ingénierie Informatique et Systèmes Embarqués**Centre d'Excellence IT — Faculté des Sciences d'Agadir

| ![](https://img.shields.io/badge/statut-défendu-success) | ![](https://img.shields.io/badge/année-2026-blue) | ![](https://img.shields.io/badge/organisme-Wilaya%20d'Agadir-orange) |
| --- | --- | --- |

***

## 👩‍🎓 Informations générales

| | |
| --- | --- |
| **Auteure** | Maryem EL-BOUCHTI |
| **Projet** | Projet de Fin d'Études (PFE) |
| **Formation** | Master d'Excellence en Ingénierie Informatique et Systèmes Embarqués (IISE) |
| **Établissement** | Faculté des Sciences d'Agadir — Centre d'Excellence IT |
| **Encadrant académique** | Pr. Amine Rghioui |
| **Encadrant professionnel** | M. Ahmed Chirmata — Wilaya d'Agadir |
| **Organisme d'accueil** | Wilaya d'Agadir |
| **Durée du stage** | **4 mois** |
| **Année universitaire** | 2025–2026 |

***

## 📖 Résumé du projet

Ce projet transforme le **bâtiment administratif de la Wilaya d'Agadir** en bâtiment intelligent en combinant :

* un réseau de **capteurs IoT (ESP32)** pour la collecte de données environnementales en temps réel ;
* un **jumeau numérique 3D** interactif reproduisant fidèlement les bureaux et leurs équipements ;
* des **fonctionnalités d'intelligence artificielle** (chatbot, recommandations intelligentes et prédiction de consommation) ;
* un **suivi énergétique et photovoltaïque** des équipements (climatiseurs, ordinateurs, imprimantes, éclairage et panneaux solaires).

Le système est entièrement déployé sur le **réseau local interne** de la Wilaya, sans recours au cloud, afin de garantir la confidentialité et la sécurité des données d'une infrastructure publique.

***

## 🎯 Objectifs

* Monitorer en temps réel la température, l'humidité, la qualité de l'air (CO₂), la luminosité, la présence et l'état des portes.
* Visualiser le bâtiment et les bureaux pilotes dans un environnement 3D interactif (Three.js).
* Contrôler à distance les équipements électriques.
* Générer automatiquement des alertes en cas d'anomalie ou de gaspillage énergétique.
* Suivre la consommation électrique et la production photovoltaïque.
* Fournir des recommandations intelligentes grâce à un chatbot et à un modèle de prédiction.

***

## 🧩 Architecture du système

Deux bureaux pilotes ont été instrumentés selon deux approches complémentaires :

* **Bureau 1 :** simulation Wokwi (ESP32 virtuel) relayée par **Node-RED** vers InfluxDB afin de valider la logique métier.
* **Bureau 2 :** ESP32 physique connecté directement au broker **MQTT (Mosquitto)** et aux équipements réels.

***

## 📊 Résultats obtenus

* ✅ Surveillance environnementale en temps réel.
* ✅ Jumeau numérique 3D interactif du bâtiment.
* ✅ Contrôle intelligent des équipements électriques.
* ✅ Détection automatique des anomalies.
* ✅ Tableau de bord énergétique complet.
* ✅ Suivi de la production photovoltaïque.
* ✅ Chatbot intelligent d'assistance.
* ✅ Prédiction de la consommation énergétique par régression linéaire.

***

## 🎥 Démonstration vidéo

Ou directement dans le dépôt :

**📁** `media/VfinaleHautql.mp4`

> Si GitHub n'affiche pas directement la vidéo dans l'aperçu, cliquez sur le fichier `media/VfinaleHautql.mp4` pour la lire ou la télécharger.

***

## 🛠️ Technologies utilisées

* ESP32
* Arduino IDE
* MQTT (Mosquitto)
* Node-RED
* Three.js
* JavaScript
* HTML / CSS
* Bootstrap
* InfluxDB
* MySQL
* Python
* Wi-Fi
* Wokwi
* Chart.js

***

## 📄 Documentation

Le dépôt comprend également un article scientifique présentant une synthèse du projet.

📘 **Article scientifique (PDF)** : Article-Maryem EL-BOUCHTI.pdf

Le document couvre notamment :

* le contexte et les objectifs du projet ;
* l'architecture proposée ;
* les technologies utilisées ;
* les principaux résultats obtenus ;
* les perspectives d'amélioration.

## 👤 Auteure

**Maryem EL-BOUCHTI**

Master d'Excellence en Ingénierie Informatique et Systèmes Embarqués (IISE)

Faculté des Sciences d'Agadir
