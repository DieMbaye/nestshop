# ============ Étape 1 : build (compiler Angular) ============
FROM node:24-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npx ng build --configuration production

# ============ Étape 2 : runtime (Nginx sert la page) ============
# Nginx 1.31.7 (mainline) : corrige 4 failles critiques de Nginx 1.30.6 détectées par Trivy
FROM nginxinc/nginx-unprivileged:1.31.7-alpine AS runtime

# Mise à jour des paquets du système (corrige notamment la faille critique de brotli)
USER root
RUN apk upgrade --no-cache
USER 101

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/nginx-health || exit 1
