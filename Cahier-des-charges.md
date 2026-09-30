# Cahier des Charges et Spécifications : Jukeboxd

## 1. Présentation du Projet
Jukeboxd est une application web inspirée de Letterboxd mais pour la musique. Elle offre aux utilisateurs de référencer les albums qu'ils ont écouté et de les noter. 

**Objectifs :**
*   Tracer et archiver ses écoutes musicales
*   Évaluer les albums
*   Consulter les albums de nos abonnements

## 2. Spécifications Fonctionnelles

### Profil Utilisateur
*   **Identité :** Inscription, connexion sécurisée, pseudonyme
*   **En-tête :** Affichage des statistiques (albums écoutés, abonnés) et bouton d'édition du profil
*   **Navigation :** Interface structurée (Profil, Albums)

### Interactions avec les œuvres
Lorsqu'un utilisateur interagit avec un album, il peut effectuer trois actions :
*   **Journalisation :** Marquer un album comme écouté
*   **Notation :** Attribuer une note allant de 0.5 à 5 étoiles
*   **Favoris :** Choisir jusqu'à 4 albums à afficher son profil (favoris)

### Dimension Sociale
*   **Abonnements :** Suivre d'autres utilisateurs, consulter leur profil via la barre de recherche

## 3. Architecture Technique et Données

### API Spotify et Cache Local
L'application utilise l'API Spotify pour récupérer les données. Afin de garantir de bonnes performances et de respecter les limites de l'API, les données d'un album sont enregistrées en base lors de la première interaction. Ensuite, les affichages suivants interrogent la base.

### Modèle de Données
La base de données comprend 4 tables principales :
*   **`Utilisateur` :** Gestion des comptes et des profils
*   **`Artiste` & `Album` :** Tables de cache des données Spotify
*   **`Interaction_Album` :** Table de liaison regroupant la note et le statut de favori
*   **`Abonnement` :** Table gérant les interactions entre les utilisateurs 

## 4. Interface Utilisateur (UI/UX) et Contraintes

*   Voir maquettes : [https://github.com/jukeboxd/layouts](https://github.com/HE-Arc/jukeboxd/wiki/Artistic-direction-and-layouts)