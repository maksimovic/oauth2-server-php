ARG PHP_VERSION=8.3
FROM php:${PHP_VERSION}-cli-alpine

ARG PHP_VERSION
ARG MONGODB_VERSION=2.5.10
ARG COUCHBASE_VERSION=4.6.0
# couchbase 4.6 needs PHP 8.2, and no couchbase release compiles on PHP 8.6 yet
ARG COUCHBASE_VERSION_PHP81=4.5.0

RUN apk add --no-cache --virtual .build-deps \
        $PHPIZE_DEPS \
        cmake \
        linux-headers \
        openssl-dev \
        zlib-dev \
        libpq-dev \
        oniguruma-dev \
    && apk add --no-cache \
        git \
        unzip \
        libpq \
        libstdc++ \
    && docker-php-ext-install -j$(nproc) \
        pdo_mysql \
        pdo_pgsql \
    && if ! php -m | grep -q '^mbstring$'; then \
        docker-php-ext-install -j$(nproc) mbstring; \
    fi \
    && if ! command -v pecl > /dev/null; then \
        wget -q -O /tmp/install-pear-nozlib.phar https://pear.php.net/install-pear-nozlib.phar \
        && php /tmp/install-pear-nozlib.phar; \
    fi \
    && case "$PHP_VERSION" in \
        8.1) COUCHBASE_VERSION=$COUCHBASE_VERSION_PHP81 ;; \
        8.6) COUCHBASE_VERSION= ;; \
    esac \
    && pecl install mongodb-$MONGODB_VERSION \
    && docker-php-ext-enable mongodb \
    && if [ -n "$COUCHBASE_VERSION" ]; then \
        pecl install couchbase-$COUCHBASE_VERSION \
        && docker-php-ext-enable couchbase; \
    fi \
    && runDeps="$( \
        scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions \
        | tr ',' '\n' | sort -u \
        | awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' \
    )" \
    && apk add --no-cache $runDeps \
    && apk del .build-deps \
    && rm -rf /tmp/* /var/cache/apk/* \
    && if [ -n "$COUCHBASE_VERSION" ]; then php -m | grep -q couchbase; fi \
    && php -m | grep -q mongodb \
    && php -m | grep -q mbstring

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app
