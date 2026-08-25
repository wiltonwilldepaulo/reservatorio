# syntax=docker/dockerfile:1.9

ARG PHP_IMAGE=php:8.5.9-fpm-alpine3.24
ARG NODE_IMAGE=node:24-alpine
ARG NGINX_IMAGE=nginx:1.31.4-alpine3.24

# =============================================================================
# 1) base — runtime PHP com as extensões e a configuração definitivas
# =============================================================================
FROM ${PHP_IMAGE} AS base

ADD --chmod=0755 \
    https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions \
    /usr/local/bin/

RUN install-php-extensions \
        pdo_pgsql pgsql redis opcache intl zip bcmath pcntl sockets \
 && rm -f /usr/local/bin/install-php-extensions

# fcgi fornece o cgi-fcgi usado pelo HEALTHCHECK
RUN apk add --no-cache fcgi tzdata

RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" \
 && { \
      echo '[PHP]'; \
      echo 'expose_php = Off'; \
      echo 'memory_limit = 256M'; \
      echo 'max_execution_time = 60'; \
      echo 'upload_max_filesize = 64M'; \
      echo 'post_max_size = 64M'; \
      echo 'date.timezone = America/Porto_Velho'; \
      echo 'display_errors = Off'; \
      echo 'display_startup_errors = Off'; \
      echo 'log_errors = On'; \
      echo 'error_log = /proc/self/fd/2'; \
      echo 'zend.exception_ignore_args = On'; \
      echo 'zend.exception_string_param_max_len = 0'; \
      echo 'session.use_strict_mode = 1'; \
      echo 'session.cookie_httponly = 1'; \
      echo 'session.cookie_secure = 1'; \
      echo 'session.cookie_samesite = Lax'; \
    } > "$PHP_INI_DIR/conf.d/50-reservatorio.ini" \
 && { \
      echo '[opcache]'; \
      echo 'opcache.enable = 1'; \
      echo 'opcache.enable_cli = 0'; \
      echo 'opcache.memory_consumption = 256'; \
      echo 'opcache.interned_strings_buffer = 32'; \
      echo 'opcache.max_accelerated_files = 30000'; \
      echo 'opcache.validate_timestamps = 0'; \
      echo 'opcache.save_comments = 1'; \
      echo 'opcache.jit = tracing'; \
      echo 'opcache.jit_buffer_size = 128M'; \
    } > "$PHP_INI_DIR/conf.d/60-opcache.ini"

# Pool do FPM. clear_env=no é obrigatório para getenv() enxergar as
# variáveis injetadas pelo Compose.
RUN { \
      echo '[www]'; \
      echo 'user = www-data'; \
      echo 'group = www-data'; \
      echo 'listen = 9000'; \
      echo 'listen.backlog = 511'; \
      echo 'clear_env = no'; \
      echo 'pm = dynamic'; \
      echo 'pm.max_children = 20'; \
      echo 'pm.start_servers = 4'; \
      echo 'pm.min_spare_servers = 2'; \
      echo 'pm.max_spare_servers = 6'; \
      echo 'pm.max_requests = 500'; \
      echo 'pm.status_path = /status'; \
      echo 'ping.path = /ping'; \
      echo 'ping.response = pong'; \
      echo 'access.log = /proc/self/fd/2'; \
      echo 'access.format = "%R %{HTTP_HOST}e %m %r%Q%q %s %{mili}d ms %{kilo}M kB"'; \
      echo 'catch_workers_output = yes'; \
      echo 'decorate_workers_output = no'; \
      echo 'request_terminate_timeout = 60s'; \
      echo 'request_slowlog_timeout = 5s'; \
      echo 'slowlog = /proc/self/fd/2'; \
    } > /usr/local/etc/php-fpm.d/zz-reservatorio.conf \
 && rm -f /usr/local/etc/php-fpm.d/www.conf.default

# =============================================================================
# 2) vendor — dependências PHP sem pacotes de desenvolvimento
# =============================================================================
FROM base AS vendor

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
ENV COMPOSER_ALLOW_SUPERUSER=1 COMPOSER_NO_INTERACTION=1 COMPOSER_MEMORY_LIMIT=-1

WORKDIR /app

# Camada separada: só invalida quando o lock muda, não a cada commit.
COPY composer.json composer.lock ./
RUN --mount=type=cache,target=/tmp/composer \
    COMPOSER_CACHE_DIR=/tmp/composer \
    composer install --no-dev --no-scripts --no-autoloader --prefer-dist

COPY . .
RUN composer dump-autoload --no-dev --classmap-authoritative \
 && composer check-platform-reqs \
 && rm -rf tests .git .github docker

# =============================================================================
# 3) assets — build do Vite
# =============================================================================
FROM ${NODE_IMAGE} AS assets

WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

COPY . .
RUN npm run build

# =============================================================================
# 4) php — imagem final do FPM (target padrão)
# =============================================================================
FROM base AS php

ARG UID=1000
ARG GID=1000
RUN apk add --no-cache shadow \
 && usermod -u ${UID} www-data \
 && groupmod -g ${GID} www-data \
 && apk del shadow

WORKDIR /var/www/html

COPY --from=vendor --chown=www-data:www-data /app                 /var/www/html
COPY --from=assets --chown=www-data:www-data /app/public/build     /var/www/html/public/build

# Únicos diretórios graváveis em runtime — o resto da árvore fica read-only.
RUN mkdir -p storage/cache storage/logs storage/sessions \
 && chown -R www-data:www-data storage \
 && chmod -R 0775 storage

USER www-data

HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
    CMD SCRIPT_NAME=/ping SCRIPT_FILENAME=/ping REQUEST_METHOD=GET \
        cgi-fcgi -bind -connect 127.0.0.1:9000 || exit 1

STOPSIGNAL SIGQUIT
EXPOSE 9000
CMD ["php-fpm"]

# =============================================================================
# 5) web — Nginx já com os estáticos dentro (build: target: web)
# =============================================================================
FROM ${NGINX_IMAGE} AS web

COPY docker/nginx/default.conf                    /etc/nginx/conf.d/default.conf
COPY --from=vendor /app/public                    /var/www/html/public
COPY --from=assets /app/public/build              /var/www/html/public/build

RUN nginx -t

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -qO- http://127.0.0.1/healthz >/dev/null || exit 1

EXPOSE 80