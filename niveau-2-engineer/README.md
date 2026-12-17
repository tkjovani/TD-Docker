# Niveau 2 – ENGINEER : Personnalisation et optimisation du déploiement Docker

## 1. Présentation du projet

Cette deuxième partie du TP consiste à améliorer l'architecture WordPress et MySQL réalisée au niveau 1.

L'objectif est d'aller plus loin dans l'utilisation de Docker en introduisant des mécanismes de configuration, de surveillance et de gestion des ressources.

Cette étape permet notamment de centraliser les variables d'environnement, de construire une image personnalisée de WordPress, d'intégrer un Health Check et de définir des limites de ressources pour les conteneurs.

### Objectifs

- Centraliser les variables de configuration dans un fichier `.env`.
- Créer un Dockerfile personnalisé.
- Ajouter un Health Check pour surveiller WordPress.
- Construire une image Docker personnalisée.
- Configurer une politique de redémarrage automatique.
- Limiter la mémoire du conteneur WordPress à 512 Mo.
- Inspecter le réseau Docker et ses conteneurs.

## 2. Architecture et configuration

Le déploiement conserve les deux composants principaux du niveau précédent.

| Composant | Configuration |
|---|---|
| Application web | WordPress |
| Base de données | MySQL 8.0 |
| Image personnalisée | wordpress-custom:1.0 |
| Réseau Docker | wp-net |
| Volume MySQL | mysql-data |
| Volume WordPress | wp-data |
| Port WordPress | 3000 |
| Limite mémoire WordPress | 512 Mo |
| Politique de redémarrage | unless-stopped |
| Fichier de configuration | .env |

## 3. Étapes de réalisation

### Étape 1 : Création du fichier d'environnement `.env`

**Objectif :**

Centraliser les variables d'environnement nécessaires à la configuration de MySQL et WordPress.

Cette méthode permet de regrouper les paramètres de connexion dans un seul fichier plutôt que de les répéter directement dans les commandes Docker.

**Contenu du fichier `.env` :**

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

**Explication :**

- `MYSQL_ROOT_PASSWORD` : mot de passe administrateur de MySQL.
- `MYSQL_DATABASE` : nom de la base de données.
- `MYSQL_USER` : utilisateur MySQL.
- `MYSQL_PASSWORD` : mot de passe de cet utilisateur.
- `WORDPRESS_DB_HOST` : adresse du serveur MySQL.
- Les autres variables WordPress permettent de configurer la connexion à la base de données.

Le fichier sera ensuite utilisé avec l'option `--env-file` lors du lancement des conteneurs.

**Capture d'écran :**

![Création du fichier .env](images/01-fichier-env.png)

---

### Étape 2 : Création du Dockerfile personnalisé

**Objectif :**

Créer une image WordPress personnalisée à partir de l'image officielle en ajoutant un mécanisme de surveillance de l'application.

**Contenu du Dockerfile :**

```dockerfile
FROM wordpress:latest

# Vérification périodique que le serveur Apache/WordPress répond bien
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

**Explication des instructions :**

| Instruction | Fonction |
|---|---|
| `FROM wordpress:latest` | Utilise l'image officielle WordPress |
| `HEALTHCHECK` | Active la surveillance de l'état du conteneur |
| `--interval=30s` | Vérification toutes les 30 secondes |
| `--timeout=5s` | Délai maximal d'une vérification |
| `--start-period=15s` | Période initiale de démarrage |
| `--retries=3` | Nombre d'échecs avant le statut unhealthy |
| `curl -f` | Vérifie la réponse HTTP de WordPress |

Le Health Check permet de vérifier que le service répond correctement et pas seulement que le conteneur est démarré.

**Capture d'écran :**

![Création du Dockerfile personnalisé](images/02-dockerfile.png)

---

### Étape 3 : Construction de l'image personnalisée

**Objectif :**

Construire une nouvelle image Docker à partir du Dockerfile précédemment créé.

**Commande utilisée :**

```bash
docker build -t wordpress-custom:1.0 .
```

**Explication :**

- `docker build` : lance la construction de l'image.
- `-t` : attribue un nom et une version à l'image.
- `wordpress-custom` : nom de l'image.
- `1.0` : numéro de version.
- `.` : indique que le Dockerfile se trouve dans le répertoire courant.

**Vérification :**

```bash
docker images
```

L'image `wordpress-custom:1.0` doit apparaître dans la liste des images Docker.

**Capture d'écran :**

![Construction de l'image Docker personnalisée](images/03-build-image.png)

---

### Étape 4 : Relancement du conteneur MySQL avec le fichier .env

**Objectif :**

Recréer le conteneur MySQL en utilisant le fichier d'environnement et en configurant une politique de redémarrage automatique.

Les anciens conteneurs sont arrêtés et supprimés tout en conservant les volumes persistants du niveau précédent.

**Commandes utilisées :**

```bash
docker stop wordpress-app mysql-db
docker rm wordpress-app mysql-db
```

**Relancement de MySQL :**

```bash
docker run -d \
  --name mysql-db \
  --network wp-net \
  --restart unless-stopped \
  -v mysql-data:/var/lib/mysql \
  --env-file .env \
  mysql:8.0
```

**Explication :**

- `--restart unless-stopped` : configure le redémarrage automatique.
- `--env-file .env` : charge les variables d'environnement.
- `-v mysql-data:/var/lib/mysql` : conserve les données MySQL.
- `--network wp-net` : connecte le conteneur au réseau existant.

**Vérification :**

```bash
docker ps
```

Le conteneur `mysql-db` doit apparaître avec le statut `Up`.

**Capture d'écran :**

![Relancement de MySQL avec le fichier .env](images/04-lancement-mysql-env.png)

---

### Étape 5 : Relancement de WordPress avec Health Check et limite mémoire

**Objectif :**

Déployer WordPress à partir de l'image personnalisée en appliquant une politique de redémarrage automatique et une limite mémoire de 512 Mo.

**Commande utilisée :**

```bash
docker run -d \
  --name wordpress-app \
  --network wp-net \
  -p 3000:80 \
  -v wp-data:/var/www/html \
  --env-file .env \
  --restart unless-stopped \
  --memory="512m" \
  wordpress-custom:1.0
```

**Explication des paramètres :**

| Paramètre | Fonction |
|---|---|
| `wordpress-custom:1.0` | Utilise l'image personnalisée |
| `--env-file .env` | Charge les variables d'environnement |
| `--restart unless-stopped` | Active le redémarrage automatique |
| `--memory="512m"` | Limite la mémoire à 512 Mo |
| `-p 3000:80` | Expose WordPress sur le port 3000 |
| `-v wp-data:/var/www/html` | Conserve les fichiers WordPress |
| `--network wp-net` | Connecte WordPress au réseau Docker |

**Vérification du conteneur :**

```bash
docker ps
```

**Vérification du Health Check :**

```bash
docker inspect --format='{{.State.Health.Status}}' wordpress-app
```

Résultat attendu après une vérification réussie :

```text
healthy
```

**Vérification de la limite mémoire :**

```bash
docker inspect --format='{{.HostConfig.Memory}}' wordpress-app
```

Résultat attendu :

```text
536870912
```

Cette valeur correspond à 512 Mo exprimés en octets.

**Capture d'écran :**

![Lancement de WordPress avec Health Check et limite mémoire](images/05-lancement-wp-healthcheck.png)

---

### Étape 6 : Inspection du réseau Docker

**Objectif :**

Examiner la configuration du réseau Docker afin de vérifier que les conteneurs WordPress et MySQL sont correctement connectés au réseau `wp-net`.

**Commande utilisée :**

```bash
docker network inspect wp-net
```

**Explication :**

Cette commande affiche les informations détaillées du réseau Docker :

- Le nom et l'identifiant du réseau.
- Le type de réseau utilisé.
- La configuration IP.
- Les sous-réseaux et les passerelles.
- Les conteneurs connectés au réseau.

**Résultat attendu :**

Les deux conteneurs suivants doivent apparaître dans la section `Containers` :

- `mysql-db`
- `wordpress-app`

Cette inspection permet de confirmer que les deux services partagent le même réseau Docker.

**Capture d'écran :**

![Inspection du réseau Docker wp-net](images/06-network-inspect.png)
---

## 4. Architecture finale

L'architecture finale repose sur deux conteneurs connectés à un réseau Docker commun.

```text
                 MACHINE HÔTE
                      |
                localhost:3000
                      |
                      v
        +----------------------------+
        |       WORDPRESS-APP        |
        |                            |
        | Image : wordpress-custom   |
        | Version : 1.0              |
        | Health Check               |
        | Mémoire : 512 Mo           |
        | Restart : unless-stopped   |
        +----------------------------+
                      |
                  Réseau wp-net
                      |
                      v
        +----------------------------+
        |          MYSQL-DB          |
        |                            |
        | Image : mysql:8.0          |
        | Restart : unless-stopped   |
        +----------------------------+
                      |
                      v
                  mysql-data

        Volume WordPress : wp-data
        Configuration : .env
```

## 5. Gestion des erreurs rencontrées

Les difficultés rencontrées pendant la réalisation peuvent être répertoriées dans le tableau suivant.

| Problème | Cause possible | Solution |
|---|---|---|
| Image non construite | Erreur dans le Dockerfile | Vérifier la syntaxe |
| Variables non chargées | Fichier .env mal placé | Vérifier son emplacement |
| WordPress inaccessible | Conteneur arrêté ou port indisponible | Vérifier docker ps et les logs |
| Health Check en échec | Serveur Apache non prêt ou requête HTTP en échec | Consulter les logs et l'état de santé |
| Limite mémoire incorrecte | Paramètre --memory absent | Recréer le conteneur avec la bonne limite |
| Conteneurs absents du réseau | Mauvaise configuration réseau | Vérifier docker network inspect |

*Seules les erreurs réellement rencontrées doivent être présentées comme des incidents constatés.*

## 6. Bilan du niveau 2

Cette deuxième partie du TP m'a permis d'approfondir mes connaissances sur Docker en passant d'un déploiement simple à une configuration plus avancée.

J'ai appris à :

- Centraliser les paramètres dans un fichier `.env`.
- Personnaliser une image Docker avec un Dockerfile.
- Mettre en place un Health Check.
- Construire et utiliser une image personnalisée.
- Configurer une politique de redémarrage automatique.
- Limiter les ressources mémoire d'un conteneur.
- Inspecter un réseau Docker et ses conteneurs connectés.

**Conclusion :** le niveau 2 permet de rendre le déploiement WordPress/MySQL plus structuré et contrôlé, tout en découvrant des mécanismes importants de gestion et de surveillance des conteneurs.

---

## 7. Organisation des captures d'écran

Toutes les captures utilisées dans cette documentation sont regroupées dans le dossier `images/`.

| N° | Nom du fichier | Description |
|---|---|---|
| 01 | `01-fichier-env.png` | Création du fichier d'environnement |
| 02 | `02-dockerfile.png` | Création du Dockerfile |
| 03 | `03-build-image.png` | Construction de l'image personnalisée |
| 04 | `04-lancement-mysql-env.png` | Relancement de MySQL avec .env |
| 05 | `05-lancement-wp-healthcheck.png` | WordPress avec Health Check et limite mémoire |
| 06 | `06-network-inspect.png` | Inspection du réseau Docker |

**Fin du niveau 2 – ENGINEER**