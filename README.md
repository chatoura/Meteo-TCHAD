# 🌤️ Météo Tchad

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Vanilla JS](https://img.shields.io/badge/Tech-Vanilla%20JS-323330?logo=javascript)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![OpenWeatherMap](https://img.shields.io/badge/Data-OpenWeatherMap-0088CC?logo=openweathermap)](https://openweathermap.org/api)

> **Application web interactive** affichant les prévisions météorologiques sur **7 jours** pour **11 villes du Tchad**, avec carte interactive, interface responsive et design moderne — **100% en HTML/CSS/JS vanilla**.

![Météo Tchad – Aperçu](https://via.placeholder.com/900x450/e0f7fa/1a237e?text=M%C3%A9t%C3%A9o+Tchad+-+Application+Web+Responsive)

## 🌍 À propos

**Météo Tchad** est une application légère et accessible permettant à tout utilisateur — citoyen, agriculteur, voyageur ou institution — de consulter facilement les prévisions météorologiques pour les principales villes du Tchad. Conçue sans framework, sans backend et sans dépendances lourdes, elle fonctionne **immédiatement dans tout navigateur moderne**, même hors ligne.

<img width="561" height="634" alt="Capture d’écran du 2025-10-16 10-31-21" src="https://github.com/user-attachments/assets/2015cfe8-5402-45e8-b0d4-42230a396429" />


## ✨ Fonctionnalités

- 📍 **11 villes couvertes** :  
  N'Djamena, Moundou, Sarh, Abéché, Mongo, Bongor, Koumra, Pala, Doba, Ati, Faya-Largeau  
  (représentant les régions sud, centre et nord du pays)

- 🗺️ **Carte interactive avec Leaflet**  
  Carte du Tchad générée dynamiquement avec des **marqueurs géolocalisés**. Clic sur un marqueur → popup avec bouton « Voir la météo ».

- 📱 **Interface 100 % responsive**  
  Optimisée pour mobile, tablette et desktop grâce à CSS Grid, Flexbox et media queries.

- 📅 **Prévisions sur 7 jours**  
  - Températures minimale et maximale (°C)  
  - Conditions météo (ex: « Ensoleillé », « Averses »)  
  - Icônes intuitives (soleil, nuage, pluie, orage)  
  - Données centrées autour de **midi local** pour plus de pertinence

- 🌦️ **Données en temps réel**  
  Fournies par l’**API OpenWeatherMap** (endpoint *5-day / 3-hour forecast*), mise à jour toutes les 3 heures.

- 🔍 **Double méthode de sélection**  
  - Clic sur la **carte**  
  - Clic sur les **boutons sous la carte**

- ⏳ **Gestion des états**  
  Messages clairs pour : aucune sélection, chargement, erreur réseau.

---

## 🛠️ Technologies utilisées

- **HTML5 / CSS3 / JavaScript (ES6+)**  
  Code **100 % vanilla** — léger, rapide, facile à maintenir.

- **[Leaflet.js](https://leafletjs.com/)**  
  Bibliothèque open-source de **42 Ko** pour cartes interactives mobile-first.  
  → Fonctionne sur tous les navigateurs (desktop & mobile).  
  → Supporte les marqueurs, popups, tuiles OpenStreetMap.

- **[OpenWeatherMap API](https://openweathermap.org/api)**  
  Données météo gratuites (1 000 appels/jour).  
  → Endpoint utilisé : **5 Day / 3 Hour Forecast** (inclus dans l’abonnement gratuit).

- **[Font Awesome](https://fontawesome.com/)**  
  Icônes vectorielles modernes pour une meilleure compréhension visuelle.

- **[Google Fonts – Inter](https://fonts.google.com/specimen/Inter)**  
  Police lisible, moderne et gratuite, conçue pour les interfaces numériques.

- **Aucun backend requis**  
  Application **statique** → déployable gratuitement sur GitHub Pages, Netlify ou Vercel.

---

## 🚀 Utilisation

1. **Clonez le projet** :
   ```bash
   git clone https://github.com/chatoura/Meteo-TCHAD.git
   cd Meteo-TCHAD

   🙌 Auteur 

Développé par Chatoura 
Projet réalisé dans le cadre d’un défi de développement web frontend. 
 
💬 Remerciements 

    OpenWeatherMap  – Données météo fiables et gratuites  
    Leaflet  – Bibliothèque légère et puissante pour cartes interactives  
    OpenStreetMap  – Données cartographiques libres  
    Font Awesome  – Icônes modernes et intuitives
     

    🇹🇩 Un outil simple au service du Tchad — parce que l’information météo est essentielle pour tous. 
     

 
