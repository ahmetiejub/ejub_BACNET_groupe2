# Projet ESP32 BacNet - Rendu Final

Ce dépôt contient le code source du projet final BacNet optimisé pour ESP32.

## 🚀 Procédure d'installation et de déploiement

Pour que le projet fonctionne correctement, il est impératif de suivre les deux étapes clés ci-dessous :

### 1. Configuration des requêtes PPPos
Le bon fonctionnement des communications dépend entièrement de la configuration des requêtes **PPPos**. 
- Veuillez vous référer au document interne : `Procédure de mise en place de la requête ppos`.
- Assurez-vous que tous les paramètres réseau et les identifiants sont correctement renseignés dans les fichiers de configuration avant le flashage.

### 2. Flashage de la carte
Le code est optimisé pour une cible matérielle spécifique.
- **Cible :** ESP32-S3
- Dans votre IDE , veillez à bien sélectionner le modèle **ESP32-S3** avant de lancer la compilation.

Une fois ces deux points vérifiés, "ça roule comme sur des roulettes" ! 🎡

---

## 🛠️ Matériel requis
* Microcontrôleur : ESP32-S3
* Environnement de développement compatible (ESP-IDF recommandé)

## 📋 Note
Si vous rencontrez des problèmes de connexion, vérifiez à nouveau la validité de la configuration PPPos.
