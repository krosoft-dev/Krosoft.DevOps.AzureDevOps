ARG NGINX_VERSION
FROM nginx:${NGINX_VERSION}

ARG APP_BASE_PATH=/

RUN apk add --no-cache wget tzdata

COPY dist/ /usr/share/nginx/html
COPY nginx.conf.template /tmp/nginx.conf.template
RUN envsubst '$APP_BASE_PATH' < /tmp/nginx.conf.template > /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --start-interval=2s \
  CMD wget -qO- http://127.0.0.1/health || exit 1
