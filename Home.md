# Introduction

Le projet "Cartographie des antennes mobiles" vise à fournir une visualisation interactive des emplacements des antennes de téléphonie mobile en France. Cet outil est conçu pour permettre aux utilisateurs de visualiser facilement les antennes des différents opérateurs télécoms dans une région spécifique, ainsi que de connaître le nombre de pylônes et les générations de réseaux mobiles disponibles.

# Caractéristiques principales

-   Visualisation des antennes par opérateurs sur une carte.
-   Recherche des antennes par région, rayon, et opérateur.
-   Affichage du nombre de pylônes uniques dans une zone spécifique.
-   Présentation des logos des opérateurs pour une identification rapide.

----------

# Fonctionnalités

## Affichage des antennes

L'application offre la possibilité de visualiser les antennes de téléphonie mobile sur une carte interactive. Les utilisateurs peuvent voir la répartition des antennes par opérateur et par technologie réseau (2G, 3G, 4G, 5G).

## Recherche et filtres

Les utilisateurs peuvent effectuer des recherches d'antennes en spécifiant la région, le rayon (en mètres) et en choisissant un opérateur spécifique. Cela permet de filtrer les résultats pour afficher uniquement les antennes pertinentes.

## Logos des opérateurs

Pour chaque opérateur listé dans le tableau des résultats, son logo est affiché à côté de son nom. Cela rend l'interface utilisateur plus intuitive et visuellement attrayante.

## Comptage des pylônes

La fonctionnalité de comptage des pylônes uniques affiche le nombre total de pylônes dans la zone de recherche spécifiée, offrant une perspective sur la densité des infrastructures de réseau.

----------

# Installation et configuration

## Exigences préliminaires

-   Navigateur Web moderne.
-   Accès à Internet.

## Guide d'installation

-   Aucune installation n'est requise car l'application est accessible via un navigateur web.


----------

# Problèmes connus et solutions

## [Problème de CORS](https://github.com/Deadier/deadier.github.io/issues/2)

Lors de l'accès aux données JSON fournies par l'ANFR, des problèmes de CORS (Cross-Origin Resource Sharing) peuvent survenir car les réponses de l'API ne sont pas en HTTPS. 
#### Solution 
Pour contourner ce problème, il est recommandé d'utiliser une extension de navigateur qui permet de désactiver les restrictions CORS.

-   Pour Google Chrome, utilisez l'extension "CORS Unblock":  [Chrome Web Store](https://chromewebstore.google.com/detail/cors-unblock/lfhmikememgdcahcdlaciloancbhjino)
    
-   Pour Firefox, utilisez "CORS Unblock":  [Firefox Add-ons](https://addons.mozilla.org/fr/firefox/addon/cors-unblock/)  ou "Allow CORS: Access-Control-Allow-Origin":  [Firefox Add-ons](https://addons.mozilla.org/fr/android/addon/access-control-allow-origin/)
    
-   Sur smartphone Android, le navigateur Firefox permet l'utilisation d'extensions, utilisez "Allow CORS: Access-Control-Allow-Origin":  [Firefox Add-ons](https://addons.mozilla.org/fr/android/addon/access-control-allow-origin/)

## Nombre de pylônes différents entre le tableau et la cartographie

Dans certains cas le nombre de pylônes affichés dans le tableau ne correspond pas au nombre de pylônes visibles sur la cartographie. La source est pourtant la même à savoir l'ANFR. Cependant les données du tableau sont remontés via l'[API Spécifique (1.0)](https://data.anfr.fr/api) et les données de la cartographies sont remontées via l'[API CKAN (2.0)](https://data.anfr.fr/api). Sûrement dut à une limitation par défaut de l'API CKAN, celle-ci remonte moins de résultats.
### Solution 
Un ticket a été créé auprès de l'ANFR pour avoir obtenir plus d'informations, mais sans réponse pour l'instant.


----------

# Contribuer au projet

Nous encourageons les contributions à ce projet ! Si vous avez des suggestions d'améliorations ou des corrections, n'hésitez pas à soumettre une 'pull request' ou ouvrir un 'issue' sur le dépôt GitHub.

----------

# FAQ

-   _Q_: Comment l'application récupère-t-elle les données ?
-   _R_: Les données sont récupérées en temps réel via l'API de l'ANFR.

----------

# Contact et support

Pour des suggestions, des rapports de bugs ou des demandes de fonctionnalités, veuillez utiliser la section '[Issues](https://github.com/Deadier/deadier.github.io/issues)' du dépôt GitHub.