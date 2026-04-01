# VitalSync – Suivi médical et sportif

Application de suivi médical et sportif conteneurisée avec une chaîne CI/CD complète.

## Architecture

```mermaid
graph TD
    User["👤 Utilisateur"] -->|HTTP :80| FE["Frontend\nNginx :80"]
    FE -->|proxy_pass /api/*| BE["Backend\nNode.js :3000"]
    BE -->|PostgreSQL| DB["Database\nPostgreSQL :5432"]

    subgraph "Docker Network: vitalsync-net"
        FE
        BE
        DB
    end

    subgraph "CI/CD – GitHub Actions"
        GH["Push develop / PR main"]
        GH --> L["1. Lint & Tests (ESLint + Jest)"]
        L --> B["2. Build & Push Docker (GHCR)"]
        B --> D["3. Deploy Staging + Health Check"]
    end
```

## Prérequis

| Outil | Version minimale |
|-------|-----------------|
| Docker | 24.x |
| Docker Compose | v2.x |
| Git | 2.x |
| Node.js (dev local) | 20.x |

## Lancer l'application en local

```bash
# 1. Cloner le dépôt
git clone https://github.com/votre-user/vitalsync.git
cd vitalsync

# 2. Créer le fichier .env à partir du template
cp .env.example .env
# Éditer .env avec vos valeurs

# 3. Lancer les 3 services
docker compose up -d

# 4. Vérifier que tout tourne
docker ps

# 5. Tester le backend
curl http://localhost:3000/health
# {"status":"ok","timestamp":"..."}

# 6. Accéder au frontend
open http://localhost:80
```

## Structure du projet

```
vitalsync/
├── backend/
│   ├── server.js           # API Node.js/Express
│   ├── package.json
│   ├── Dockerfile          # Multi-stage build
│   ├── .dockerignore
│   ├── .eslintrc.json
│   └── test/
│       └── health.test.js
├── frontend/
│   ├── index.html
│   ├── nginx.conf          # Proxy /api/* → backend
│   └── Dockerfile
├── k8s/
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── ingress.yaml
│   └── secret.yaml
├── .github/
│   └── workflows/
│       └── ci-cd.yml       # Pipeline GitHub Actions
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Pipeline CI/CD

La pipeline GitHub Actions se déclenche sur :
- **push sur `develop`** : intégration continue à chaque commit
- **Pull Request vers `main`** : validation obligatoire avant merge

### Étapes

| Étape | Description |
|-------|-------------|
| **Lint & Tests** | ESLint + Jest sur le backend |
| **Build & Push** | Images Docker taguées par SHA du commit, poussées sur GHCR |
| **Deploy Staging** | docker-compose up + health check sur `/health` |

## Choix techniques

- **Node.js 20 Alpine** : image légère (~50 MB), moins de surface d'attaque
- **Multi-stage build** : sépare build/test de la production → image finale sans devDependencies
- **Réseau bridge dédié** : isolation réseau + DNS interne Docker (services se parlent par nom)
- **Volume PostgreSQL** : persistance des données entre redémarrages
- **GHCR** : registry natif GitHub, gratuit pour les projets publics, auth via GITHUB_TOKEN automatique
- **SHA comme tag Docker** : immutable, traçable, permet rollback précis contrairement à `latest`
- **Kubernetes Ingress** : point d'entrée unique, SSL offloading, plus économique que LoadBalancer par service

## Variables d'environnement

Voir `.env.example` pour la liste complète. Le fichier `.env` ne doit jamais être commité.
