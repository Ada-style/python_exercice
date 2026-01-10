# Analyse de la Planification des Transports

## Description du Projet
Ce projet a pour objectif d'analyser un jeu de données relatif à la planification des transports, en mettant l'accent sur l'exploration des données, le nettoyage et la préparation pour des analyses ultérieures. Le notebook parcourt les étapes initiales du processus d'analyse de données, y compris l'importation de bibliothèques, le chargement des données, l'inspection des types de données, la gestion des valeurs manquantes et l'identification des anomalies comme la surchage des bus.

## Jeu de Données
Le jeu de données utilisé est `dataset_planification_transport_LK.csv`. Il contient des informations sur divers trajets de transport, y compris :
-   `trajet_id`: Identifiant unique du trajet
-   `ville_depart`: Ville de départ
-   `ville_arrivee`: Ville d'arrivée
-   `distance_km`: Distance du trajet en kilomètres
-   `duree_prevue_h`: Durée prévue du trajet en heures
-   `retard_min`: Retard en minutes
-   `prix_billet`: Prix du billet
-   `nb_passagers`: Nombre de passagers
-   `capacite_bus`: Capacité du bus
-   `type_bus`: Type de bus (Climatisé, Standard, VIP)
-   `jour_semaine`: Jour de la semaine
-   `periode_depart`: Période de départ (Matin, Après-midi, Soir)
-   `condition_route`: Condition de la route (Bonne, Moyenne, Mauvaise)
-   `carburant_litre`: Consommation de carburant en litres
-   `satisfaction_client`: Niveau de satisfaction du client

## Technologies Utilisées
Le projet utilise les bibliothèques Python suivantes :
-   **pandas**: Pour la manipulation et l'analyse des données.
-   **numpy**: Pour les opérations numériques.
-   **matplotlib**: Pour la création de visualisations statiques, animées et interactives en Python.
-   **seaborn**: Pour la visualisation statistique des données basée sur matplotlib.
-   **scikit-learn (sklearn)**: Pour le prétraitement des données (`StandardScaler`, `OneHotEncoder`, `train_test_split`).

## Étapes de l'Analyse
Le notebook réalise les étapes suivantes :
1.  **Chargement des Données** : Le fichier CSV est chargé dans un DataFrame pandas.
2.  **Inspection Initiale** : Affichage des premières lignes, des noms de colonnes, de la forme du DataFrame, et d'un résumé des informations (`.info()`).
3.  **Vérification des Doublons et Unicité** : Identification des lignes dupliquées et vérification de l'unicité de `trajet_id`.
4.  **Gestion des Valeurs Manquantes** : Calcul et affichage du nombre et du pourcentage de valeurs manquantes par colonne. Identification des lignes avec un nombre significatif de valeurs manquantes.
5.  **Conversion des Types de Données** : Conversion des colonnes catégorielles en type `category` pour optimiser la mémoire et les performances.
6.  **Configuration des Visualisations** : Paramétrage du style des graphiques `matplotlib` et `seaborn`.
7.  **Statistiques Descriptives et Visualisations** :
    *   Affichage d'un échantillon de colonnes numériques.
    *   Histogrammes pour visualiser la distribution des colonnes numériques (`distance_km`, `prix_billet`, `retard_min`, `carburant_litre`).
    *   Résumé statistique des colonnes numériques.
8.  **Filtrage des Données** : Suppression des trajets où la ville de départ est la même que la ville d'arrivée.
9.  **Analyse des Valeurs Aberrantes** : Boîtes à moustaches pour détecter les valeurs aberrantes dans les colonnes numériques clés.
10. **Détection de Surcharge** : Création d'une nouvelle colonne `surcharge` pour identifier les cas où le nombre de passagers dépasse la capacité du bus, avec visualisation par histogramme.
11. **Identification des Caractéristiques** : Définition d'une liste de caractéristiques potentiellement pertinentes pour des modèles futurs.

## Comment Utiliser ce Notebook
Pour exécuter ce notebook, suivez les étapes suivantes :
1.  **Cloner le dépôt GitHub** :
    ```bash
    git clone https://github.com/votre_utilisateur/votre_projet.git
    cd votre_projet
    ```
2.  **Ouvrir dans Google Colab** : Téléchargez le fichier `.ipynb` et ouvrez-le dans Google Colab.
3.  **Monter Google Drive** : Assurez-vous que votre fichier `dataset_planification_transport_LK.csv` est accessible dans votre Google Drive et que la cellule de montage de Drive est exécutée.
4.  **Exécuter les cellules** : Parcourez et exécutez chaque cellule séquentiellement. Les commentaires intégrés vous guideront à travers chaque étape de l'analyse.

## Contribution
Les contributions sont les bienvenues ! N'hésitez pas à ouvrir des issues ou à soumettre des pull requests.

## Licence
Ce projet est sous licence [MIT License](LICENSE) (ou toute autre licence de votre choix).
