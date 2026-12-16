# construccion
FROM node:22-slim AS construccion
WORKDIR /web
COPY package*.json .
RUN npm ci
COPY . .
RUN npm run build

# ejecución
FROM nginx:1.30
ARG VERSION=1.0.0
LABEL org.opencontainers.image.title="mi-web" \
org.opencontainers.image.description="Una web conectada a API con Vite y NGINX" \
org.opencontainers.image.version="${VERSION}" \
org.opencontainers.image.url="davidalmunia/mi-web" 
COPY nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=construccion /web/dist/ /usr/share/nginx/html
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 CMD curl -f http://localhost/ || exit 1