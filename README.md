# NestShop - boutique en ligne de produits artisanaux, conteneurisée

![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![Tests](https://img.shields.io/badge/tests-9%20passed-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-96%25-brightgreen)

NestShop est une petite boutique en ligne : on peut voir les produits et passer une commande.
C'est mon projet final de la formation DevNest Academy. L'application est volontairement simple, le travail principal porte sur l'organisation (Scrum, Git Flow), Docker, la CI/CD avec Jenkins et la sécurité (DevSecOps).

## Fonctionnalités

- Liste des produits avec le prix et le stock
- Passage d'une commande
- Le total est calculé par le serveur (si le client envoie un total, il n'est pas pris en compte)
- La commande est refusée si le stock ne suffit pas
- Liste des commandes, de la plus récente à la plus ancienne
- Une route `/health` pour savoir si l'API et la base de données fonctionnent

Routes de l'API :

| Méthode | Route           | Description            |
|---------|-----------------|------------------------|
| GET     | `/api/products` | liste des produits     |
| GET     | `/api/orders`   | liste des commandes    |
| POST    | `/api/orders`   | créer une commande     |
| GET     | `/health`       | état de l'API et de la base |

## Architecture

Le projet tourne dans 3 conteneurs :

- **frontend** : l'application Angular, servie par Nginx. Nginx sert aussi de reverse proxy : il envoie les requêtes `/api/` vers l'API.
- **api** : l'API en FastAPI (Python).
- **db** : la base PostgreSQL, avec un script qui crée les tables et ajoute 6 produits.

```
Navigateur  --->  frontend (Nginx + Angular)  --->  api (FastAPI)  --->  db (PostgreSQL)
```

Les conteneurs ne tournent pas en root et ont tous un healthcheck. L'API attend que la base soit prête avant de démarrer.

## Technologies

- Backend : Python 3.13, FastAPI, SQLAlchemy
- Frontend : Angular, Nginx 1.31.7
- Base de données : PostgreSQL 17
- Tests : pytest, ruff
- Conteneurs : Docker, Docker Compose, Docker Hub
- CI/CD : Jenkins (Multibranch Pipeline), notifications Discord
- Sécurité : Gitleaks, SonarQube, Trivy, Syft, OWASP ZAP, SOPS + age
- Organisation : Trello, GitHub

## Organisation du dépôt

```
api/                        code de l'API + tests
frontend/                   application Angular + configuration Nginx
db/                         image PostgreSQL + init.sql
secrets/app.enc.yaml        secrets chiffrés avec SOPS
docker-compose.yml          pour lancer le projet en local
docker-compose.deploy.yml   pour le déploiement staging / production
Jenkinsfile                 le pipeline
.env.example                modèle du fichier .env (sans vraies valeurs)
```

## Lancer le projet en local

Il faut avoir Docker installé.

```bash
git clone https://github.com/DieMbaye/nestshop.git
cd nestshop
cp .env.example .env
```

Remplir le fichier `.env` avec vos valeurs, puis :

```bash
docker compose up -d --build
```

L'application est disponible sur http://localhost.

Pour vérifier que tout est bien démarré :

```bash
docker compose ps
curl http://localhost/health
```

Pour arrêter : `docker compose down`

Le fichier `.env` est dans le `.gitignore`, il ne doit jamais être envoyé sur GitHub.

## Tests

```bash
cd api
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
pytest -v --cov=app
ruff check app tests
```

Les tests utilisent une base SQLite en mémoire, donc pas besoin de PostgreSQL pour les lancer.
Il y a 9 tests et la couverture est de 96 %.

## Pipeline CI/CD

Le pipeline est dans le `Jenkinsfile`. Jenkins vérifie le dépôt chaque minute et lance un build sur chaque branche.

Les étapes, dans l'ordre :

1. Checkout du code
2. Gitleaks (recherche de secrets dans tout l'historique Git)
3. Lint avec ruff
4. Tests avec pytest
5. Analyse SonarQube puis Quality Gate (le pipeline s'arrête si elle échoue)
6. Trivy sur les dépendances
7. Build des images Docker
8. Trivy sur les images (le pipeline s'arrête s'il y a une faille critique qui a un correctif)
9. Génération du SBOM avec Syft
10. Push des images sur Docker Hub
11. Déploiement
12. Smoke test sur `/health`
13. Scan ZAP (seulement en staging)

Ce qui change selon la branche :

- `feature/*` : vérifications, build et scans, mais pas de push ni de déploiement
- `develop` : push sur Docker Hub et déploiement en staging (port 8085), puis smoke test et ZAP
- `main` : push sur Docker Hub, puis le pipeline attend une validation manuelle avant de déployer en production (port 8086)

Les images sont taguées avec le numéro du build et le début du hash du commit, par exemple `10-fe520e1`. Comme ça on sait exactement quelle version du code tourne.

Images sur Docker Hub : `diemb/nestshop-api` et `diemb/nestshop-frontend`.

À la fin de chaque build, un message est envoyé sur Discord (succès, échec ou annulé).

Les mots de passe et les tokens (Docker Hub, bases de données, SonarQube, Discord) sont enregistrés dans les credentials de Jenkins. Il n'y en a aucun dans le code.

## Sécurité

| Outil     | Ce qu'il vérifie                                   | Résultat (v1.0.0)        |
|-----------|----------------------------------------------------|--------------------------|
| Gitleaks  | secrets dans l'historique Git                      | aucune fuite             |
| SonarQube | qualité du code, bugs, couverture                  | Quality Gate OK          |
| Trivy fs  | failles dans les dépendances Python et npm         | 0 vulnérabilité          |
| Trivy image | failles dans les images Docker                   | 0 critique               |
| Syft      | liste des composants des images (SBOM CycloneDX)   | fichiers archivés dans Jenkins |
| OWASP ZAP | scan de l'application déployée en staging          | 0 FAIL, 5 WARN, 63 PASS  |
| SOPS      | chiffrement des secrets stockés dans Git           | `secrets/app.enc.yaml`   |

J'ai aussi un hook pre-commit qui lance Gitleaks sur mon poste avant chaque commit (`scripts/hooks/pre-commit`).

Pendant le projet, Trivy a bloqué le pipeline : l'image Nginx 1.30 avait 5 failles critiques. Je suis passée à Nginx 1.31.7 et j'ai mis à jour les paquets Alpine, et le pipeline est repassé au vert.

Les 5 avertissements de ZAP concernent des en-têtes HTTP conseillés (CSP, Permissions-Policy...). Ils pourront être ajoutés dans la configuration Nginx.

## Secrets avec SOPS

Le fichier `secrets/app.enc.yaml` contient les mots de passe des bases de staging et de production, chiffrés avec SOPS et une clé age.
La clé publique est dans `.sops.yaml`. La clé privée reste sur mon poste.

Pour ouvrir le fichier (il faut avoir la clé privée) :

```bash
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
sops edit secrets/app.enc.yaml
```

## Méthode de travail

- Scrum avec Trello : 21 user stories, 4 sprints, une rétrospective à la fin de chaque sprint
- Git Flow : `main` pour la production, `develop` pour l'intégration, des branches `feature/*` et `release/*`
- `main` et `develop` sont protégées, on passe toujours par une Pull Request
- Messages de commit au format Conventional Commits (`feat`, `fix`, `docs`, `chore`)

## Versions

- **v0.1.0** : application conteneurisée (API, frontend, base de données)
- **v0.2.0** : pipeline Jenkins avec tests, Docker Hub, staging et production
- **v1.0.0** : partie sécurité (Gitleaks, SonarQube, Trivy, SBOM, ZAP, SOPS)

## Auteure

Die Mbaye - https://github.com/DieMbaye

Projet final DevNest Academy
Encadrant : Mohamed Lamine MBENGUE
Formateur : Madické DIOP
