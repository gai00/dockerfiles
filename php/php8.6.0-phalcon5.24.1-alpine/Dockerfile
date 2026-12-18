FROM php:8.6.0-fpm-alpine

# 1. 安裝系統工具
RUN apk add --no-cache \
    git \
    ffmpeg \
    curl \
    bash

# 2. 下載擴充套件安裝工具
ADD --chmod=0755 https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/

# 3. 安裝 Phalcon 5.24.1 與專案所需擴充套件 (imagick、memcached 見下一步)
RUN install-php-extensions \
    phalcon-5.24.1 \
    opcache \
    mbstring \
    mongodb \
    mysqli \
    pdo_mysql \
    gd \
    exif \
    zip \
    gmp \
    bcmath \
    solr \
    @composer

# 4. 以 PIE 安裝 memcached、imagick (dev-master)；PHP 8.6 已不支援 PECL
RUN apk add --no-cache libmemcached-libs cyrus-sasl zlib libssl3 imagemagick-libs \
    && apk add --no-cache --virtual .pie-build-deps \
        $PHPIZE_DEPS \
        pkgconf \
        libmemcached-dev \
        imagemagick-dev \
        cyrus-sasl-dev \
        zlib-dev \
        openssl-dev \
        unzip
RUN --mount=type=bind,from=ghcr.io/php/pie:bin,source=/pie,target=/usr/local/bin/pie \
    pie install php-memcached/php-memcached:dev-master \
    && pie install imagick/imagick:dev-master \
    && apk del .pie-build-deps

# 5. 驗證擴充套件皆正常載入
RUN php -v && php -m | grep -E "phalcon|mbstring|mongodb|imagick|solr|memcached|mysqli"
