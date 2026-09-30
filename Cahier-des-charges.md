# Cahier des Charges et Spécifications : Jukeboxd

## 1. Présentation du Projet
Jukeboxd est une application web sociale dédiée à la musique, inspirée du modèle de Letterboxd. Elle offre aux utilisateurs un journal d'écoute personnel adossé au catalogue Spotify.

**Objectifs :**
*   Tracer et archiver ses écoutes musicales.
*   Évaluer les albums avec précision.
*   Suivre d'autres profils pour découvrir de nouvelles œuvres.

## 2. Spécifications Fonctionnelles

### Profil Utilisateur
*   **Identité :** Inscription, connexion sécurisée, pseudonyme et photo de profil.
*   **En-tête :** Affichage direct des statistiques (albums écoutés, abonnés) et d'un bouton d'édition du profil.
*   **Navigation :** Interface structurée par onglets (ex: Profil, Albums) pour faciliter l'accès aux données.

### Interactions avec les œuvres
Lorsqu'un utilisateur interagit avec un album, il peut effectuer trois actions :
*   **Journalisation :** Marquer un album comme écouté (avec enregistrement de la date).
*   **Notation :** Attribuer une note visuelle allant de 0.5 à 5 étoiles.
*   **Favoris :** Sélectionner jusqu'à 4 albums phares à afficher en évidence sur son profil.

### Dimension Sociale
*   **Abonnements :** Suivre d'autres utilisateurs via un système asymétrique (followers/following).
*   **Fil d'actualité :** Consulter l'activité récente de son réseau (dernières écoutes et notes attribuées).

## 3. Architecture Technique et Données

### API Spotify et Cache Local
L'application exploite l'API Spotify pour récupérer les métadonnées (ID, titres, pochettes). Afin de garantir des performances optimales et de respecter les limites de l'API, un système de cache local est implémenté : les données d'un album sont enregistrées en base lors de la première interaction. Les affichages suivants interrogent exclusivement la base locale.

### Modèle de Données
La base relationnelle s'articule autour de 4 tables principales :
*   **`Utilisateur` :** Gestion des comptes et des profils.
*   **`Artiste` & `Album` :** Tables de cache des données Spotify, indexées par les clés alphanumériques (VARCHAR) de l'API.
*   **`Interaction_Album` :** Table de liaison (ID Utilisateur + ID Album) regroupant la note (`DECIMAL(2,1)`), le statut favori et la date d'écoute.
*   **`Abonnement` :** Table d'auto-jointure gérant le graphe social.

## 4. Interface Utilisateur (UI/UX) et Contraintes

*   **En-tête :** Logo Jukeboxd aligné à gauche, barre de recherche textuelle verte alignée à droite.
*   **Mise en page :** L'interface valorise les pochettes d'albums.
    *   **Favoris :** Alignement horizontal de 4 grandes pochettes.
    *   **Collection :** Grilles denses (ex: 6 colonnes) incluant la note en étoiles vertes sous chaque pochette.
*   **Navigation :** Présence d'une pagination sous les listes d'albums volumineuses.
*   **Performances & Ergonomie :** Chargement différé (lazy-loading) des images requis pour assurer un affichage sous la seconde. Design entièrement responsive pour les supports mobiles.
*   **Sécurité :** Hachage des mots de passe en base de données et sécurisation des clés d'API Spotify côté serveur.