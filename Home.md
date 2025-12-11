# WIKI OUTIL DE METEO EN LIGNE

##🌤️ Méteo.io

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)
![License](https://img.shields.io/badge/license-MIT-yellow)

> Une application  simple et puissante pour gérer vos tâches quotidiennes.

## 📖 Table des matières

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Configuration](#configuration)
- [Roadmap](#roadmap)
- [Contribution](#contribution)
- [Licence](#licence)

## ✨ Fonctionnalités

### - 🌤️ Météo Actuelle
- **À quoi ça sert :** Afficher les informations essentielles immédiatement.
- **Données brutes nécessaires :** Température de l'air, Code météo (nuage/soleil/pluie), Humidité relative.

### - 🌡️ Le Vrai Ressenti
- **À quoi ça sert :** Éviter les mauvaises surprises (ex: il fait 5°C mais le vent glacial donne l'impression qu'il fait -2°C).
- **La logique de calcul :**
    - En Hiver : Utilise le Windchill (*Température + Vitesse du vent*).
    - En Été : Utilise l'Humidex (*Température + Taux d'humidité*).

### - 🧥 Le Conseiller Vestimentaire
- **À quoi ça sert :** Répondre à la question "Comment je m'habille ce matin ?".
- **La logique de calcul :**
    - Analyse la Température (*Froid/Doux/Chaud*).
    - Analyse le Vent (*Ajoute un coupe-vent ?*).
    - Analyse la Pluie (*Ajoute un parapluie ?*).

### - 🚗 Route & Visibilité
- **À quoi ça sert :** Prévenir des risques d'accident ou de ralentissement.
- **Données brutes nécessaires :** Visibilité (en mètres), Précipitations (neige/pluie), Température au sol (risque de verglas).
- ***La logique de calcul :***
    - Si visibilité < 200m = *"Brouillard"*.
    - Si Température < 1°C + Pluie = *"Verglas"*

### - 🧴 Le Gardien Solaire (UV & Bronzage)
- **À quoi ça sert :** Protéger la peau et les yeux des utilisateurs.
- **Données brutes nécessaires :** *Indice UV* (échelle de 0 à 11+).
- ***La logique de calcul :*** Interprète le chiffre UV pour donner un conseil d'action.
 