# TD DOCKER --- Déploiement progressif de WordPress et MySQL

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-CMS-21759B?logo=wordpress&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Docker
Compose](https://img.shields.io/badge/Docker_Compose-Orchestration-2496ED?logo=docker&logoColor=white)

**Auteur : Jovanie TCHAPDIE KAWA**\
**Dépôt GitHub :** https://github.com/tkjovani/TD-Docker

------------------------------------------------------------------------

## 1. Présentation du projet

Ce TP consiste à déployer une infrastructure WordPress et MySQL avec
Docker. Il est organisé en trois niveaux progressifs : déploiement
manuel avec Docker CLI, amélioration de la configuration et des
ressources, puis orchestration avec Docker Compose et ajout de
phpMyAdmin.

### Objectifs

-   Déployer WordPress et MySQL dans des conteneurs distincts.
-   Créer des réseaux et des volumes Docker.
-   Assurer la persistance des données.
-   Externaliser la configuration dans un fichier `.env`.
-   Construire une image personnalisée avec un Dockerfile.
-   Mettre en place un Health Check et une politique de redémarrage.
-   Limiter la mémoire d'un conteneur.
-   Orchestrer plusieurs services avec Docker Compose.
-   Versionner le projet et le publier sur GitHub.

## 2. Architecture du dépôt

``` text
TD-Docker/
├── README.md
├── .gitignore
├── depot du devoir sur github.png
├── niveau-1-novice/
│   ├── README.md
│   └── images/
│       ├── 01-creation-reseau.png
│       ├── 02-creation-volumes.png
│       ├── 03-lancement-mysql.png
│       ├── 04-lancement-wordpress.png
│       ├── 05-wordpress-installe.png
│       ├── 06-article-cree.png
│       ├── 07-suppression-conteneurs.png
│       ├── 08-persistance-verifiee.png
│       ├── verification-07-suppression-conteneurs.png
│       └── verification-08-persistance-verifiee.png
├── niveau-2-engineer/
│   ├── README.md
│   ├── Dockerfile
│   ├── .env
│   └── images/
│       ├── 01-fichier-env.png
│       ├── 02-dockerfile.png
│       ├── 03-build-image.png
│       ├── 04-lancement-mysql-env.png
│       ├── 05-lancement-wp-healthcheck.png
│       └── 06-network-inspect.png
└── niveau-3-architect/
    ├── README.md
    ├── docker-compose.yml
    ├── .env
    └── images/
        ├── 01-docker-compose-yml.png
        ├── 02-compose-up.png
        ├── 03-phpmyadmin.png
        └── 04-compose-down.png
```

Les fichiers `.env` sont nécessaires à l'exécution locale, mais ne
doivent pas être publiés. Le `.gitignore` situé à la racine permet de
les exclure du dépôt Git.

------------------------------------------------------------------------

# NIVEAU 1 --- NOVICE

## 3. Déploiement manuel avec Docker CLI

Cette première étape déploie deux conteneurs : MySQL pour la base de
données et WordPress pour l'application web. Ils communiquent sur un
réseau Docker dédié. Deux volumes nommés conservent leurs données.

### 3.1 Création du réseau Docker

Le réseau bridge `wp-net` permet aux conteneurs de communiquer entre
eux.

``` bash
docker network create wp-net
docker network ls
```

![Création du réseau
Docker](niveau-1-novice/images/01-creation-reseau.png)

### 3.2 Création des volumes persistants

``` bash
docker volume create mysql-data
docker volume create wp-data
docker volume ls
```

-   `mysql-data` conserve les données de MySQL.
-   `wp-data` conserve les fichiers WordPress.

![Création des volumes
Docker](niveau-1-novice/images/02-creation-volumes.png)

### 3.3 Lancement du conteneur MySQL

``` bash
docker run -d \
  --name mysql-db \
  --network wp-net \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppass \
  mysql:8.0
```

`-d` lance le conteneur en arrière-plan, `--name` définit son nom,
`--network` le connecte au réseau, `-v` associe le volume et `-e`
définit les variables d'environnement.

![Lancement du conteneur
MySQL](niveau-1-novice/images/03-lancement-mysql.png)

### 3.4 Lancement du conteneur WordPress

``` bash
docker run -d \
  --name wordpress-app \
  --network wp-net \
  -p 3000:80 \
  -v wp-data:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql-db:3306 \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppass \
  wordpress:latest
```

Vérification :

``` bash
docker ps
```

WordPress est accessible sur http://localhost:3000. Le port 3000 de la
machine hôte est redirigé vers le port 80 du conteneur.

![Lancement du conteneur
WordPress](niveau-1-novice/images/04-lancement-wordpress.png)

### 3.5 Installation de WordPress

L'assistant d'installation accessible sur http://localhost:3000 permet
de choisir la langue, de configurer le site et de créer le compte
administrateur.

![WordPress installé](niveau-1-novice/images/05-wordpress-installe.png)

### 3.6 Création d'un article

Un premier article intitulé **« Mon premier article avec Docker »** est
créé depuis le tableau de bord. Il servira à vérifier la persistance des
données.

![Article WordPress créé](niveau-1-novice/images/06-article-cree.png)

### 3.7 Arrêt et suppression des conteneurs

Les conteneurs sont arrêtés puis supprimés, sans supprimer les volumes :

``` bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
docker ps -a
```

![Suppression des
conteneurs](niveau-1-novice/images/07-suppression-conteneurs.png)

Capture complémentaire :

![Vérification de la
suppression](niveau-1-novice/images/verification-07-suppression-conteneurs.png)

### 3.8 Vérification de la persistance

Les conteneurs sont recréés en réutilisant les volumes existants.

Relancement de MySQL :

``` bash
docker run -d \
  --name mysql-db \
  --network wp-net \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppass \
  mysql:8.0
```

Relancement de WordPress :

``` bash
docker run -d \
  --name wordpress-app \
  --network wp-net \
  -p 3000:80 \
  -v wp-data:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql-db:3306 \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppass \
  wordpress:latest
```

Après le redémarrage, l'accès à http://localhost:3000 permet de vérifier
que le site et l'article sont toujours présents. Les volumes ont donc
conservé les données malgré la suppression des conteneurs.

![Persistance des données
WordPress](niveau-1-novice/images/08-persistance-verifiee.png)

Capture complémentaire :

![Confirmation de la
persistance](niveau-1-novice/images/verification-08-persistance-verifiee.png)

### 3.9 Bilan du niveau 1

Cette partie a permis de pratiquer les commandes Docker essentielles et
de comprendre le rôle des conteneurs, des réseaux et des volumes. Le
test de suppression puis de recréation a permis de vérifier la
persistance des données.

------------------------------------------------------------------------

# NIVEAU 2 --- ENGINEER

## 4. Personnalisation, surveillance et gestion des ressources

Cette étape améliore le déploiement avec un fichier `.env`, une image
WordPress personnalisée, un Health Check, une politique de redémarrage
et une limite mémoire.

### 4.1 Création du fichier `.env`

Les variables de configuration de MySQL et WordPress sont centralisées
dans le fichier `.env` :

``` env
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=wppass

WORDPRESS_DB_HOST=mysql-db:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=wppass
```

Ce fichier est chargé au lancement des conteneurs avec `--env-file`.

![Fichier .env](niveau-2-engineer/images/01-fichier-env.png)

### 4.2 Création du Dockerfile personnalisé

Le Dockerfile est basé sur l'image officielle WordPress et ajoute un
contrôle de santé HTTP :

``` dockerfile
FROM wordpress:latest

# Vérification périodique que le serveur Apache/WordPress répond
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

  Paramètre              Fonction
  ---------------------- ------------------------------------------
  `FROM`                 Définit l'image de base
  `HEALTHCHECK`          Active le contrôle de santé
  `--interval=30s`       Fréquence des vérifications
  `--timeout=5s`         Durée maximale d'une vérification
  `--start-period=15s`   Période initiale de démarrage
  `--retries=3`          Nombre d'échecs avant l'état `unhealthy`

Le contrôle HTTP confirme que le serveur web répond, mais ne garantit
pas à lui seul que toutes les fonctionnalités WordPress ou la connexion
MySQL sont opérationnelles.

![Dockerfile avec Health
Check](niveau-2-engineer/images/02-dockerfile.png)

### 4.3 Construction de l'image personnalisée

``` bash
docker build -t wordpress-custom:1.0 .
docker images
```

L'image `wordpress-custom:1.0` doit apparaître dans la liste des images
locales.

![Construction de l'image
personnalisée](niveau-2-engineer/images/03-build-image.png)

### 4.4 Relancement de MySQL avec `.env`

Les anciens conteneurs sont arrêtés et supprimés, sans supprimer les
volumes :

``` bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
```

MySQL est relancé avec le fichier d'environnement et une politique de
redémarrage :

``` bash
docker run -d \
  --name mysql-db \
  --network wp-net \
  --restart unless-stopped \
  --env-file .env \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

`unless-stopped` permet le redémarrage automatique du conteneur, sauf
s'il a été arrêté volontairement.

![Lancement de MySQL avec
.env](niveau-2-engineer/images/04-lancement-mysql-env.png)

### 4.5 Relancement de WordPress avec une limite mémoire

Le conteneur utilise l'image personnalisée et une limite mémoire de 512
Mo :

``` bash
docker run -d \
  --name wordpress-app \
  --network wp-net \
  --restart unless-stopped \
  --memory="512m" \
  --env-file .env \
  -p 3000:80 \
  -v wp-data:/var/www/html \
  wordpress-custom:1.0
```

Vérification des conteneurs :

``` bash
docker ps
```

Vérification de l'état de santé :

``` bash
docker inspect --format='{{.State.Health.Status}}' wordpress-app
```

Résultat attendu après le démarrage et les contrôles :

``` text
healthy
```

Vérification de la limite mémoire :

``` bash
docker inspect --format='{{.HostConfig.Memory}}' wordpress-app
```

Valeur attendue :

``` text
536870912
```

Cette valeur correspond à 512 Mio exprimés en octets.

![WordPress avec Health
Check](niveau-2-engineer/images/05-lancement-wp-healthcheck.png)

### 4.6 Inspection du réseau Docker

``` bash
docker network inspect wp-net
```

La commande affiche les paramètres du réseau et les conteneurs qui y
sont connectés. Les conteneurs attendus sont `mysql-db` et
`wordpress-app`.

![Inspection du réseau
Docker](niveau-2-engineer/images/06-network-inspect.png)

### 4.7 Bilan du niveau 2

Cette étape a permis de pratiquer la personnalisation d'une image
Docker, l'externalisation des variables d'environnement, le contrôle de
santé et la limitation des ressources. Ces mécanismes rendent le
déploiement plus contrôlable et reproductible.

------------------------------------------------------------------------

# NIVEAU 3 --- ARCHITECT

## 5. Orchestration de l'infrastructure avec Docker Compose

Cette dernière étape centralise la configuration dans
`docker-compose.yml` et déploie trois services : MySQL, WordPress et
phpMyAdmin.

### 5.1 Copie et adaptation du fichier `.env`

Le fichier d'environnement du niveau 2 est copié dans le dossier du
niveau 3 :

``` bash
cp ../niveau-2-engineer/.env .
```

Dans le `.env` du niveau 3, l'hôte de la base de données est adapté au
nom du service Compose :

``` env
WORDPRESS_DB_HOST=db:3306
```

Le nom `db` correspond au service MySQL défini dans le fichier Compose.

### 5.2 Création du fichier `docker-compose.yml`

Le fichier définit les services, leurs réseaux, leurs volumes et leurs
paramètres :

``` yaml
services:
  db:
    image: mysql:8.0
    container_name: mysql-db
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - wp_network

  wordpress:
    image: wordpress:latest
    container_name: wordpress-app
    restart: unless-stopped
    depends_on:
      - db
    env_file:
      - .env
    ports:
      - "3000:80"
    volumes:
      - wp_data:/var/www/html
    networks:
      - wp_network
    mem_limit: 512m
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin-app
    restart: unless-stopped
    depends_on:
      - db
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
    networks:
      - wp_network

volumes:
  mysql_data:
  wp_data:

networks:
  wp_network:
    driver: bridge
```

  Service        Fonction                Port publié sur l'hôte
  -------------- ----------------------- ------------------------
  `db`           Base de données MySQL   Aucun
  `wordpress`    Application WordPress   3000
  `phpmyadmin`   Administration MySQL    8081

MySQL n'expose aucun port directement sur la machine hôte. Les services
communiquent sur le réseau `wp_network`. Les volumes nommés assurent la
persistance des données. WordPress possède un Health Check et une limite
mémoire de 512 Mo.

![Configuration Docker
Compose](niveau-3-architect/images/01-docker-compose-yml.png)

### 5.3 Déploiement de l'infrastructure

``` bash
docker compose up -d
docker compose ps
```

Les trois services attendus sont `mysql-db`, `wordpress-app` et
`phpmyadmin-app`.

  Service      Accès
  ------------ --------------------------
  MySQL        Réseau Docker uniquement
  WordPress    http://localhost:3000
  phpMyAdmin   http://localhost:8081

![Déploiement Docker
Compose](niveau-3-architect/images/02-compose-up.png)

### 5.4 Accès à phpMyAdmin

Adresse : http://localhost:8081

Informations de connexion :

  Champ          Valeur
  -------------- ----------------------------------------
  Serveur        `db`
  Utilisateur    `wpuser`
  Mot de passe   Valeur de `MYSQL_PASSWORD` dans `.env`

phpMyAdmin permet de consulter et d'administrer les bases de données
depuis une interface web.

![Interface phpMyAdmin](niveau-3-architect/images/03-phpmyadmin.png)

### 5.5 Vérification de WordPress

WordPress reste accessible à l'adresse http://localhost:3000. Cette
vérification confirme que l'application web répond après le déploiement
avec Docker Compose.

### 5.6 Arrêt de l'infrastructure

``` bash
docker compose down
```

Cette commande arrête et supprime les conteneurs ainsi que le réseau
créé par Compose. Les volumes nommés ne sont pas supprimés par défaut et
conservent les données pour un prochain déploiement.

![Arrêt de l'infrastructure Docker
Compose](niveau-3-architect/images/04-compose-down.png)

### 5.7 Bilan du niveau 3

Cette partie a permis de découvrir l'orchestration de plusieurs
conteneurs avec Docker Compose. La configuration centralisée facilite le
déploiement, la gestion des communications entre services et
l'administration de MySQL avec phpMyAdmin.

------------------------------------------------------------------------

## 6. Gestion des erreurs et difficultés rencontrées

Les difficultés ci-dessous reprennent les problèmes identifiés au cours
du travail et les solutions appliquées ou vérifications à effectuer.

  -------------------------------------------------------------------------
  Problème                Cause identifiée ou     Solution
                          possible                
  ----------------------- ----------------------- -------------------------
  Commandes Bash non      Différence de syntaxe   Utiliser le terminal
  reconnues dans          entre les terminaux     Ubuntu sous WSL
  PowerShell                                      

  Docker API inaccessible Docker Desktop n'était  Démarrer Docker Desktop
                          pas démarré             et vérifier l'intégration
                                                  WSL

  Conteneurs déjà         Des conteneurs          Arrêter puis supprimer
  existants               précédents utilisent    les anciens conteneurs
                          les mêmes noms          

  Connexion MySQL         Nom d'hôte différent    Utiliser `db:3306`,
  incorrecte dans Compose entre les               correspondant au service
                          configurations          Compose

  Erreur YAML             Indentation ou          Vérifier le fichier avec
                          structure incorrecte    `docker compose config`
  -------------------------------------------------------------------------

Commandes utiles au diagnostic :

``` bash
docker ps -a
docker logs mysql-db
docker logs wordpress-app
docker network inspect wp-net
docker compose config
docker compose ps
```

## 7. Comparaison des trois niveaux

  Fonctionnalité              Niveau 1        Niveau 2           Niveau 3
  -------------------------- ---------- -------------------- ----------------
  Docker CLI                    Oui             Oui                Oui
  Réseau Docker                 Oui             Oui                Oui
  Volumes persistants           Oui             Oui                Oui
  Fichier `.env`                Non             Oui                Oui
  Dockerfile personnalisé       Non             Oui                Non
  Health Check                  Non             Oui                Oui
  Politique de redémarrage      Non             Oui                Oui
  Limite mémoire 512 Mo         Non             Oui                Oui
  Docker Compose                Non             Non                Oui
  phpMyAdmin                    Non             Non                Oui
  Test de persistance           Oui      Volumes réutilisés   Volumes nommés

## 8. Sécurité et bonnes pratiques

Les bonnes pratiques mises en œuvre comprennent : - Séparer les services
dans des conteneurs distincts. - Utiliser des réseaux Docker dédiés. -
Conserver les données dans des volumes nommés. - Externaliser les
variables de configuration. - Mettre en place un contrôle de santé. -
Limiter les ressources mémoire de WordPress. - Ne pas publier le port
MySQL sur l'hôte dans le niveau 3. - Ne pas versionner les fichiers
`.env`.

Le fichier `.gitignore` à la racine contient :

``` gitignore
.env
```

Cette règle ignore les fichiers nommés `.env`, y compris dans les
sous-dossiers, tant qu'ils ne sont pas déjà suivis par Git.

**Important :** les mots de passe du TP sont des identifiants de
démonstration. Pour un environnement réel, utiliser des secrets robustes
et ne jamais publier les identifiants dans un dépôt public.

------------------------------------------------------------------------

## 9. Initialisation du dépôt Git et publication sur GitHub

Après la réalisation des trois niveaux, le projet a été versionné avec
Git puis publié sur GitHub.

### 9.1 Préparation du dépôt

Le projet se trouve dans :

``` bash
/mnt/c/Users/jovan/OneDrive/Documents/TD-Docker
```

Le fichier `.gitignore` a été créé à la racine :

``` bash
echo ".env" > .gitignore
```

### 9.2 Initialisation et branche principale

``` bash
git init
git branch -M main
```

Le dépôt existait déjà : Git a indiqué qu'il avait été réinitialisé.

### 9.3 Ajout des fichiers et premier commit

``` bash
git add .
git commit -m "TD Docker complet : niveaux 1, 2 et 3"
```

Résultat du premier commit : - 29 fichiers enregistrés. - 1 185
insertions. - Branche : `main`. - Identifiant du commit : `c7efb3d`.

### 9.4 Configuration du dépôt distant

Dépôt GitHub : https://github.com/tkjovani/TD-Docker

La commande `git remote add origin` a renvoyé une erreur car un dépôt
distant nommé `origin` existait déjà. Son adresse a donc été mise à jour
:

``` bash
git remote set-url origin https://github.com/tkjovani/TD-Docker.git
```

### 9.5 Publication sur GitHub

``` bash
git push -u origin main
```

Résultat obtenu :

``` text
To https://github.com/tkjovani/TD-Docker.git
 * [new branch]      main -> main

branch 'main' set up to track 'origin/main'.
```

Le premier envoi vers GitHub a réussi. La branche locale `main` suit
désormais la branche distante `origin/main`.

### 9.6 Capture de l'organisation du projet

La capture ci-dessous présente l'organisation finale dans Visual Studio
Code, notamment les trois dossiers de niveaux, le fichier `.gitignore`
et le README principal.

![Organisation du projet
TD-Docker](depot%20du%20devoir%20sur%20github.png)

**Lien du dépôt :** https://github.com/tkjovani/TD-Docker

### 9.7 Bilan de la publication

Cette étape a permis de pratiquer les commandes Git essentielles :
initialisation du dépôt, création du `.gitignore`, ajout des fichiers,
création d'un commit, configuration du dépôt distant et publication sur
GitHub.

------------------------------------------------------------------------

## 10. Récapitulatif des captures d'écran

Les captures sont organisées dans les dossiers `images/` de chaque
niveau. Les liens sont relatifs à la racine du dépôt.

### Niveau 1 --- Novice

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  N°                      Capture                                                                                                           Description
  ----------------------- ----------------------------------------------------------------------------------------------------------------- -----------------------
  01                      [01-creation-reseau.png](niveau-1-novice/images/01-creation-reseau.png)                                           Création du réseau
                                                                                                                                            Docker

  02                      [02-creation-volumes.png](niveau-1-novice/images/02-creation-volumes.png)                                         Création des volumes

  03                      [03-lancement-mysql.png](niveau-1-novice/images/03-lancement-mysql.png)                                           Lancement de MySQL

  04                      [04-lancement-wordpress.png](niveau-1-novice/images/04-lancement-wordpress.png)                                   Lancement de WordPress

  05                      [05-wordpress-installe.png](niveau-1-novice/images/05-wordpress-installe.png)                                     Installation de
                                                                                                                                            WordPress

  06                      [06-article-cree.png](niveau-1-novice/images/06-article-cree.png)                                                 Création d'un article

  07                      [07-suppression-conteneurs.png](niveau-1-novice/images/07-suppression-conteneurs.png)                             Suppression des
                                                                                                                                            conteneurs

  08                      [08-persistance-verifiee.png](niveau-1-novice/images/08-persistance-verifiee.png)                                 Vérification de la
                                                                                                                                            persistance

  ---                     [verification-07-suppression-conteneurs.png](niveau-1-novice/images/verification-07-suppression-conteneurs.png)   Vérification
                                                                                                                                            complémentaire de la
                                                                                                                                            suppression

  ---                     [verification-08-persistance-verifiee.png](niveau-1-novice/images/verification-08-persistance-verifiee.png)       Vérification
                                                                                                                                            complémentaire de la
                                                                                                                                            persistance
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------

### Niveau 2 --- Engineer

  ---------------------------------------------------------------------------------------------------------------------------------------------
  N°                      Capture                                                                                       Description
  ----------------------- --------------------------------------------------------------------------------------------- -----------------------
  01                      [01-fichier-env.png](niveau-2-engineer/images/01-fichier-env.png)                             Configuration du `.env`

  02                      [02-dockerfile.png](niveau-2-engineer/images/02-dockerfile.png)                               Création du Dockerfile

  03                      [03-build-image.png](niveau-2-engineer/images/03-build-image.png)                             Construction de l'image

  04                      [04-lancement-mysql-env.png](niveau-2-engineer/images/04-lancement-mysql-env.png)             Lancement de MySQL avec
                                                                                                                        `.env`

  05                      [05-lancement-wp-healthcheck.png](niveau-2-engineer/images/05-lancement-wp-healthcheck.png)   WordPress avec Health
                                                                                                                        Check

  06                      [06-network-inspect.png](niveau-2-engineer/images/06-network-inspect.png)                     Inspection du réseau
  ---------------------------------------------------------------------------------------------------------------------------------------------

### Niveau 3 --- Architect

  ----------------------------------------------------------------------------------------------------------------------------------
  N°                      Capture                                                                            Description
  ----------------------- ---------------------------------------------------------------------------------- -----------------------
  01                      [01-docker-compose-yml.png](niveau-3-architect/images/01-docker-compose-yml.png)   Configuration Docker
                                                                                                             Compose

  02                      [02-compose-up.png](niveau-3-architect/images/02-compose-up.png)                   Déploiement de
                                                                                                             l'infrastructure

  03                      [03-phpmyadmin.png](niveau-3-architect/images/03-phpmyadmin.png)                   Interface phpMyAdmin

  04                      [04-compose-down.png](niveau-3-architect/images/04-compose-down.png)               Arrêt de
                                                                                                             l'infrastructure
  ----------------------------------------------------------------------------------------------------------------------------------

### Publication GitHub

-   [depot du devoir sur
    github.png](depot%20du%20devoir%20sur%20github.png) --- Organisation
    du dépôt dans Visual Studio Code.

------------------------------------------------------------------------

## 11. Bilan général du TP

Ce travail a permis de progresser dans l'utilisation de Docker à travers
trois niveaux complémentaires.

Au premier niveau, j'ai appris à créer et gérer des conteneurs, des
réseaux et des volumes persistants.

Au deuxième niveau, j'ai approfondi la personnalisation des images
Docker, l'utilisation des variables d'environnement, la surveillance des
conteneurs et la gestion des ressources.

Enfin, au troisième niveau, j'ai appris à orchestrer plusieurs services
avec Docker Compose et à intégrer phpMyAdmin pour administrer MySQL.

La publication sur GitHub a également permis de mettre en pratique le
versionnement avec Git et l'organisation d'un dépôt de projet.

**Conclusion :** ce TP illustre une progression du déploiement manuel de
conteneurs vers une infrastructure multi-services centralisée et
administrable avec Docker Compose.

------------------------------------------------------------------------

**FIN DU PROJET --- TD DOCKER**\
**Auteur : Jovanie TCHAPDIE KAWA**\
**Dépôt GitHub :** https://github.com/tkjovani/TD-Docker
