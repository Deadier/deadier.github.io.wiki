L'application "Cartographie des antennes mobiles" utilise l'[API de l'Agence Nationale des Fréquences (ANFR)](https://data.anfr.fr/api) pour récupérer des données en temps réel sur les antennes de téléphonie mobile en France. L'API de l'ANFR offre deux versions principales : API 1.0 et API CKAN 2.0.

# API 1.0 de l'ANFR

**Construction de l'adresse**:

-   L'adresse de base pour l'API 1.0 est `https://data.anfr.fr/d4c/api/records/1.0/search/`.
-   Des paramètres de requête sont ajoutés pour spécifier les critères de recherche.

**Paramètres utilisés**:

-   `facet=sup_id`: Identifie les pylônes uniques.
-   `rows=1000`: Limite le nombre de résultats retournés.
-   `dataset=observatoire_2g_3g_4g`: Spécifie le jeu de données ciblé.
-   `refine.adm_lb_nom`: Filtre les résultats par opérateur.
-   `refine.statut`: Filtre les antennes selon leur statut (ex. "En service").
-   `geofilter.distance`: Zone de recherche spécifiée par latitude, longitude et rayon.
-   `refine.generation`: Filtre les résultats par génération de réseau (2G, 3G, 4G, 5G).
-   `lang=fr`: Langue des résultats.

## Exemple d'URL pour le téléchargement via l'API 1.0

    https://data.anfr.fr/d4c/api/records/1.0/search/facet=sup_id&rows=1000&dataset=observatoire_2g_3g_4g&refine.adm_lb_nom=FREE%20MOBILE&refine.statut=En%20service&refine.statut=Techniquement%20op%C3%A9rationnel&lang=fr&geofilter.distance=45.626322,5.161038,5000


Cette URL effectue une recherche sur l'API pour récupérer des informations sur les antennes de téléphonie mobile de l'opérateur "FREE MOBILE" dans un rayon spécifié autour d'une latitude et longitude données. Elle est idéale pour obtenir un aperçu rapide des données dans une zone géographique précise.

# API CKAN 2.0 de l'ANFR

**Construction de l'adresse**:

-   L'adresse de base pour les requêtes via l'API CKAN 2.0 est `https://data.anfr.fr/d4c/api/records/2.0/search/`.
-   Cette adresse est complétée par une série de paramètres pour filtrer et spécifier les données requises.

**Paramètres utilisés**:

1.  **`refine.statut`** : Filtrer les antennes selon leur statut, par exemple "En service" et "Techniquement opérationnel".
    
2.  **`refine.adm_lb_nom`** : Sélectionner les antennes par opérateur. Plusieurs opérateurs peuvent être inclus dans la requête.
    
3.  **`refine.generation`** : Filtrer les antennes selon la génération de réseau (2G, 3G, 4G, 5G).
    
4.  **`resource_id`** : Identifiant unique de la ressource (dataset) à interroger.

## Exemple de requête à l'API CKAN 2.0

Voici un exemple de requête utilisant l'API CKAN 2.0 pour obtenir des informations sur les antennes de différents opérateurs et générations de réseau :

    https://data.anfr.fr/d4c/api/records/2.0/search/refine.statut=En+service&refine.statut=Techniquement+op%C3%A9rationnel&refine.adm_lb_nom=SFR&refine.adm_lb_nom=FREE+MOBILE&refine.adm_lb_nom=BOUYGUES+TELECOM&refine.adm_lb_nom=ORANGE&refine.generation=2G&refine.generation=3G&refine.generation=4G&refine.generation=5G&resource_id=88ef0887-6b0f-4d3f-8545-6d64c8f597da


Cette requête retourne des informations sur les antennes en service et techniquement opérationnelles pour les opérateurs SFR, FREE MOBILE, BOUYGUES TELECOM, et ORANGE, et couvre les générations de réseau de 2G à 5G.

# Récupérer le nombre de pylône pour une zone spécifiée
## Requête API pour le nombre de pylônes uniques
1.  **URL de l'API** : L'URL de base pour la requête est typiquement `https://data.anfr.fr/d4c/api/records/1.0/search/`. Cette URL est ensuite complétée par plusieurs paramètres.
    
3.  **Paramètres utilisés** :
    -   `facet=sup_id` : Ce paramètre demande à l'API de regrouper les résultats par identifiant unique de support (pylône).
    -   `rows=1000` : Limite le nombre de résultats à 1000, ce qui est généralement suffisant pour couvrir la plupart des zones géographiques.
    -   `dataset=observatoire_2g_3g_4g` : Spécifie le jeu de données à interroger, ici les installations des réseaux mobiles.
    -   `refine.statut` : Filtre les antennes par leur statut (ex. "En service", "Techniquement opérationnel").
    -   `geofilter.distance` : Spécifie la zone de recherche avec latitude, longitude et rayon.
    -   `lang=fr` : Optionnel, définit la langue de la réponse (français dans ce cas).

### Exemple d'URL complète

    https://data.anfr.fr/d4c/api/records/1.0/search/facet=sup_id&rows=1000&dataset=observatoire_2g_3g_4g&refine.statut=En%20service&refine.statut=Techniquement%20op%C3%A9rationnel&lang=fr&geofilter.distance=45.626264,5.161091,2498

## Traitement de la Réponse de l'API

Lorsque la réponse de l'API est reçue, elle est traitée de la manière suivante :

1.  **Extraction des données** :
    
    -   La réponse est d'abord convertie en format JSON.
    -   L'application analyse ensuite les données pour compter le nombre unique d'identifiants de support (`sup_id`), ce qui représente le nombre total de pylônes uniques.
2.  **Calcul du nombre total de pylônes uniques** :
    
    -   Le calcul est effectué en comptant le nombre d'entrées uniques dans le groupe `facet_fields` de la réponse JSON.

# Visualisation des données sur une cartographie

L'application offre une fonctionnalité de visualisation cartographique pour afficher les données des antennes de téléphonie mobile sur une carte. Cette visualisation est rendue possible grâce à l'API de visualisation de l'ANFR.

## Construction de l'adresse pour la cartographie

Pour visualiser les antennes sur une carte, l'application construit une URL spécifique qui intègre l'API de visualisation de l'ANFR. Voici comment cette URL est formée :

-   **Adresse de base** : L'adresse de base pour la visualisation est `https://data.anfr.fr/visualisation/frame/map/`.
    
-   **Paramètres de requête** :
    
    1.  `id=observatoire_2g_3g_4g` : Identifie le jeu de données à utiliser pour la visualisation.
    2.  `refine.statut` : Spécifie le statut des antennes (par exemple, "En service" et "Techniquement opérationnel").
    3.  `refine.adm_lb_nom` : Filtre les antennes par opérateur.
    4.  `refine.generation` : Filtre les antennes par génération de réseau (2G, 3G, 4G, 5G).
    5.  `geofilter.distance` : Définit la zone de recherche avec latitude, longitude et rayon.
    6.  `location` : Paramètres de zoom et position pour la carte.

### Exemple d'URL pour la visualisation cartographique

    `https://data.anfr.fr/visualisation/frame/map/?id=observatoire_2g_3g_4g&refine.statut=En%20service&refine.statut=Techniquement%20op%C3%A9rationnel&refine.adm_lb_nom=SFR&refine.adm_lb_nom=FREE%20MOBILE&refine.adm_lb_nom=BOUYGUES%20TELECOM&refine.adm_lb_nom=ORANGE&refine.generation=2G&refine.generation=3G&refine.generation=4G&refine.generation=5G&geofilter.distance=45.469613345378,4.774427414231468,2581.0478530077257&location=13,45.47073,4.7794` 

Cette URL génère une carte interactive montrant les antennes mobiles pour les opérateurs sélectionnés et les générations de réseau spécifiées, dans la zone définie par les paramètres de géofiltrage.


# Téléchargement des données via l'API ANFR

L'application "Cartographie des antennes mobiles" permet également de télécharger les données des antennes directement à partir de l'API de l'ANFR. Cette fonctionnalité est utile pour les utilisateurs qui souhaitent analyser les données hors ligne ou les intégrer dans d'autres applications.

## Construction de l'adresse pour le téléchargement

Pour télécharger les données, une URL spécifique est construite qui pointe vers l'API de téléchargement de l'ANFR. Voici les détails de la construction de cette URL :

-   **Adresse de base** : L'adresse de base pour le téléchargement est `https://data.anfr.fr/d4c/api/records/2.0/downloadfile/`.
    
-   **Paramètres de requête** :
    
    1.  `format=json` : Spécifie le format de fichier pour le téléchargement (csv, json, xls, geojson).
    2.  `refine.statut` : Filtre les antennes par statut.
    3.  `refine.adm_lb_nom` : Sélectionne les antennes par opérateur.
    4.  `refine.generation` : Filtre les antennes par génération de réseau.
    5.  `geofilter.distance` : Définit la zone de recherche avec latitude, longitude et rayon.
    6.  `resource_id` : Identifiant unique de la ressource à télécharger.

### Exemple d'URL pour le téléchargement

    https://data.anfr.fr/d4c/api/records/2.0/downloadfile/format=json&refine.statut=En+service&refine.statut=Techniquement+op%C3%A9rationnel&refine.adm_lb_nom=SFR&refine.adm_lb_nom=FREE+MOBILE&refine.adm_lb_nom=BOUYGUES+TELECOM&refine.adm_lb_nom=ORANGE&refine.generation=2G&refine.generation=3G&refine.generation=4G&refine.generation=5G&geofilter.distance=45.469613345378,4.774427414231468,2581.0478530077257&resource_id=88ef0887-6b0f-4d3f-8545-6d64c8f597da


Cette URL permet aux utilisateurs de télécharger un fichier JSON contenant les données des antennes mobiles selon les critères spécifiés dans les paramètres de requête.

# Récupération de la date de mise à jour du jeu de données de l'ANFR

L'application intègre une fonctionnalité permettant aux utilisateurs de connaître la date de la dernière mise à jour du jeu de données de l'ANFR.

## Requête à l'API de l'ANFR pour la date de mise à jour

### Envoyer une requête à l'API

L'application utilise une requête HTTP GET pour interroger l'API de l'ANFR et récupérer les informations sur les jeux de données disponibles. Voici les détails de la requête :

-   **URL de requête** : `https://data.anfr.fr/d4c/api/datasets/2.0/search/`
-   **Paramètres de requête** :
    -   `facet.field`: Spécifie les champs à inclure dans les facettes de la réponse.
    -   `rows`: Définit le nombre de résultats à retourner.
    -   `start`: Indique le point de départ pour la récupération des résultats (généralement 0 pour commencer depuis le début).

#### Exemple de requête complète
Cette requête permet de récupérer les détails des jeux de données, y compris leurs métadonnées.

    https://data.anfr.fr/d4c/api/datasets/2.0/search/facet.field=%5B%22organization%22,%22tags%22,%22themes%22,%22features%22%5D&rows=12&start=0


### Traitement de la réponse JSON

-   **Extraction de la date de dernière mise à jour** :
    -   Après avoir reçu la réponse JSON de l'API, l'application cherche l'objet du jeu de données spécifique par son `id`.
    -   L'objet contient un tableau `resources`, où chaque ressource a sa propre date de dernière modification (`last_modified`).
    -   L'application extrait la date de `last_modified` de la ressource correspondant à l'`id` du jeu de données d'intérêt.
