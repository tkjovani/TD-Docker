# Niveau 3 – ARCHITECT : Orchestration de WordPress, MySQL et phpMyAdmin avec Docker Compose

## 1. Présentation du projet

Cette troisième partie du TP consiste à faire évoluer l'architecture WordPress et MySQL réalisée dans les deux premiers niveaux en utilisant Docker Compose.

Contrairement aux précédentes étapes, qui reposaient sur des commandes Docker individuelles, cette partie permet de décrire et de gérer l'ensemble de l'infrastructure à partir d'un seul fichier YAML.

L'objectif est de centraliser la configuration des différents services, de faciliter leur déploiement et de simplifier leur administration.

### Objectifs

- Centraliser les variables d'environnement dans un fichier `.env`.
- Décrire l'ensemble de l'infrastructure dans un fichier `docker-compose.yml`.
- Déployer MySQL sans publier son port sur la machine hôte.
- Déployer WordPress sur le port 3000.
- Ajouter phpMyAdmin pour administrer la base de données.
- Configurer les volumes persistants.
- Définir les politiques de redémarrage automatique.
- Limiter la mémoire de WordPress à 512 Mo.
- Déployer et arrêter toute l'infrastructure avec Docker Compose.

## 2. Architecture et configuration

L'infrastructure repose sur trois services principaux :

| Service | Rôle | Image Docker |
|---|---|---|
| db | Gestion de la base de données | mysql:8.0 |
| wordpress | Application web | wordpress:latest |
| phpmyadmin | Administration de MySQL | phpmyadmin:latest |

### Configuration utilisée

| Élément | Configuration |
|---|---|
| Réseau Docker | wp_network |
| Pilote réseau | bridge |
| Volume MySQL | mysql_data |
| Volume WordPress | wp_data |
| Port WordPress | 3000 |
| Port phpMyAdmin | 8081 |
| Port MySQL interne | 3306 |
| Limite mémoire WordPress | 512 Mo |
| Politique de redémarrage | unless-stopped |
| Fichier de configuration | .env |

**Particularité de cette architecture :**

Le service MySQL n'expose aucun port directement sur la machine hôte. Il reste accessible uniquement depuis les autres services connectés au réseau Docker.

## 3. Étapes de réalisation

### Étape 1 : Copie du fichier d'environnement `.env`

**Objectif :**

Réutiliser le fichier `.env` créé au niveau 2 afin de conserver les paramètres de connexion à MySQL et WordPress.

**Commande utilisée :**

```bash
cp ../niveau-2-engineer/.env .
```

Cette commande permet de copier le fichier `.env` du dossier `niveau-2-engineer` vers le dossier `niveau-3-architect`.

**Configuration importante :**

Dans le fichier `.env`, l'adresse du serveur MySQL doit correspondre au nom du service défini dans Docker Compose.

```env
WORDPRESS_DB_HOST=db:3306
```

Le nom `db` permet à WordPress de retrouver le serveur MySQL grâce au système DNS interne de Docker Compose.

**Capture d'écran :**

La copie du fichier `.env` ne disposant pas d'une capture dédiée dans le dossier images, cette opération est documentée dans le texte.

---

### Étape 2 : Création du fichier `docker-compose.yml`

**Objectif :**

Décrire les trois services de l'infrastructure dans un seul fichier de configuration YAML.

Le fichier `docker-compose.yml` permet de définir les images, les volumes, les réseaux, les ports et les paramètres de fonctionnement des conteneurs.

**Services configurés :**

#### 2.1. Service MySQL (db)

Le service `db` utilise l'image officielle MySQL 8.0.

Il assure le stockage des données WordPress et utilise un volume persistant nommé `mysql_data`.

Le port 3306 n'est pas publié sur la machine hôte, ce qui limite l'accès à la base de données au réseau Docker.

#### 2.2. Service WordPress

Le service WordPress utilise l'image officielle `wordpress:latest`.

Il communique avec MySQL grâce au réseau Docker et utilise le port 3000 pour être accessible depuis le navigateur.

Une limite mémoire de 512 Mo et une politique de redémarrage automatique sont configurées.

Un Health Check permet également de surveiller l'état du service.

#### 2.3. Service phpMyAdmin

Le service phpMyAdmin utilise l'image `phpmyadmin:latest`.

Il permet d'administrer graphiquement la base de données MySQL depuis un navigateur web.

Son interface est accessible sur le port 8081.

**Principales configurations :**

| Paramètre | Fonction |
|---|---|
| `services` | Déclare les différents services |
| `image` | Définit l'image Docker utilisée |
| `container_name` | Attribue un nom au conteneur |
| `restart` | Définit la politique de redémarrage |
| `env_file` | Charge les variables du fichier `.env` |
| `ports` | Définit les ports accessibles depuis l'hôte |
| `volumes` | Assure la persistance des données |
| `networks` | Connecte les services au réseau Docker |
| `depends_on` | Définit les dépendances entre services |
| `mem_limit` | Définit la limite mémoire |
| `healthcheck` | Vérifie l'état de santé du service |

**Capture d'écran :**

![Fichier Docker Compose](images/01-docker-compose-yml.png)

---

### Étape 3 : Déploiement de toute l'infrastructure

**Objectif :**

Démarrer simultanément les trois services définis dans le fichier `docker-compose.yml`.

**Commande utilisée :**

```bash
docker compose up -d
```

**Explication :**

- `docker compose` : utilise Docker Compose pour gérer l'infrastructure.
- `up` : crée et démarre les services.
- `-d` : exécute les conteneurs en arrière-plan.

Cette commande permet de déployer automatiquement MySQL, WordPress et phpMyAdmin.

**Vérification :**

```bash
docker compose ps
```

Cette commande permet de vérifier l'état des différents services.

**Résultat attendu :**

Les trois services doivent être actifs :

- `db` : serveur MySQL.
- `wordpress` : application web.
- `phpmyadmin` : interface d'administration.

Les ports publiés doivent correspondre à la configuration :

| Service | Port |
|---|---|
| MySQL | Aucun port publié sur l'hôte |
| WordPress | 3000 |
| phpMyAdmin | 8081 |

**Capture d'écran :**

![Déploiement de la stack Docker Compose](images/02-compose-up.png)

---

### Étape 4 : Accès à phpMyAdmin

**Objectif :**

Vérifier le fonctionnement de phpMyAdmin et accéder à l'interface d'administration de la base de données MySQL.

**Adresse utilisée :**

http://localhost:8081

**Informations de connexion :**

| Champ | Valeur |
|---|---|
| Serveur | db |
| Utilisateur | wpuser |
| Mot de passe | wppass |

Le serveur `db` correspond au nom du service MySQL déclaré dans le fichier Docker Compose.

Une fois connecté, phpMyAdmin permet notamment de :

- Consulter les bases de données.
- Afficher les tables.
- Examiner les données enregistrées.
- Administrer la base WordPress.

**Capture d'écran :**

![Interface phpMyAdmin](images/03-phpmyadmin.png)

---

### Étape 5 : Vérification de l'accès à WordPress

**Objectif :**

Vérifier que l'application WordPress reste accessible après le déploiement de l'ensemble de l'infrastructure.

**Adresse utilisée :**

http://localhost:3000

L'accès à cette adresse permet de vérifier que le service WordPress répond correctement aux requêtes HTTP.

Cette vérification complète le test de fonctionnement de l'application web et de sa connexion à la base de données.

---

### Étape 6 : Arrêt de l'infrastructure avec Docker Compose

**Objectif :**

Arrêter proprement l'ensemble des services et supprimer les conteneurs créés par Docker Compose.

**Commande utilisée :**

```bash
docker compose down
```

**Explication :**

La commande `docker compose down` permet :

- D'arrêter les conteneurs de la stack.
- De supprimer les conteneurs concernés.
- De supprimer le réseau créé automatiquement par Docker Compose.

Les volumes nommés ne sont pas supprimés par défaut. Les données MySQL et WordPress restent donc conservées.

**Vérification :**

```bash
docker compose ps
```

Les services ne doivent plus apparaître comme actifs.

**Capture d'écran :**

![Arrêt de la stack Docker Compose](images/04-compose-down.png)

---

## 4. Architecture finale

L'infrastructure finale repose sur trois services connectés au même réseau Docker.

```text
                   MACHINE HÔTE
                        |
           +------------+------------+
           |                         |
           v                         v
    localhost:3000             localhost:8081
           |                         |
           v                         v
    +-------------+           +-------------+
    |  WORDPRESS  |           | PHPMYADMIN  |
    |             |           |             |
    | Port 80     |           | Port 80     |
    | Mémoire     |           +-------------+
    | 512 Mo      |                  |
    +-------------+                  |
           |                         |
           +------------+------------+
                        |
                  Réseau wp_network
                        |
                        v
                 +-------------+
                 |    MYSQL    |
                 |             |
                 |  Port 3306  |
                 |  Interne    |
                 +-------------+
                        |
                        v
                    mysql_data

             Volume WordPress :
                  wp_data
```

### Organisation des volumes

| Volume | Emplacement dans le conteneur | Utilisation |
|---|---|---|
| mysql_data | `/var/lib/mysql` | Conservation de la base de données |
| wp_data | `/var/www/html` | Conservation des fichiers WordPress |

Ces volumes permettent de conserver les données indépendamment du cycle de vie des conteneurs.

## 5. Gestion des erreurs rencontrées

Les éventuelles difficultés rencontrées pendant la réalisation peuvent être répertoriées dans le tableau suivant.

| Problème | Cause possible | Solution |
|---|---|---|
| Erreur de configuration YAML | Mauvaise indentation | Vérifier la structure du fichier |
| WordPress ne se connecte pas à MySQL | Mauvais nom de serveur | Utiliser `db:3306` |
| phpMyAdmin inaccessible | Port 8081 indisponible | Vérifier la configuration des ports |
| Service MySQL indisponible | Problème de démarrage | Consulter les logs Docker |
| Volume non retrouvé | Mauvaise déclaration du volume | Vérifier la section volumes |
| Conteneur non démarré | Erreur de configuration Compose | Utiliser `docker compose logs` |

*Seules les erreurs réellement rencontrées doivent être présentées comme des incidents constatés.*

## 6. Bilan du niveau 3

Cette troisième partie du TP m'a permis de découvrir Docker Compose et de comprendre son intérêt dans la gestion d'une infrastructure composée de plusieurs services.

J'ai appris à :

- Décrire une infrastructure complète dans un fichier YAML.
- Centraliser les paramètres de configuration.
- Déployer plusieurs services simultanément.
- Configurer les communications internes entre conteneurs.
- Administrer une base de données avec phpMyAdmin.
- Gérer les volumes persistants.
- Arrêter proprement une infrastructure avec une seule commande.

**Conclusion :**

Le niveau 3 permet de passer d'une gestion individuelle des conteneurs à une orchestration centralisée avec Docker Compose. Cette approche simplifie le déploiement, la maintenance et l'administration d'une infrastructure composée de plusieurs services.

---

## 7. Organisation des captures d'écran

Toutes les captures utilisées dans cette documentation sont regroupées dans le dossier `images/`.

| N° | Nom du fichier | Description |
|---|---|---|
| 01 | `01-docker-compose-yml.png` | Création du fichier Docker Compose |
| 02 | `02-compose-up.png` | Déploiement des trois services |
| 03 | `03-phpmyadmin.png` | Accès à l'interface phpMyAdmin |
| 04 | `04-compose-down.png` | Arrêt de l'infrastructure |

**Fin du niveau 3 – ARCHITECT**