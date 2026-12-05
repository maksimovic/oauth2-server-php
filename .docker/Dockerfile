ARG PHP_VERSION=8.3
FROM php:${PHP_VERSION}-cli-alpine

ARG PHP_VERSION
ARG MONGODB_VERSION=2.5.10
ARG REDIS_VERSION=6.3.0
ARG COUCHBASE_VERSION=4.6.0
# couchbase 4.6 needs PHP 8.2
ARG COUCHBASE_VERSION_PHP81=4.5.0

RUN apk add --no-cache --virtual .build-deps \
        $PHPIZE_DEPS \
        cmake \
        linux-headers \
        openssl-dev \
        zlib-dev \
        libpq-dev \
    && apk add --no-cache \
        git \
        unzip \
        libpq \
        libstdc++ \
    && docker-php-ext-install -j$(nproc) \
        pdo_mysql \
        pdo_pgsql \
    && if ! command -v pecl > /dev/null; then \
        wget -q -O /tmp/install-pear-nozlib.phar https://pear.php.net/install-pear-nozlib.phar \
        && php /tmp/install-pear-nozlib.phar; \
    fi \
    && if [ "$PHP_VERSION" = "8.1" ]; then COUCHBASE_VERSION=$COUCHBASE_VERSION_PHP81; fi \
    && pecl install mongodb-$MONGODB_VERSION redis-$REDIS_VERSION couchbase-$COUCHBASE_VERSION \
    && docker-php-ext-enable mongodb redis couchbase \
    && runDeps="$( \
        scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions \
        | tr ',' '\n' | sort -u \
        | awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' \
    )" \
    && apk add --no-cache $runDeps \
    && apk del .build-deps \
    && rm -rf /tmp/* /var/cache/apk/* \
    && php -m | grep -q couchbase \
    && php -m | grep -q mongodb

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app
