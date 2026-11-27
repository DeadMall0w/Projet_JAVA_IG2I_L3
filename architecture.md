```py
Cav21/
├── bdd/                                # Configuration et base de donnée (exporté au format .sql) + jeux de donnée exemple
├── doc/                                # fichier de documentation  (architecture, explication fichier) 
├── livrable/                           # Livrables exigés pour le rendu (UML, Synoptique, Mockups)
└── src/
    ├── resources/
    │   ├── config/
    │   │   └── db                      # Paramètres JDBC (url, user, mdp)le Look&Feel et lance la fenêtre)
        │
        ├── model/                      # [COUCHE DONNÉES - Entités POJO]
        │   ├── boisson/
        │   │   ├── Boisson.java        # Classe mère abstraite (nom, degré alcool, millésime, noteMoyenne)
        │   │   ├── Vin.java            # Hérite de Boisson (cépage, appellation, couleur, région, pays)
        │   │   ├── AutreAlcool.java    # Hérite de Boisson avec type à définir (champ texte)
        │   │   └── Famille.java        # Cuvée, nom de marque, heure, numéro de cuve
        │   ├── stock/
        │   │   ├── AchatBouteille.java # quantité, prixAchat, dateAchat, dateProduction, format, lieu/caviste
        │   │   ├── Emplacement.java    # Casier / étagère de la cave
        │   │   └── Fournisseur.java    # Caviste, domaine, grande surface (nom, adresse, coordonnées GPS)
        │   └── consommation/
        │       ├── Degustation.java    # Historique de sortie (date, note, commentaire, quantitéBue)
        │       └── Evenement.java      # Regroupe les dégustations d'une même soirée (pour le Recap)
        │
        ├── db_link/                    # [COUCHE ACCÈS AUX DONNÉE]
        │   ├── DatabaseConnection.java # Singleton gérant la Connection JDBC et le chargement des scripts SQL (peut être pas nécessaire)
        │   ├── BaseRepository.java     # Méthodes utilitaires JDBC (PreparedStatement)
        │   ├── mapper/                 #### Transcription du sql vers de l'objet java
        │   │   ├── BoissonMapper.java  # Instancie Vin ou AutreAlcool selon la colonne discriminante SQL
        │   │   ├── LotBouteilleMapper.java # Hydrate LotBouteille + Emplacement + Fournisseur + Boisson
        │   │   ├── FournisseurMapper.java  # Transforme un ResultSet en objet Fournisseur
        │   │   ├── ProductionMapper.java   # Transforme un ResultSet en objet Production
        │   │   └── DegustationMapper.java  # Transforme un ResultSet en Degustation / Evenement
        │   │   └── AutreMapper.java        # Autres mappage à faire
        │   ├── Boisson.java            # Requêtes SQL (PreparedStatement) : filtres par type, recherches
        │   ├── Bouteille.java          # Requêtes SQL de stock, valorisation financière, provenance
        │   ├── Fournisseur.java        # Requêtes SQL CRUD des fournisseurs
        │   ├── Production.java         # Requêtes SQL pour les rappels de récolte / étapes à venir
        │   └── Degustation.java        # Requêtes SQL d'agrégation (GROUP BY, SUM) pour le "Cav21 Wrapped"
        │   └── Autre.java
        │
        ├── service/                    # [COUCHE LOGIQUE MÉTIER & ALGORITHMES]
        │   ├── CaveService.java        # Ajout de lots, déstockage, vérification capacité emplacements (CRUD)
        │   ├── GeoService.java         # Agrégation des bouteilles par pays/région pour la carte du monde
        │   └── RecapService.java       # Moteur de calcul du "Wrapped" (streaks, alcool pur, permis perdus)
        │
        └── ui/                         # [COUCHE INTERFACE GRAPHIQUE SWING]
            ├── MainFrame.java          # Fenêtre principale avec barre de navigation latérale (CardLayout)
            ├── theme/
            │   └── AppTheme.java       # Charte graphique centralisée (couleurs, polices, boutons custom)
            └── panels/                 # Écrans principaux (1 fichier = 1 onglet)
                ├── DashboardPanel.java # Vue d'ensemble + alertes de récolte + KPI rapides
                ├── InventairePanel.java# Liste/filtres (Vins & Autres alcools), ajout de lot, dégustation
                ├── WorldMapPanel.java  # Carte du monde interactive de provenance des bouteilles
                ├── FournisseurPanel.java# Gestion des fournisseurs et statistiques d'achat
                ├── ProductionPanel.java# Suivi de sa propre production de vin + calendrier de rappels
                └── RecapWrappedPanel.java# Écran type "Spotify/YouTube Wrapped" (statistiques décalées)
```