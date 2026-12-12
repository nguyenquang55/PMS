# Build stage
FROM --platform=$BUILDPLATFORM node:20-alpine AS build

WORKDIR /app

# Client ID Google OAuth của nhóm (giá trị công khai) - giống mặc định app.google.clientId của backend
ARG VITE_GOOGLE_CLIENT_ID=337423940351-r77410qsu9b5mf8m8ldsie3cprn8ks6b.apps.googleusercontent.com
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
