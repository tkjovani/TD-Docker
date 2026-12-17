# Niveau 1 – NOVICE : Déploiement de WordPress et MySQL avec Docker

## 1. Présentation du projet

Cette première partie du TP consiste à déployer une application WordPress associée à une base de données MySQL en utilisant les commandes Docker en ligne de commande (CLI).

L'objectif est de découvrir les fonctionnalités fondamentales de Docker et de comprendre comment plusieurs conteneurs peuvent communiquer entre eux tout en conservant leurs données.

### Objectifs

- Créer un réseau Docker dédié.
- Créer des volumes persistants.
- Déployer un conteneur MySQL.
- Déployer un conteneur WordPress.
- Configurer la communication entre les deux conteneurs.
- Accéder à WordPress depuis un navigateur.
- Effectuer une première installation de WordPress.
- Créer un article de test.
- Vérifier la persistance des données après suppression des conteneurs.

## 2. Architecture technique

Le déploiement repose sur deux conteneurs Docker :

| Composant | Fonction | Image |
|---|---|---|
| MySQL | Gestion de la base de données | mysql:8.0 |
| WordPress | Application web | wordpress:latest |

### Configuration utilisée

| Élément | Configuration |
|---|---|
| Réseau Docker | `wp-net` |
| Volume MySQL | `mysql-data` |
| Volume WordPress | `wp-data` |
| Conteneur MySQL | `mysql-db` |
| Conteneur WordPress | `wordpress-app` |
| Base de données | `wordpress` |
| Utilisateur MySQL | `wpuser` |
| Port d'accès | `3000` |
| Port interne | `80` |

## 3. Réalisation du déploiement

### Étape 1 : Création du réseau Docker

**Objectif :** créer un réseau dédié permettant aux conteneurs WordPress et MySQL de communiquer entre eux.

**Commande utilisée :**

```bash
docker network create wp-net
```

**Vérification :**

```bash
docker network ls
```

Le réseau `wp-net` doit apparaître dans la liste des réseaux Docker.

**Capture d'écran :**

![Création du réseau Docker](images/01-creation-reseau.png)

---

### Étape 2 : Création des volumes persistants

**Objectif :** créer deux volumes afin de conserver les données de MySQL et les fichiers WordPress indépendamment des conteneurs.

**Commandes utilisées :**

```bash
docker volume create mysql-data
docker volume create wp-data
```

**Vérification :**

```bash
docker volume ls
```

Les volumes `mysql-data` et `wp-data` doivent apparaître dans la liste.

**Capture d'écran :**

![Création des volumes Docker](images/02-creation-volumes.png)

---

### Étape 3 : Déploiement du conteneur MySQL

**Objectif :** démarrer le serveur MySQL et créer la base de données destinée à WordPress.

**Commande utilisée :**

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

- `-d` : exécution en arrière-plan.
- `--name` : attribution du nom du conteneur.
- `--network` : connexion au réseau dédié.
- `-v` : association du volume persistant.
- `-e` : définition des variables d'environnement.
- `mysql:8.0` : image utilisée.

**Vérification :**

```bash
docker ps
```

Le conteneur `mysql-db` doit être démarré.

**Capture d'écran :**

![Déploiement du conteneur MySQL](images/03-lancement-mysql.png)

---

### Étape 4 : Déploiement du conteneur WordPress

**Objectif :** lancer WordPress et le connecter au serveur MySQL.

**Commande utilisée :**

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

**Explication :**

- `-p 3000:80` : redirection du port 3000 vers le port 80.
- `--network wp-net` : connexion au même réseau que MySQL.
- `-v wp-data:/var/www/html` : stockage persistant des fichiers WordPress.
- `WORDPRESS_DB_HOST` : adresse du serveur MySQL.
- Les autres variables définissent les paramètres de connexion à la base de données.

**Vérification :**

```bash
docker ps
```

Les deux conteneurs doivent être actifs.

**Capture d'écran :**

![Déploiement de WordPress](images/04-lancement-wordpress.png)

---

### Étape 5 : Installation de WordPress

**Objectif :** accéder à l'interface d'installation de WordPress depuis un navigateur web.

**Adresse utilisée :**

http://localhost:3000

L'installation permet notamment de :

- Choisir la langue.
- Définir le titre du site.
- Créer un compte administrateur.
- Configurer les informations initiales du site.

Une fois l'installation terminée, l'interface d'administration WordPress devient accessible.

**Capture d'écran :**

![Installation de WordPress](images/05-wordpress-installe.png)

---

### Étape 6 : Création d'un article de test

**Objectif :** vérifier le bon fonctionnement de WordPress en créant un premier article.

Depuis le tableau de bord WordPress :

1. Accéder à la rubrique Articles.
2. Cliquer sur Ajouter un article.
3. Saisir un titre et un contenu.
4. Publier l'article.

Cette opération permet de vérifier que WordPress fonctionne correctement et que les données peuvent être enregistrées dans la base MySQL.

**Capture d'écran :**

![Création d'un article WordPress](images/06-article-cree.png)

---

### Étape 7 : Suppression des conteneurs

**Objectif :** tester la conservation des données après la suppression des conteneurs Docker.

Les conteneurs WordPress et MySQL sont supprimés afin de vérifier que les données stockées dans les volumes persistent indépendamment des conteneurs.

**Commandes utilisées :**

```bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
```

**Vérification :**

```bash
docker ps -a
```

Les deux conteneurs ne doivent plus apparaître parmi les conteneurs existants.

Les volumes `mysql-data` et `wp-data` doivent cependant être conservés.

**Capture d'écran :**

![Suppression des conteneurs](images/07-suppression-conteneurs.png)

**Capture complémentaire de vérification :**

![Vérification de la suppression des conteneurs](images/verification-07-suppression-conteneurs.png)

---

### Étape 8 : Vérification de la persistance des données

**Objectif :** vérifier que les données WordPress sont conservées après la suppression et la recréation des conteneurs.

Les nouveaux conteneurs doivent être recréés en utilisant les mêmes volumes persistants et les mêmes paramètres de connexion.

Après leur redémarrage :

1. Vérifier que les deux conteneurs fonctionnent.
2. Accéder à nouveau à WordPress.
3. Se connecter à l'administration.
4. Vérifier que le site est toujours présent.
5. Vérifier que l'article créé précédemment est toujours disponible.

**Résultat attendu :**

Le site WordPress et l'article précédemment créé doivent être conservés malgré la suppression des anciens conteneurs.

Cette vérification démontre l'intérêt des volumes Docker dans la persistance des données.

**Capture d'écran :**

![Persistance des données vérifiée](images/08-persistance-verifiee.png)

**Capture complémentaire de vérification :**

![Vérification complémentaire de la persistance](images/verification-08-persistance-verifiee.png)

---

## 4. Architecture finale

L'architecture mise en place repose sur deux conteneurs reliés par un réseau Docker commun.

```text
              MACHINE HÔTE
                   |
             localhost:3000
                   |
                   v
        +----------------------+
        |     WORDPRESS-APP    |
        |        Port 80       |
        +----------------------+
                   |
                   |
              Réseau wp-net
                   |
                   v
        +----------------------+
        |        MYSQL-DB      |
        |       Port 3306      |
        +----------------------+
                   |
                   v
              mysql-data

        Volume WordPress :
        wp-data -> /var/www/html
```

## 5. Gestion des erreurs rencontrées

Les éventuelles difficultés rencontrées pendant la réalisation sont répertoriées dans le tableau suivant.

| Problème | Cause possible | Solution |
|---|---|---|
| Port 3000 indisponible | Port déjà utilisé | Libérer le port ou en choisir un autre |
| MySQL ne démarre pas | Problème de configuration | Consulter les logs Docker |
| WordPress ne se connecte pas à MySQL | Paramètres incorrects ou MySQL indisponible | Vérifier les identifiants et le réseau |
| Site WordPress inaccessible | Conteneur arrêté ou problème de port | Vérifier avec `docker ps` |
| Données non conservées | Volume absent ou mauvais montage | Vérifier les volumes associés |

*Seules les erreurs effectivement rencontrées doivent être présentées comme des incidents constatés.*

## 6. Bilan du niveau 1

Cette première partie du TP m'a permis de découvrir et de mettre en pratique les fonctionnalités essentielles de Docker.

J'ai notamment appris à :

- Créer et gérer un réseau Docker.
- Utiliser des volumes persistants.
- Déployer plusieurs conteneurs indépendants.
- Configurer la communication entre WordPress et MySQL.
- Accéder à une application conteneurisée depuis un navigateur.
- Vérifier la persistance des données après suppression des conteneurs.

Le test de persistance constitue une étape importante, car il démontre que les données ne dépendent pas directement de l'existence des conteneurs, mais qu'elles sont conservées dans les volumes Docker.

**Conclusion :** le niveau 1 a permis de mettre en place une architecture WordPress/MySQL fonctionnelle en utilisant uniquement Docker CLI et de comprendre les principes fondamentaux de la conteneurisation.

---

## 7. Organisation des captures d'écran

Toutes les captures d'écran utilisées dans cette documentation sont regroupées dans le dossier `images/`.

| N° | Capture | Description |
|---|---|---|
| 01 | `01-creation-reseau.png` | Création du réseau |
| 02 | `02-creation-volumes.png` | Création des volumes |
| 03 | `03-lancement-mysql.png` | Déploiement MySQL |
| 04 | `04-lancement-wordpress.png` | Déploiement WordPress |
| 05 | `05-wordpress-installe.png` | Installation de WordPress |
| 06 | `06-article-cree.png` | Création d'un article |
| 07 | `07-suppression-conteneurs.png` | Suppression des conteneurs |
| 08 | `08-persistance-verifiee.png` | Vérification de la persistance |
| 09 | `verification-07-suppression-conteneurs.png` | Vérification complémentaire de suppression |
| 10 | `verification-08-persistance-verifiee.png` | Vérification complémentaire de persistance |

**Fin du niveau 1 – Novice**