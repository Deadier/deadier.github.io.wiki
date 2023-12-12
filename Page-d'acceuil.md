#### Introduction

Le projet "Cartographie des antennes mobiles" vise à fournir une visualisation interactive des emplacements des antennes de téléphonie mobile en France. Cet outil est conçu pour permettre aux utilisateurs de visualiser facilement les antennes des différents opérateurs télécoms dans une région spécifique, ainsi que de connaître le nombre de pylônes et les générations de réseaux mobiles disponibles.

#### Caractéristiques principales

-   Visualisation des antennes par opérateurs sur une carte.
-   Recherche des antennes par région, rayon, et opérateur.
-   Affichage du nombre de pylônes uniques dans une zone spécifique.
-   Présentation des logos des opérateurs pour une identification rapide.

----------

### Fonctionnalités

#### Affichage des Antennes

L'application offre la possibilité de visualiser les antennes de téléphonie mobile sur une carte interactive. Les utilisateurs peuvent voir la répartition des antennes par opérateur et par technologie réseau (2G, 3G, 4G, 5G).

#### Recherche et filtres

Les utilisateurs peuvent effectuer des recherches d'antennes en spécifiant la région, le rayon (en mètres) et en choisissant un opérateur spécifique. Cela permet de filtrer les résultats pour afficher uniquement les antennes pertinentes.

#### Logos des opérateurs

Pour chaque opérateur listé dans le tableau des résultats, son logo est affiché à côté de son nom. Cela rend l'interface utilisateur plus intuitive et visuellement attrayante.

#### Comptage des pylônes

La fonctionnalité de comptage des pylônes uniques affiche le nombre total de pylônes dans la zone de recherche spécifiée, offrant une perspective sur la densité des infrastructures de réseau.

----------

### Installation et configuration

#### Exigences préliminaires

-   Navigateur Web moderne.
-   Accès à Internet.

#### Guide d'installation

-   Aucune installation n'est requise car l'application est accessible via un navigateur web.

----------
### Intégration de l'API ANFR

L'application "Cartographie des antennes mobiles" utilise l'[API de l'Agence Nationale des Fréquences (ANFR)](https://data.anfr.fr/api) pour récupérer des données en temps réel sur les antennes de téléphonie mobile en France. L'API de l'ANFR offre deux versions principales : API 1.0 et API CKAN 2.0.

#### API 1.0 de l'ANFR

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


##### Exemple d'URL pour le téléchargement via l'API 1.0

    https://data.anfr.fr/d4c/api/records/1.0/search/facet=sup_id&rows=1000&dataset=observatoire_2g_3g_4g&refine.adm_lb_nom=FREE%20MOBILE&refine.statut=En%20service&refine.statut=Techniquement%20op%C3%A9rationnel&lang=fr&geofilter.distance=45.626322,5.161038,5000


Cette URL effectue une recherche sur l'API pour récupérer des informations sur les antennes de téléphonie mobile de l'opérateur "FREE MOBILE" dans un rayon spécifié autour d'une latitude et longitude données. Elle est idéale pour obtenir un aperçu rapide des données dans une zone géographique précise.

#### API CKAN 2.0 de l'ANFR

**Construction de l'adresse**:

-   L'adresse de base pour les requêtes via l'API CKAN 2.0 est `https://data.anfr.fr/d4c/api/records/2.0/search/`.
-   Cette adresse est complétée par une série de paramètres pour filtrer et spécifier les données requises.

**Paramètres utilisés**:

1.  **`refine.statut`** : Filtrer les antennes selon leur statut, par exemple "En service" et "Techniquement opérationnel".
    
2.  **`refine.adm_lb_nom`** : Sélectionner les antennes par opérateur. Plusieurs opérateurs peuvent être inclus dans la requête.
    
3.  **`refine.generation`** : Filtrer les antennes selon la génération de réseau (2G, 3G, 4G, 5G).
    
4.  **`resource_id`** : Identifiant unique de la ressource (dataset) à interroger.

##### Exemple de requête à l'API CKAN 2.0

Voici un exemple de requête utilisant l'API CKAN 2.0 pour obtenir des informations sur les antennes de différents opérateurs et générations de réseau :

    https://data.anfr.fr/d4c/api/records/2.0/search/refine.statut=En+service&refine.statut=Techniquement+op%C3%A9rationnel&refine.adm_lb_nom=SFR&refine.adm_lb_nom=FREE+MOBILE&refine.adm_lb_nom=BOUYGUES+TELECOM&refine.adm_lb_nom=ORANGE&refine.generation=2G&refine.generation=3G&refine.generation=4G&refine.generation=5G&resource_id=88ef0887-6b0f-4d3f-8545-6d64c8f597da


Cette requête retourne des informations sur les antennes en service et techniquement opérationnelles pour les opérateurs SFR, FREE MOBILE, BOUYGUES TELECOM, et ORANGE, et couvre les générations de réseau de 2G à 5G.

### Visualisation des données sur une cartographie

L'application offre une fonctionnalité de visualisation cartographique pour afficher les données des antennes de téléphonie mobile sur une carte. Cette visualisation est rendue possible grâce à l'API de visualisation de l'ANFR.

#### Construction de l'adresse pour la cartographie

Pour visualiser les antennes sur une carte, l'application construit une URL spécifique qui intègre l'API de visualisation de l'ANFR. Voici comment cette URL est formée :

-   **Adresse de base** : L'adresse de base pour la visualisation est `https://data.anfr.fr/visualisation/frame/map/`.
    
-   **Paramètres de requête** :
    
    1.  `id=observatoire_2g_3g_4g` : Identifie le jeu de données à utiliser pour la visualisation.
    2.  `refine.statut` : Spécifie le statut des antennes (par exemple, "En service" et "Techniquement opérationnel").
    3.  `refine.adm_lb_nom` : Filtre les antennes par opérateur.
    4.  `refine.generation` : Filtre les antennes par génération de réseau (2G, 3G, 4G, 5G).
    5.  `geofilter.distance` : Définit la zone de recherche avec latitude, longitude et rayon.
    6.  `location` : Paramètres de zoom et position pour la carte.

##### Exemple d'URL pour la visualisation cartographique

    `https://data.anfr.fr/visualisation/frame/map/?id=observatoire_2g_3g_4g&refine.statut=En%20service&refine.statut=Techniquement%20op%C3%A9rationnel&refine.adm_lb_nom=SFR&refine.adm_lb_nom=FREE%20MOBILE&refine.adm_lb_nom=BOUYGUES%20TELECOM&refine.adm_lb_nom=ORANGE&refine.generation=2G&refine.generation=3G&refine.generation=4G&refine.generation=5G&geofilter.distance=45.469613345378,4.774427414231468,2581.0478530077257&location=13,45.47073,4.7794` 

Cette URL génère une carte interactive montrant les antennes mobiles pour les opérateurs sélectionnés et les générations de réseau spécifiées, dans la zone définie par les paramètres de géofiltrage.


### Téléchargement des données via l'API ANFR

L'application "Cartographie des antennes mobiles" permet également de télécharger les données des antennes directement à partir de l'API de l'ANFR. Cette fonctionnalité est utile pour les utilisateurs qui souhaitent analyser les données hors ligne ou les intégrer dans d'autres applications.

#### Construction de l'adresse pour le téléchargement

Pour télécharger les données, une URL spécifique est construite qui pointe vers l'API de téléchargement de l'ANFR. Voici les détails de la construction de cette URL :

-   **Adresse de base** : L'adresse de base pour le téléchargement est `https://data.anfr.fr/d4c/api/records/2.0/downloadfile/`.
    
-   **Paramètres de requête** :
    
    1.  `format=json` : Spécifie le format de fichier pour le téléchargement (csv, json, xls, geojson).
    2.  `refine.statut` : Filtre les antennes par statut.
    3.  `refine.adm_lb_nom` : Sélectionne les antennes par opérateur.
    4.  `refine.generation` : Filtre les antennes par génération de réseau.
    5.  `geofilter.distance` : Définit la zone de recherche avec latitude, longitude et rayon.
    6.  `resource_id` : Identifiant unique de la ressource à télécharger.

##### Exemple d'URL pour le téléchargement

    https://data.anfr.fr/d4c/api/records/2.0/downloadfile/format=json&refine.statut=En+service&refine.statut=Techniquement+op%C3%A9rationnel&refine.adm_lb_nom=SFR&refine.adm_lb_nom=FREE+MOBILE&refine.adm_lb_nom=BOUYGUES+TELECOM&refine.adm_lb_nom=ORANGE&refine.generation=2G&refine.generation=3G&refine.generation=4G&refine.generation=5G&geofilter.distance=45.469613345378,4.774427414231468,2581.0478530077257&resource_id=88ef0887-6b0f-4d3f-8545-6d64c8f597da


Cette URL permet aux utilisateurs de télécharger un fichier JSON contenant les données des antennes mobiles selon les critères spécifiés dans les paramètres de requête.

----------

### Problèmes connus et solutions

#### Problème de CORS

Lors de l'accès aux données JSON fournies par l'ANFR, des problèmes de CORS (Cross-Origin Resource Sharing) peuvent survenir car les réponses de l'API ne sont pas en HTTPS. 
##### Solution 
Pour contourner ce problème, il est recommandé d'utiliser une extension de navigateur qui permet de désactiver les restrictions CORS.

-   Pour Google Chrome, utilisez l'extension "CORS Unblock":  [Chrome Web Store](https://chromewebstore.google.com/detail/cors-unblock/lfhmikememgdcahcdlaciloancbhjino)
    
-   Pour Firefox, utilisez "CORS Unblock":  [Firefox Add-ons](https://addons.mozilla.org/fr/firefox/addon/cors-unblock/)  ou "Allow CORS: Access-Control-Allow-Origin":  [Firefox Add-ons](https://addons.mozilla.org/fr/android/addon/access-control-allow-origin/)
    
-   Sur smartphone Android, le navigateur Firefox permet l'utilisation d'extensions, utilisez "Allow CORS: Access-Control-Allow-Origin":  [Firefox Add-ons](https://addons.mozilla.org/fr/android/addon/access-control-allow-origin/)

#### Nombre de pylônes différents entre le tableau et la cartographie

Dans certains cas le nombre de pylônes affichés dans le tableau ne correspond pas au nombre de pylônes visibles sur la cartographie. La source est pourtant la même à savoir l'ANFR. Cependant les données du tableau sont remontés via l'[API Spécifique (1.0)](https://data.anfr.fr/api) et les données de la cartographies sont remontées via l'[API CKAN (2.0)](https://data.anfr.fr/api). Sûrement dut à une limitation par défaut de l'API CKAN, celle-ci remonte moins de résultats.
##### Solution 
Un ticket a été créé auprès de l'ANFR pour avoir obtenir plus d'informations, mais sans réponse pour l'instant.


----------

### Politique de données ouvertes Etalab V2 de l'ANFR

L'application "Cartographie des antennes mobiles" utilise les données fournies par l'Agence Nationale des Fréquences (ANFR) de la France. Ces données sont mises à disposition sous la politique de données ouvertes Etalab V2.

#### Qu'est-ce que la licence ouverte Etalab V2 ?

La licence ouverte Etalab V2 est une licence qui permet la réutilisation libre et gratuite des données publiques (open data) fournies par les administrations et établissements publics français. Elle a été élaborée par la mission Etalab, qui coordonne l'ouverture des données publiques en France.

#### Principales dispositions de la licence

-   **Réutilisation libre** : Les données peuvent être librement utilisées, modifiées et partagées par tous, pour tout usage, y compris commercial, sous réserve de mentionner la source des données (par exemple, "Source : ANFR") et la date de leur dernière mise à jour.
    
-   **Pas de restriction technique** : Il n'y a pas de restrictions techniques imposées sur les données. Cela signifie que les utilisateurs sont libres de les traiter et de les utiliser comme ils le souhaitent, dans le respect des autres dispositions de la licence.
    
-   **Responsabilité** : Bien que les données soient fournies avec le souci d'être les plus exactes et à jour possible, l'ANFR ne peut garantir leur parfaite exactitude. Les utilisateurs sont responsables de l'utilisation qu'ils font de ces données.
    

#### Utilisation des données dans l'application

Dans le contexte de l'application "Cartographie des antennes mobiles", les données de l'ANFR sont utilisées pour fournir des informations sur l'emplacement et les caractéristiques des antennes de téléphonie mobile. Ces informations sont utilisées dans le respect des termes de la licence ouverte Etalab V2, en veillant à toujours créditer l'ANFR comme source des données.

#### Lien vers la licence complète

Pour plus de détails sur la Licence Ouverte / Open Licence Etalab V2, vous pouvez consulter le document complet [ici](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf).

----------

### Contribuer au projet

Nous encourageons les contributions à ce projet ! Si vous avez des suggestions d'améliorations ou des corrections, n'hésitez pas à soumettre une 'pull request' ou ouvrir un 'issue' sur le dépôt GitHub.

----------

### FAQ

-   _Q_: Comment l'application récupère-t-elle les données ?
-   _R_: Les données sont récupérées en temps réel via l'API de l'ANFR.

----------

### Contact et Support

Pour des suggestions, des rapports de bugs ou des demandes de fonctionnalités, veuillez utiliser la section '[Issues](https://github.com/Deadier/deadier.github.io/issues)' du dépôt GitHub.