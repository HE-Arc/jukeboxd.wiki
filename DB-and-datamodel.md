# MCD 

```plantuml
@startuml

entity "Utilisateur" as user {
  * id_utilisateur : INT <<PK>>
  --
  pseudo : VARCHAR
  email : VARCHAR
  mot_de_passe : VARCHAR
}

entity "Artiste" as artiste {
  * id_spotify_artiste : VARCHAR <<PK>>
  --
  nom : VARCHAR
}

entity "Album" as album {
  * id_spotify_album : VARCHAR <<PK>>
  --
  titre : VARCHAR
  pochette_url : VARCHAR
  date_sortie : DATE
  id_spotify_artiste : VARCHAR <<FK>>
}

entity "Interaction_Album" as interaction {
  * id_utilisateur : INT <<FK>>
  * id_spotify_album : VARCHAR <<FK>>
  --
  note : DECIMAL(2,1)
  est_favori : BOOLEAN
}

artiste "1" -- "1..*" album : "A composé"
user "1" -- "0..*" interaction : "Évalue / Écoute"
album "1" -- "0..*" interaction : "Est évalué par"

@enduml
```

<img width="657" height="635" alt="image" src="https://github.com/user-attachments/assets/47637ec5-044c-4748-80d3-bad130892194" />

--- 

# MLD 

```plantuml
@startuml
hide circle
skinparam linetype ortho
skinparam roundcorner 5
skinparam class {
    BackgroundColor White
    ArrowColor #2C3E50
    BorderColor #2C3E50
}

entity "Utilisateur" as user {
  * id_utilisateur : INT <<PK>>
  --
  pseudo : VARCHAR
  email : VARCHAR
  mot_de_passe : VARCHAR
}

entity "Artiste" as artiste {
  * id_spotify_artiste : VARCHAR <<PK>>
  --
  nom : VARCHAR
}

entity "Album" as album {
  * id_spotify_album : VARCHAR <<PK>>
  --
  titre : VARCHAR
  pochette_url : VARCHAR
  date_sortie : DATE
  * id_spotify_artiste : VARCHAR <<FK>>
}

entity "Interaction_Album" as interaction {
  * id_utilisateur : INT <<PK>> <<FK>>
  * id_spotify_album : VARCHAR <<PK>> <<FK>>
  --
  note : DECIMAL(2,1)
  est_favori : BOOLEAN
}

artiste ||--o{ album : "id_spotify_artiste"
user ||--o{ interaction : "id_utilisateur"
album ||--o{ interaction : "id_spotify_album"

@enduml
```

<img width="640" height="565" alt="image" src="https://github.com/user-attachments/assets/034ce58e-8aca-4491-a4c5-81d49289f12f" />

