<<<<<<< HEAD
# TD DOCKER — Déploiement progressif de WordPress et MySQL

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-CMS-21759B?logo=wordpress&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-Orchestration-2496ED?logo=docker&logoColor=white)

## 1. Présentation du projet

Ce projet consiste à déployer une infrastructure composée de **WordPress et MySQL** en utilisant Docker.

Le travail est organisé en trois niveaux progressifs permettant de découvrir et de maîtriser différentes fonctionnalités de Docker, depuis la création manuelle des conteneurs jusqu'à l'orchestration complète d'une infrastructure avec Docker Compose.

L'objectif est de comprendre comment déployer une application web, gérer sa base de données, assurer la persistance des données et améliorer la gestion des ressources et la surveillance des conteneurs.

### Objectifs généraux

- Déployer WordPress et MySQL avec Docker.
- Créer et gérer des réseaux Docker.
- Utiliser des volumes pour assurer la persistance des données.
- Personnaliser une image Docker avec un Dockerfile.
- Mettre en place un Health Check.
- Gérer les variables d'environnement avec un fichier `.env`.
- Configurer les politiques de redémarrage.
- Limiter les ressources mémoire des conteneurs.
- Orchestrer plusieurs services avec Docker Compose.
- Administrer une base de données avec phpMyAdmin.

---

## 2. Organisation des trois niveaux

Le TP est divisé en trois parties complémentaires.

| Niveau | Intitulé | Technologies et fonctionnalités |
|---|---|---|
| 1 | NOVICE | Docker CLI, réseau bridge, volumes, WordPress et MySQL |
| 2 | ENGINEER | Dockerfile, Health Check, `.env`, restart policy, mémoire 512 Mo |
| 3 | ARCHITECT | Docker Compose, WordPress, MySQL, phpMyAdmin et orchestration |

### Progression du projet

**Niveau 1 – Novice :** apprentissage des commandes Docker et déploiement manuel des conteneurs.

**Niveau 2 – Engineer :** amélioration de la configuration, personnalisation des images et gestion des ressources.

**Niveau 3 – Architect :** centralisation et orchestration de toute l'infrastructure avec Docker Compose.

---

## 3. Architecture du dépôt

Voici l'organisation générale des fichiers et des dossiers du projet :

```text
TD-Docker/
│
├── README.md
├── .gitignore
│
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
│
├── niveau-2-engineer/
│   ├── README.md
│   ├── .env
│   ├── Dockerfile
│   └── images/
│       ├── 01-fichier-env.png
│       ├── 02-dockerfile.png
│       ├── 03-build-image.png
│       ├── 04-lancement-mysql-env.png
│       ├── 05-lancement-wp-healthcheck.png
│       └── 06-network-inspect.png
│
└── niveau-3-architect/
    ├── README.md
    ├── .env
    ├── docker-compose.yml
    └── images/
        ├── 01-docker-compose-yml.png
        ├── 02-compose-up.png
        ├── 03-phpmyadmin.png
        └── 04-compose-down.png
```

---

# NIVEAU 1 — NOVICE
## Déploiement de WordPress et MySQL avec Docker CLI

### 4. Présentation

Cette première étape consiste à déployer manuellement deux conteneurs Docker : MySQL pour la gestion de la base de données et WordPress pour l'application web.

Les deux conteneurs communiquent à travers un réseau Docker dédié.

Des volumes nommés sont également créés pour conserver les données, même après l'arrêt et la suppression des conteneurs.

### 4.1. Création du réseau Docker

**Objectif :** créer un réseau de type bridge nommé `wp-net` afin de permettre aux conteneurs de communiquer entre eux.

Commandes utilisées :

```bash
docker network create wp-net
docker network ls
```

Le réseau `wp-net` permet notamment à WordPress de joindre MySQL en utilisant son nom de conteneur.

**Capture 01 – Création du réseau :**

![Création du réseau Docker](niveau-1-novice/images/01-creation-reseau.png)

### 4.2. Création des volumes persistants

**Objectif :** créer deux volumes nommés pour conserver les données de l'application et de la base de données.

Commandes utilisées :

```bash
docker volume create mysql-data
docker volume create wp-data
docker volume ls
```

- `mysql-data` : conserve les données de MySQL.
- `wp-data` : conserve les fichiers WordPress.

**Capture 02 – Création des volumes :**

![Création des volumes Docker](niveau-1-novice/images/02-creation-volumes.png)

### 4.3. Lancement du conteneur MySQL

**Objectif :** déployer le serveur MySQL 8.0 sur le réseau `wp-net`.

Commande utilisée :

```bash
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

**Explication :**

- `-d` : exécute le conteneur en arrière-plan.
- `--name` : attribue un nom au conteneur.
- `--network` : connecte le conteneur au réseau Docker.
- `-v` : associe un volume persistant.
- `-e` : définit les variables d'environnement.

**Capture 03 – Lancement de MySQL :**

![Lancement du conteneur MySQL](niveau-1-novice/images/03-lancement-mysql.png)

### 4.4. Lancement du conteneur WordPress

**Objectif :** déployer WordPress et le connecter à la base de données MySQL.

Commande utilisée :

```bash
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

Le port 3000 de la machine hôte est associé au port 80 du conteneur.

Vérification :

```bash
docker ps
```

**Capture 04 – Lancement de WordPress :**

![Lancement du conteneur WordPress](niveau-1-novice/images/04-lancement-wordpress.png)

### 4.5. Installation de WordPress

Une fois les conteneurs démarrés, l'application est accessible depuis un navigateur.

Adresse :

http://localhost:3000

L'assistant d'installation permet de sélectionner la langue, de configurer le site et de créer le compte administrateur.

**Capture 05 – WordPress installé :**

![Installation de WordPress](niveau-1-novice/images/05-wordpress-installe.png)

### 4.6. Création d'un article

Après l'installation, un premier article est créé depuis le tableau de bord WordPress.

Titre utilisé :

**Mon premier article avec Docker**

Cette opération permet de disposer d'un contenu concret pour vérifier ultérieurement la persistance des données.

**Capture 06 – Article créé :**

![Article WordPress publié](niveau-1-novice/images/06-article-cree.png)

### 4.7. Arrêt et suppression des conteneurs

**Objectif :** vérifier que la suppression des conteneurs ne supprime pas automatiquement les volumes persistants.

Commandes utilisées :

```bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
docker ps -a
```

Les conteneurs sont arrêtés puis supprimés, mais les volumes `mysql-data` et `wp-data` sont conservés.

**Capture 07 – Suppression des conteneurs :**

![Suppression des conteneurs](niveau-1-novice/images/07-suppression-conteneurs.png)

Capture complémentaire :

![Vérification de la suppression des conteneurs](niveau-1-novice/images/verification-07-suppression-conteneurs.png)

### 4.8. Vérification de la persistance des données

**Objectif :** recréer les conteneurs en utilisant les mêmes volumes afin de vérifier que les données précédemment enregistrées sont toujours disponibles.

Relancement de MySQL :

```bash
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

```bash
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

Après le redémarrage, l'accès à `http://localhost:3000` permet de constater que le site et l'article précédemment créé sont toujours présents.

**Résultat :** la persistance des données est vérifiée grâce aux volumes Docker.

**Capture 08 – Persistance vérifiée :**

![Vérification de la persistance WordPress](niveau-1-novice/images/08-persistance-verifiee.png)

Capture complémentaire :

![Confirmation de la persistance des données](niveau-1-novice/images/verification-08-persistance-verifiee.png)

### 4.9. Bilan du niveau 1

Cette première partie m'a permis de découvrir les principales commandes Docker et de comprendre le fonctionnement des conteneurs, des réseaux et des volumes.

J'ai également pu vérifier concrètement que les données d'une application peuvent être conservées indépendamment du cycle de vie de ses conteneurs.

---

# NIVEAU 2 — ENGINEER
## Personnalisation, surveillance et gestion des ressources Docker

### 5. Présentation

Cette deuxième étape consiste à améliorer le déploiement réalisé au niveau 1 en introduisant plusieurs bonnes pratiques utilisées dans les environnements professionnels.

Le travail porte sur l'externalisation des variables d'environnement, la création d'une image personnalisée, la surveillance de l'application et la gestion des ressources.

### 5.1. Création du fichier `.env`

**Objectif :** centraliser les variables de configuration de MySQL et WordPress dans un fichier dédié.

Contenu du fichier :

```env
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=wppass

WORDPRESS_DB_HOST=mysql-db:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=wppass
```

Ce fichier permet de charger les variables directement lors du lancement des conteneurs avec `--env-file`.

**Capture 01 – Fichier .env :**

![Configuration du fichier environnement](niveau-2-engineer/images/01-fichier-env.png)

### 5.2. Création du Dockerfile personnalisé

**Objectif :** créer une image WordPress personnalisée intégrant un Health Check.

Contenu du Dockerfile :

```dockerfile
FROM wordpress:latest

# Vérification périodique que le serveur Apache/WordPress répond bien
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

Le Health Check permet de vérifier périodiquement si le serveur web répond correctement.

Principaux paramètres :

| Paramètre | Fonction |
|---|---|
| `FROM` | Définit l'image de base |
| `HEALTHCHECK` | Active la surveillance |
| `--interval=30s` | Fréquence des vérifications |
| `--timeout=5s` | Délai maximal d'une vérification |
| `--start-period=15s` | Période initiale de démarrage |
| `--retries=3` | Nombre d'échecs avant unhealthy |

**Capture 02 – Dockerfile :**

![Dockerfile avec Health Check](niveau-2-engineer/images/02-dockerfile.png)

### 5.3. Construction de l'image personnalisée

**Objectif :** construire une image Docker à partir du Dockerfile.

Commande utilisée :

```bash
docker build -t wordpress-custom:1.0 .
```

Vérification :

```bash
docker images
```

L'image `wordpress-custom:1.0` doit apparaître dans la liste.

**Capture 03 – Construction de l'image :**

![Construction de l'image personnalisée](niveau-2-engineer/images/03-build-image.png)

### 5.4. Relancement de MySQL avec le fichier `.env`

Les anciens conteneurs sont arrêtés et supprimés, sans supprimer les volumes persistants.

```bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
```

Relancement de MySQL :

```bash
docker run -d \
  --name mysql-db \
  --network wp-net \
  --restart unless-stopped \
  --env-file .env \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

La politique `unless-stopped` permet le redémarrage automatique du conteneur, sauf s'il a été arrêté volontairement.

**Capture 04 – Lancement de MySQL avec .env :**

![Lancement de MySQL avec fichier environnement](niveau-2-engineer/images/04-lancement-mysql-env.png)

### 5.5. Relancement de WordPress avec une limite mémoire

**Objectif :** utiliser l'image personnalisée et limiter la consommation mémoire du conteneur à 512 Mo.

Commande utilisée :

```bash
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

Vérification :

```bash
docker ps
```

Contrôle du Health Check :

```bash
docker inspect --format='{{.State.Health.Status}}' wordpress-app
```

Résultat attendu :

```text
healthy
```

Vérification de la limite mémoire :

```bash
docker inspect --format='{{.HostConfig.Memory}}' wordpress-app
```

Valeur attendue :

```text
536870912
```

Cette valeur correspond à 512 Mo en octets.

**Capture 05 – WordPress avec Health Check :**

![WordPress avec Health Check et limite mémoire](niveau-2-engineer/images/05-lancement-wp-healthcheck.png)

### 5.6. Inspection du réseau Docker

**Objectif :** vérifier la configuration du réseau `wp-net` et les connexions des conteneurs.

Commande utilisée :

```bash
docker network inspect wp-net
```

Cette commande affiche notamment les adresses IP internes des conteneurs et les informations relatives au réseau.

Les deux conteneurs attendus sont :

- `mysql-db`
- `wordpress-app`

**Capture 06 – Inspection du réseau :**

![Inspection du réseau Docker](niveau-2-engineer/images/06-network-inspect.png)

### 5.7. Bilan du niveau 2

Cette deuxième partie m'a permis d'approfondir mes connaissances sur la personnalisation des images Docker et la gestion des ressources.

J'ai notamment appris à utiliser un fichier `.env`, créer un Dockerfile, intégrer un Health Check et appliquer une politique de redémarrage automatique.

---

# NIVEAU 3 — ARCHITECT
## Orchestration de l'infrastructure avec Docker Compose

### 6. Présentation

Cette dernière étape consiste à centraliser la configuration de l'ensemble de l'infrastructure dans un fichier `docker-compose.yml`.

Trois services sont déployés :

- MySQL : gestion de la base de données.
- WordPress : application web.
- phpMyAdmin : interface graphique d'administration de MySQL.

Docker Compose permet de démarrer et d'arrêter l'ensemble de ces services avec une seule commande.

### 6.1. Copie du fichier `.env`

Le fichier d'environnement créé au niveau précédent est réutilisé.

Commande :

```bash
cp ../niveau-2-engineer/.env .
```

Dans le fichier `.env` du niveau 3, l'adresse du serveur de base de données doit être adaptée au nom du service Docker Compose :

```env
WORDPRESS_DB_HOST=db:3306
```

Cette configuration permet à WordPress de communiquer avec le service MySQL nommé `db`.

### 6.2. Création du fichier `docker-compose.yml`

**Objectif :** définir les trois services, leurs réseaux, leurs volumes et leurs paramètres de fonctionnement dans un seul fichier YAML.

Contenu du fichier :

```yaml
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

**Explication des services :**

| Service | Fonction |
|---|---|
| `db` | Héberge la base de données MySQL |
| `wordpress` | Héberge l'application WordPress |
| `phpmyadmin` | Fournit une interface d'administration MySQL |

**Particularités :**

- MySQL n'expose aucun port directement sur la machine hôte.
- WordPress est accessible sur le port 3000.
- phpMyAdmin est accessible sur le port 8081.
- Les volumes assurent la persistance des données.
- WordPress dispose d'un Health Check et d'une limite mémoire de 512 Mo.

**Capture 01 – Fichier Docker Compose :**

![Configuration Docker Compose](niveau-3-architect/images/01-docker-compose-yml.png)

### 6.3. Déploiement de l'infrastructure

**Objectif :** démarrer simultanément les trois services avec Docker Compose.

Commande utilisée :

```bash
docker compose up -d
```

Vérification :

```bash
docker compose ps
```

Les trois services doivent apparaître dans la liste :

- `mysql-db`
- `wordpress-app`
- `phpmyadmin-app`

Les ports attendus sont :

| Service | Port publié |
|---|---|
| MySQL | Aucun |
| WordPress | 3000 |
| phpMyAdmin | 8081 |

**Capture 02 – Déploiement de la stack :**

![Déploiement Docker Compose](niveau-3-architect/images/02-compose-up.png)

### 6.4. Accès à phpMyAdmin

**Objectif :** vérifier que l'interface d'administration de MySQL fonctionne correctement.

Adresse :

http://localhost:8081

Informations de connexion :

| Champ | Valeur |
|---|---|
| Serveur | db |
| Utilisateur | wpuser |
| Mot de passe | wppass |

phpMyAdmin permet de consulter et d'administrer les bases de données depuis une interface web.

**Capture 03 – Interface phpMyAdmin :**

![Interface phpMyAdmin](niveau-3-architect/images/03-phpmyadmin.png)

### 6.5. Vérification de WordPress

WordPress reste accessible depuis le navigateur à l'adresse :

http://localhost:3000

Cette vérification permet de confirmer que l'application web fonctionne avec l'infrastructure Docker Compose.

### 6.6. Arrêt de l'infrastructure

**Objectif :** arrêter proprement les services et supprimer les conteneurs créés par Docker Compose.

Commande utilisée :

```bash
docker compose down
```

Cette commande arrête et supprime les conteneurs ainsi que le réseau créé par Docker Compose.

Les volumes nommés `mysql_data` et `wp_data` sont conservés par défaut.

**Capture 04 – Arrêt de la stack :**

![Arrêt de l'infrastructure Docker Compose](niveau-3-architect/images/04-compose-down.png)

### 6.7. Bilan du niveau 3

Cette dernière partie m'a permis de découvrir l'orchestration de plusieurs conteneurs avec Docker Compose.

J'ai appris à centraliser une infrastructure dans un fichier YAML, à gérer les communications entre services et à utiliser phpMyAdmin pour administrer une base de données.

---

## 7. Gestion des erreurs rencontrées

Pendant la réalisation du TP, plusieurs difficultés ont été identifiées.

| Problème rencontré | Cause | Solution appliquée |
|---|---|---|
| Erreur de syntaxe avec `&&` | Utilisation de commandes Bash dans PowerShell | Utilisation du terminal Ubuntu WSL |
| Docker API inaccessible | Docker Desktop n'était pas démarré | Démarrage de Docker Desktop |
| Conteneurs déjà existants | Anciens conteneurs toujours présents | Arrêt et suppression avant recréation |
| Configuration du serveur MySQL | Nom du service différent dans Compose | Adaptation de `WORDPRESS_DB_HOST` |
| Problèmes potentiels de configuration YAML | Mauvaise indentation | Vérification de la structure YAML |

Ces difficultés ont permis de mieux comprendre l'environnement Docker, la gestion des conteneurs et l'importance de la configuration des services.

## 8. Comparaison des trois niveaux

| Fonctionnalité | Niveau 1 | Niveau 2 | Niveau 3 |
|---|---|---|---|
| Docker CLI | Oui | Oui | Oui |
| Réseau Docker | wp-net | wp-net | wp_network |
| Volumes persistants | Oui | Oui | Oui |
| Fichier `.env` | Non | Oui | Oui |
| Dockerfile personnalisé | Non | Oui | Non |
| Health Check | Non | Oui | Oui |
| Restart policy | Non | Oui | Oui |
| Limite mémoire 512 Mo | Non | Oui | Oui |
| Docker Compose | Non | Non | Oui |
| phpMyAdmin | Non | Non | Oui |
| Vérification de la persistance | Oui | Volumes réutilisés | Volumes nommés |

## 9. Sécurité et bonnes pratiques

Plusieurs bonnes pratiques ont été appliquées au cours du projet :

- Utilisation de volumes nommés pour conserver les données.
- Séparation des services dans des conteneurs distincts.
- Utilisation de réseaux Docker dédiés.
- Externalisation des variables de configuration dans un fichier `.env`.
- Mise en place d'un Health Check.
- Limitation de la consommation mémoire de WordPress.
- Absence de publication du port MySQL dans le niveau 3.

**Protection des identifiants :**

Les fichiers `.env` contiennent des informations de connexion et ne doivent pas être publiés dans un dépôt GitHub public.

Un fichier `.gitignore` doit être placé à la racine du projet :

```gitignore
.env
**/.env
```

Un fichier `.env.example` peut être fourni avec des valeurs fictives pour présenter la structure des variables nécessaires.

## 10. Bilan général du TP

Ce travail m'a permis de progresser dans l'utilisation de Docker à travers trois niveaux complémentaires.

Au premier niveau, j'ai découvert la création et la gestion des conteneurs, des réseaux et des volumes persistants.

Au deuxième niveau, j'ai approfondi la personnalisation des images Docker, la surveillance des services et la gestion des ressources.

Enfin, au troisième niveau, j'ai appris à orchestrer plusieurs services avec Docker Compose et à intégrer phpMyAdmin pour faciliter l'administration de MySQL.

Ce TP m'a permis de mieux comprendre les principes de conteneurisation, de persistance des données, de communication entre services et d'orchestration d'une infrastructure.

**Conclusion :** les trois niveaux montrent une progression allant du déploiement manuel de conteneurs à la mise en place d'une infrastructure multi-services centralisée et administrable avec Docker Compose.

---

## 11. Récapitulatif des captures d'écran

Toutes les captures d'écran du projet sont organisées dans les dossiers `images/` de chaque niveau.

### Niveau 1 – Novice

| N° | Capture | Description |
|---|---|---|
| 01 | [01-creation-reseau.png](niveau-1-novice/images/01-creation-reseau.png) | Création du réseau Docker |
| 02 | [02-creation-volumes.png](niveau-1-novice/images/02-creation-volumes.png) | Création des volumes |
| 03 | [03-lancement-mysql.png](niveau-1-novice/images/03-lancement-mysql.png) | Lancement de MySQL |
| 04 | [04-lancement-wordpress.png](niveau-1-novice/images/04-lancement-wordpress.png) | Lancement de WordPress |
| 05 | [05-wordpress-installe.png](niveau-1-novice/images/05-wordpress-installe.png) | Installation de WordPress |
| 06 | [06-article-cree.png](niveau-1-novice/images/06-article-cree.png) | Création d'un article |
| 07 | [07-suppression-conteneurs.png](niveau-1-novice/images/07-suppression-conteneurs.png) | Suppression des conteneurs |
| 08 | [08-persistance-verifiee.png](niveau-1-novice/images/08-persistance-verifiee.png) | Vérification de la persistance |

Captures complémentaires :

- [Vérification de la suppression des conteneurs](niveau-1-novice/images/verification-07-suppression-conteneurs.png)
- [Vérification complémentaire de la persistance](niveau-1-novice/images/verification-08-persistance-verifiee.png)

### Niveau 2 – Engineer

| N° | Capture | Description |
|---|---|---|
| 01 | [01-fichier-env.png](niveau-2-engineer/images/01-fichier-env.png) | Configuration du fichier `.env` |
| 02 | [02-dockerfile.png](niveau-2-engineer/images/02-dockerfile.png) | Création du Dockerfile |
| 03 | [03-build-image.png](niveau-2-engineer/images/03-build-image.png) | Construction de l'image personnalisée |
| 04 | [04-lancement-mysql-env.png](niveau-2-engineer/images/04-lancement-mysql-env.png) | Lancement de MySQL avec `.env` |
| 05 | [05-lancement-wp-healthcheck.png](niveau-2-engineer/images/05-lancement-wp-healthcheck.png) | WordPress avec Health Check |
| 06 | [06-network-inspect.png](niveau-2-engineer/images/06-network-inspect.png) | Inspection du réseau Docker |

### Niveau 3 – Architect

| N° | Capture | Description |
|---|---|---|
| 01 | [01-docker-compose-yml.png](niveau-3-architect/images/01-docker-compose-yml.png) | Configuration du fichier Docker Compose |
| 02 | [02-compose-up.png](niveau-3-architect/images/02-compose-up.png) | Déploiement de l'infrastructure |
| 03 | [03-phpmyadmin.png](niveau-3-architect/images/03-phpmyadmin.png) | Interface phpMyAdmin |
| 04 | [04-compose-down.png](niveau-3-architect/images/04-compose-down.png) | Arrêt de l'infrastructure |

---

**FIN DU PROJET – TD DOCKER**

=======
# TD DOCKER — Déploiement progressif de WordPress et MySQL

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-CMS-21759B?logo=wordpress&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-Orchestration-2496ED?logo=docker&logoColor=white)

## 1. Présentation du projet

Ce projet consiste à déployer une infrastructure composée de **WordPress et MySQL** en utilisant Docker.

Le travail est organisé en trois niveaux progressifs permettant de découvrir et de maîtriser différentes fonctionnalités de Docker, depuis la création manuelle des conteneurs jusqu'à l'orchestration complète d'une infrastructure avec Docker Compose.

L'objectif est de comprendre comment déployer une application web, gérer sa base de données, assurer la persistance des données et améliorer la gestion des ressources et la surveillance des conteneurs.

### Objectifs généraux

- Déployer WordPress et MySQL avec Docker.
- Créer et gérer des réseaux Docker.
- Utiliser des volumes pour assurer la persistance des données.
- Personnaliser une image Docker avec un Dockerfile.
- Mettre en place un Health Check.
- Gérer les variables d'environnement avec un fichier `.env`.
- Configurer les politiques de redémarrage.
- Limiter les ressources mémoire des conteneurs.
- Orchestrer plusieurs services avec Docker Compose.
- Administrer une base de données avec phpMyAdmin.

---

## 2. Organisation des trois niveaux

Le TP est divisé en trois parties complémentaires.

| Niveau | Intitulé | Technologies et fonctionnalités |
|---|---|---|
| 1 | NOVICE | Docker CLI, réseau bridge, volumes, WordPress et MySQL |
| 2 | ENGINEER | Dockerfile, Health Check, `.env`, restart policy, mémoire 512 Mo |
| 3 | ARCHITECT | Docker Compose, WordPress, MySQL, phpMyAdmin et orchestration |

### Progression du projet

**Niveau 1 – Novice :** apprentissage des commandes Docker et déploiement manuel des conteneurs.

**Niveau 2 – Engineer :** amélioration de la configuration, personnalisation des images et gestion des ressources.

**Niveau 3 – Architect :** centralisation et orchestration de toute l'infrastructure avec Docker Compose.

---

## 3. Architecture du dépôt

Voici l'organisation générale des fichiers et des dossiers du projet :

```text
TD-Docker/
│
├── README.md
├── .gitignore
│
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
│
├── niveau-2-engineer/
│   ├── README.md
│   ├── .env
│   ├── Dockerfile
│   └── images/
│       ├── 01-fichier-env.png
│       ├── 02-dockerfile.png
│       ├── 03-build-image.png
│       ├── 04-lancement-mysql-env.png
│       ├── 05-lancement-wp-healthcheck.png
│       └── 06-network-inspect.png
│
└── niveau-3-architect/
    ├── README.md
    ├── .env
    ├── docker-compose.yml
    └── images/
        ├── 01-docker-compose-yml.png
        ├── 02-compose-up.png
        ├── 03-phpmyadmin.png
        └── 04-compose-down.png
```

---

# NIVEAU 1 — NOVICE
## Déploiement de WordPress et MySQL avec Docker CLI

### 4. Présentation

Cette première étape consiste à déployer manuellement deux conteneurs Docker : MySQL pour la gestion de la base de données et WordPress pour l'application web.

Les deux conteneurs communiquent à travers un réseau Docker dédié.

Des volumes nommés sont également créés pour conserver les données, même après l'arrêt et la suppression des conteneurs.

### 4.1. Création du réseau Docker

**Objectif :** créer un réseau de type bridge nommé `wp-net` afin de permettre aux conteneurs de communiquer entre eux.

Commandes utilisées :

```bash
docker network create wp-net
docker network ls
```

Le réseau `wp-net` permet notamment à WordPress de joindre MySQL en utilisant son nom de conteneur.

**Capture 01 – Création du réseau :**

![Création du réseau Docker](niveau-1-novice/images/01-creation-reseau.png)

### 4.2. Création des volumes persistants

**Objectif :** créer deux volumes nommés pour conserver les données de l'application et de la base de données.

Commandes utilisées :

```bash
docker volume create mysql-data
docker volume create wp-data
docker volume ls
```

- `mysql-data` : conserve les données de MySQL.
- `wp-data` : conserve les fichiers WordPress.

**Capture 02 – Création des volumes :**

![Création des volumes Docker](niveau-1-novice/images/02-creation-volumes.png)

### 4.3. Lancement du conteneur MySQL

**Objectif :** déployer le serveur MySQL 8.0 sur le réseau `wp-net`.

Commande utilisée :

```bash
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

**Explication :**

- `-d` : exécute le conteneur en arrière-plan.
- `--name` : attribue un nom au conteneur.
- `--network` : connecte le conteneur au réseau Docker.
- `-v` : associe un volume persistant.
- `-e` : définit les variables d'environnement.

**Capture 03 – Lancement de MySQL :**

![Lancement du conteneur MySQL](niveau-1-novice/images/03-lancement-mysql.png)

### 4.4. Lancement du conteneur WordPress

**Objectif :** déployer WordPress et le connecter à la base de données MySQL.

Commande utilisée :

```bash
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

Le port 3000 de la machine hôte est associé au port 80 du conteneur.

Vérification :

```bash
docker ps
```

**Capture 04 – Lancement de WordPress :**

![Lancement du conteneur WordPress](niveau-1-novice/images/04-lancement-wordpress.png)

### 4.5. Installation de WordPress

Une fois les conteneurs démarrés, l'application est accessible depuis un navigateur.

Adresse :

http://localhost:3000

L'assistant d'installation permet de sélectionner la langue, de configurer le site et de créer le compte administrateur.

**Capture 05 – WordPress installé :**

![Installation de WordPress](niveau-1-novice/images/05-wordpress-installe.png)

### 4.6. Création d'un article

Après l'installation, un premier article est créé depuis le tableau de bord WordPress.

Titre utilisé :

**Mon premier article avec Docker**

Cette opération permet de disposer d'un contenu concret pour vérifier ultérieurement la persistance des données.

**Capture 06 – Article créé :**

![Article WordPress publié](niveau-1-novice/images/06-article-cree.png)

### 4.7. Arrêt et suppression des conteneurs

**Objectif :** vérifier que la suppression des conteneurs ne supprime pas automatiquement les volumes persistants.

Commandes utilisées :

```bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
docker ps -a
```

Les conteneurs sont arrêtés puis supprimés, mais les volumes `mysql-data` et `wp-data` sont conservés.

**Capture 07 – Suppression des conteneurs :**

![Suppression des conteneurs](niveau-1-novice/images/07-suppression-conteneurs.png)

Capture complémentaire :

![Vérification de la suppression des conteneurs](niveau-1-novice/images/verification-07-suppression-conteneurs.png)

### 4.8. Vérification de la persistance des données

**Objectif :** recréer les conteneurs en utilisant les mêmes volumes afin de vérifier que les données précédemment enregistrées sont toujours disponibles.

Relancement de MySQL :

```bash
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

```bash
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

Après le redémarrage, l'accès à `http://localhost:3000` permet de constater que le site et l'article précédemment créé sont toujours présents.

**Résultat :** la persistance des données est vérifiée grâce aux volumes Docker.

**Capture 08 – Persistance vérifiée :**

![Vérification de la persistance WordPress](niveau-1-novice/images/08-persistance-verifiee.png)

Capture complémentaire :

![Confirmation de la persistance des données](niveau-1-novice/images/verification-08-persistance-verifiee.png)

### 4.9. Bilan du niveau 1

Cette première partie m'a permis de découvrir les principales commandes Docker et de comprendre le fonctionnement des conteneurs, des réseaux et des volumes.

J'ai également pu vérifier concrètement que les données d'une application peuvent être conservées indépendamment du cycle de vie de ses conteneurs.

---

# NIVEAU 2 — ENGINEER
## Personnalisation, surveillance et gestion des ressources Docker

### 5. Présentation

Cette deuxième étape consiste à améliorer le déploiement réalisé au niveau 1 en introduisant plusieurs bonnes pratiques utilisées dans les environnements professionnels.

Le travail porte sur l'externalisation des variables d'environnement, la création d'une image personnalisée, la surveillance de l'application et la gestion des ressources.

### 5.1. Création du fichier `.env`

**Objectif :** centraliser les variables de configuration de MySQL et WordPress dans un fichier dédié.

Contenu du fichier :

```env
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=wppass

WORDPRESS_DB_HOST=mysql-db:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=wppass
```

Ce fichier permet de charger les variables directement lors du lancement des conteneurs avec `--env-file`.

**Capture 01 – Fichier .env :**

![Configuration du fichier environnement](niveau-2-engineer/images/01-fichier-env.png)

### 5.2. Création du Dockerfile personnalisé

**Objectif :** créer une image WordPress personnalisée intégrant un Health Check.

Contenu du Dockerfile :

```dockerfile
FROM wordpress:latest

# Vérification périodique que le serveur Apache/WordPress répond bien
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

Le Health Check permet de vérifier périodiquement si le serveur web répond correctement.

Principaux paramètres :

| Paramètre | Fonction |
|---|---|
| `FROM` | Définit l'image de base |
| `HEALTHCHECK` | Active la surveillance |
| `--interval=30s` | Fréquence des vérifications |
| `--timeout=5s` | Délai maximal d'une vérification |
| `--start-period=15s` | Période initiale de démarrage |
| `--retries=3` | Nombre d'échecs avant unhealthy |

**Capture 02 – Dockerfile :**

![Dockerfile avec Health Check](niveau-2-engineer/images/02-dockerfile.png)

### 5.3. Construction de l'image personnalisée

**Objectif :** construire une image Docker à partir du Dockerfile.

Commande utilisée :

```bash
docker build -t wordpress-custom:1.0 .
```

Vérification :

```bash
docker images
```

L'image `wordpress-custom:1.0` doit apparaître dans la liste.

**Capture 03 – Construction de l'image :**

![Construction de l'image personnalisée](niveau-2-engineer/images/03-build-image.png)

### 5.4. Relancement de MySQL avec le fichier `.env`

Les anciens conteneurs sont arrêtés et supprimés, sans supprimer les volumes persistants.

```bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
```

Relancement de MySQL :

```bash
docker run -d \
  --name mysql-db \
  --network wp-net \
  --restart unless-stopped \
  --env-file .env \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

La politique `unless-stopped` permet le redémarrage automatique du conteneur, sauf s'il a été arrêté volontairement.

**Capture 04 – Lancement de MySQL avec .env :**

![Lancement de MySQL avec fichier environnement](niveau-2-engineer/images/04-lancement-mysql-env.png)

### 5.5. Relancement de WordPress avec une limite mémoire

**Objectif :** utiliser l'image personnalisée et limiter la consommation mémoire du conteneur à 512 Mo.

Commande utilisée :

```bash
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

Vérification :

```bash
docker ps
```

Contrôle du Health Check :

```bash
docker inspect --format='{{.State.Health.Status}}' wordpress-app
```

Résultat attendu :

```text
healthy
```

Vérification de la limite mémoire :

```bash
docker inspect --format='{{.HostConfig.Memory}}' wordpress-app
```

Valeur attendue :

```text
536870912
```

Cette valeur correspond à 512 Mo en octets.

**Capture 05 – WordPress avec Health Check :**

![WordPress avec Health Check et limite mémoire](niveau-2-engineer/images/05-lancement-wp-healthcheck.png)

### 5.6. Inspection du réseau Docker

**Objectif :** vérifier la configuration du réseau `wp-net` et les connexions des conteneurs.

Commande utilisée :

```bash
docker network inspect wp-net
```

Cette commande affiche notamment les adresses IP internes des conteneurs et les informations relatives au réseau.

Les deux conteneurs attendus sont :

- `mysql-db`
- `wordpress-app`

**Capture 06 – Inspection du réseau :**

![Inspection du réseau Docker](niveau-2-engineer/images/06-network-inspect.png)

### 5.7. Bilan du niveau 2

Cette deuxième partie m'a permis d'approfondir mes connaissances sur la personnalisation des images Docker et la gestion des ressources.

J'ai notamment appris à utiliser un fichier `.env`, créer un Dockerfile, intégrer un Health Check et appliquer une politique de redémarrage automatique.

---

# NIVEAU 3 — ARCHITECT
## Orchestration de l'infrastructure avec Docker Compose

### 6. Présentation

Cette dernière étape consiste à centraliser la configuration de l'ensemble de l'infrastructure dans un fichier `docker-compose.yml`.

Trois services sont déployés :

- MySQL : gestion de la base de données.
- WordPress : application web.
- phpMyAdmin : interface graphique d'administration de MySQL.

Docker Compose permet de démarrer et d'arrêter l'ensemble de ces services avec une seule commande.

### 6.1. Copie du fichier `.env`

Le fichier d'environnement créé au niveau précédent est réutilisé.

Commande :

```bash
cp ../niveau-2-engineer/.env .
```

Dans le fichier `.env` du niveau 3, l'adresse du serveur de base de données doit être adaptée au nom du service Docker Compose :

```env
WORDPRESS_DB_HOST=db:3306
```

Cette configuration permet à WordPress de communiquer avec le service MySQL nommé `db`.

### 6.2. Création du fichier `docker-compose.yml`

**Objectif :** définir les trois services, leurs réseaux, leurs volumes et leurs paramètres de fonctionnement dans un seul fichier YAML.

Contenu du fichier :

```yaml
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

**Explication des services :**

| Service | Fonction |
|---|---|
| `db` | Héberge la base de données MySQL |
| `wordpress` | Héberge l'application WordPress |
| `phpmyadmin` | Fournit une interface d'administration MySQL |

**Particularités :**

- MySQL n'expose aucun port directement sur la machine hôte.
- WordPress est accessible sur le port 3000.
- phpMyAdmin est accessible sur le port 8081.
- Les volumes assurent la persistance des données.
- WordPress dispose d'un Health Check et d'une limite mémoire de 512 Mo.

**Capture 01 – Fichier Docker Compose :**

![Configuration Docker Compose](niveau-3-architect/images/01-docker-compose-yml.png)

### 6.3. Déploiement de l'infrastructure

**Objectif :** démarrer simultanément les trois services avec Docker Compose.

Commande utilisée :

```bash
docker compose up -d
```

Vérification :

```bash
docker compose ps
```

Les trois services doivent apparaître dans la liste :

- `mysql-db`
- `wordpress-app`
- `phpmyadmin-app`

Les ports attendus sont :

| Service | Port publié |
|---|---|
| MySQL | Aucun |
| WordPress | 3000 |
| phpMyAdmin | 8081 |

**Capture 02 – Déploiement de la stack :**

![Déploiement Docker Compose](niveau-3-architect/images/02-compose-up.png)

### 6.4. Accès à phpMyAdmin

**Objectif :** vérifier que l'interface d'administration de MySQL fonctionne correctement.

Adresse :

http://localhost:8081

Informations de connexion :

| Champ | Valeur |
|---|---|
| Serveur | db |
| Utilisateur | wpuser |
| Mot de passe | wppass |

phpMyAdmin permet de consulter et d'administrer les bases de données depuis une interface web.

**Capture 03 – Interface phpMyAdmin :**

![Interface phpMyAdmin](niveau-3-architect/images/03-phpmyadmin.png)

### 6.5. Vérification de WordPress

WordPress reste accessible depuis le navigateur à l'adresse :

http://localhost:3000

Cette vérification permet de confirmer que l'application web fonctionne avec l'infrastructure Docker Compose.

### 6.6. Arrêt de l'infrastructure

**Objectif :** arrêter proprement les services et supprimer les conteneurs créés par Docker Compose.

Commande utilisée :

```bash
docker compose down
```

Cette commande arrête et supprime les conteneurs ainsi que le réseau créé par Docker Compose.

Les volumes nommés `mysql_data` et `wp_data` sont conservés par défaut.

**Capture 04 – Arrêt de la stack :**

![Arrêt de l'infrastructure Docker Compose](niveau-3-architect/images/04-compose-down.png)

### 6.7. Bilan du niveau 3

Cette dernière partie m'a permis de découvrir l'orchestration de plusieurs conteneurs avec Docker Compose.

J'ai appris à centraliser une infrastructure dans un fichier YAML, à gérer les communications entre services et à utiliser phpMyAdmin pour administrer une base de données.

---

## 7. Gestion des erreurs rencontrées

Pendant la réalisation du TP, plusieurs difficultés ont été identifiées.

| Problème rencontré | Cause | Solution appliquée |
|---|---|---|
| Erreur de syntaxe avec `&&` | Utilisation de commandes Bash dans PowerShell | Utilisation du terminal Ubuntu WSL |
| Docker API inaccessible | Docker Desktop n'était pas démarré | Démarrage de Docker Desktop |
| Conteneurs déjà existants | Anciens conteneurs toujours présents | Arrêt et suppression avant recréation |
| Configuration du serveur MySQL | Nom du service différent dans Compose | Adaptation de `WORDPRESS_DB_HOST` |
| Problèmes potentiels de configuration YAML | Mauvaise indentation | Vérification de la structure YAML |

Ces difficultés ont permis de mieux comprendre l'environnement Docker, la gestion des conteneurs et l'importance de la configuration des services.

## 8. Comparaison des trois niveaux

| Fonctionnalité | Niveau 1 | Niveau 2 | Niveau 3 |
|---|---|---|---|
| Docker CLI | Oui | Oui | Oui |
| Réseau Docker | wp-net | wp-net | wp_network |
| Volumes persistants | Oui | Oui | Oui |
| Fichier `.env` | Non | Oui | Oui |
| Dockerfile personnalisé | Non | Oui | Non |
| Health Check | Non | Oui | Oui |
| Restart policy | Non | Oui | Oui |
| Limite mémoire 512 Mo | Non | Oui | Oui |
| Docker Compose | Non | Non | Oui |
| phpMyAdmin | Non | Non | Oui |
| Vérification de la persistance | Oui | Volumes réutilisés | Volumes nommés |

## 9. Sécurité et bonnes pratiques

Plusieurs bonnes pratiques ont été appliquées au cours du projet :

- Utilisation de volumes nommés pour conserver les données.
- Séparation des services dans des conteneurs distincts.
- Utilisation de réseaux Docker dédiés.
- Externalisation des variables de configuration dans un fichier `.env`.
- Mise en place d'un Health Check.
- Limitation de la consommation mémoire de WordPress.
- Absence de publication du port MySQL dans le niveau 3.

**Protection des identifiants :**

Les fichiers `.env` contiennent des informations de connexion et ne doivent pas être publiés dans un dépôt GitHub public.

Un fichier `.gitignore` doit être placé à la racine du projet :

```gitignore
.env
**/.env
```

Un fichier `.env.example` peut être fourni avec des valeurs fictives pour présenter la structure des variables nécessaires.

## 10. Bilan général du TP

Ce travail m'a permis de progresser dans l'utilisation de Docker à travers trois niveaux complémentaires.

Au premier niveau, j'ai découvert la création et la gestion des conteneurs, des réseaux et des volumes persistants.

Au deuxième niveau, j'ai approfondi la personnalisation des images Docker, la surveillance des services et la gestion des ressources.

Enfin, au troisième niveau, j'ai appris à orchestrer plusieurs services avec Docker Compose et à intégrer phpMyAdmin pour faciliter l'administration de MySQL.

Ce TP m'a permis de mieux comprendre les principes de conteneurisation, de persistance des données, de communication entre services et d'orchestration d'une infrastructure.

**Conclusion :** les trois niveaux montrent une progression allant du déploiement manuel de conteneurs à la mise en place d'une infrastructure multi-services centralisée et administrable avec Docker Compose.

---

## 11. Récapitulatif des captures d'écran

Toutes les captures d'écran du projet sont organisées dans les dossiers `images/` de chaque niveau.

### Niveau 1 – Novice

| N° | Capture | Description |
|---|---|---|
| 01 | [01-creation-reseau.png](niveau-1-novice/images/01-creation-reseau.png) | Création du réseau Docker |
| 02 | [02-creation-volumes.png](niveau-1-novice/images/02-creation-volumes.png) | Création des volumes |
| 03 | [03-lancement-mysql.png](niveau-1-novice/images/03-lancement-mysql.png) | Lancement de MySQL |
| 04 | [04-lancement-wordpress.png](niveau-1-novice/images/04-lancement-wordpress.png) | Lancement de WordPress |
| 05 | [05-wordpress-installe.png](niveau-1-novice/images/05-wordpress-installe.png) | Installation de WordPress |
| 06 | [06-article-cree.png](niveau-1-novice/images/06-article-cree.png) | Création d'un article |
| 07 | [07-suppression-conteneurs.png](niveau-1-novice/images/07-suppression-conteneurs.png) | Suppression des conteneurs |
| 08 | [08-persistance-verifiee.png](niveau-1-novice/images/08-persistance-verifiee.png) | Vérification de la persistance |

Captures complémentaires :

- [Vérification de la suppression des conteneurs](niveau-1-novice/images/verification-07-suppression-conteneurs.png)
- [Vérification complémentaire de la persistance](niveau-1-novice/images/verification-08-persistance-verifiee.png)

### Niveau 2 – Engineer

| N° | Capture | Description |
|---|---|---|
| 01 | [01-fichier-env.png](niveau-2-engineer/images/01-fichier-env.png) | Configuration du fichier `.env` |
| 02 | [02-dockerfile.png](niveau-2-engineer/images/02-dockerfile.png) | Création du Dockerfile |
| 03 | [03-build-image.png](niveau-2-engineer/images/03-build-image.png) | Construction de l'image personnalisée |
| 04 | [04-lancement-mysql-env.png](niveau-2-engineer/images/04-lancement-mysql-env.png) | Lancement de MySQL avec `.env` |
| 05 | [05-lancement-wp-healthcheck.png](niveau-2-engineer/images/05-lancement-wp-healthcheck.png) | WordPress avec Health Check |
| 06 | [06-network-inspect.png](niveau-2-engineer/images/06-network-inspect.png) | Inspection du réseau Docker |

### Niveau 3 – Architect

| N° | Capture | Description |
|---|---|---|
| 01 | [01-docker-compose-yml.png](niveau-3-architect/images/01-docker-compose-yml.png) | Configuration du fichier Docker Compose |
| 02 | [02-compose-up.png](niveau-3-architect/images/02-compose-up.png) | Déploiement de l'infrastructure |
| 03 | [03-phpmyadmin.png](niveau-3-architect/images/03-phpmyadmin.png) | Interface phpMyAdmin |
| 04 | [04-compose-down.png](niveau-3-architect/images/04-compose-down.png) | Arrêt de l'infrastructure |

---

**FIN DU PROJET – TD DOCKER**

>>>>>>> 0ac638164ac8cd7487293398ad6ba6c3a8168574
