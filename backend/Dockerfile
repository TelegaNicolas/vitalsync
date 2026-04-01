# ============================================================
# Multi-stage build : pourquoi ?
# - Stage 1 (builder) : installe TOUTES les dépendances (dev incluses)
#   et exécute les tests. Cette couche lourde n'ira jamais en production.
# - Stage 2 (production) : repart d'une image alpine vierge et ne copie
#   que le code + les dépendances de production. Résultat : image ~5x plus
#   légère, surface d'attaque réduite (pas de devDependencies, pas de cache npm).
# ============================================================

# ---- Stage 1 : build & test ----
FROM node:20-alpine AS builder

# node:20-alpine choisi pour sa légèreté (~50 MB vs ~350 MB pour node:20)
# et sa base Alpine Linux (moins de paquets = moins de vulnérabilités)
WORKDIR /app

# Copier package.json séparément pour profiter du cache Docker :
# si le code change mais pas les dépendances, npm install est sauté
COPY package*.json ./
RUN npm ci

# Copier le reste du code
COPY . .

# Exécuter les tests – si les tests échouent, le build échoue
RUN npm test

# ---- Stage 2 : production ----
FROM node:20-alpine AS production

WORKDIR /app

COPY package*.json ./
# --omit=dev : n'installe PAS les devDependencies (jest, supertest, eslint...)
RUN npm ci --omit=dev

# Copier uniquement le code source depuis le stage builder
COPY --from=builder /app/server.js ./

# Utilisateur non-root pour la sécurité
USER node

EXPOSE 3000
CMD ["node", "server.js"]
