# Build stage
FROM --platform=$BUILDPLATFORM node:20-alpine AS build

WORKDIR /app

# Google OAuth Client ID (public OAuth 2.0 Web Client ID) - khớp mặc định app.google.clientId của backend
ARG VITE_GOOGLE_CLIENT_ID=119886084814-6eqjf3tlt829naldgh0af1guapq7jh9j.apps.googleusercontent.com
ENV VITE_GOOGLE_CLIENT_ID=${VITE_GOOGLE_CLIENT_ID} \
    VITE_API_BASE_URL=/api

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage (non-root UID 101, supports /etc/nginx/templates/*.template envsubst)
FROM nginxinc/nginx-unprivileged:alpine
USER root
RUN apk upgrade --no-cache
USER 101
ARG REVISION=dev
LABEL org.opencontainers.image.title="pms-frontend" \
      org.opencontainers.image.revision="${REVISION}"

ENV APP_REVISION=${REVISION} \
    BACKEND_UPSTREAM=http://pms-backend.pms-backend-staging.svc.cluster.local:8080 \
    NGINX_RESOLVER=kube-dns.kube-system.svc.cluster.local

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/templates/default.conf.template

EXPOSE 8080
