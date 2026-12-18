FROM dunglas/frankenphp:1.14.2-php8.6.1-alpine

WORKDIR /var/www/html

# 1. 安裝系統工具
RUN apk add --no-cache \
    git \
    ffmpeg \
    curl \
    bash

# 2. 統一使用 install-php-extensions 安裝所有擴充套件（imagick、memcached 因 PHP 8.6 PECL 編譯失敗，改由下一步用 PIE 安裝）
RUN install-php-extensions \
    mbstring \
    mysqli \
    pdo_mysql \
    gd \
    exif \
    zip \
    gmp \
    bcmath \
    @composer

# 3. 以 PIE 安裝 phalcon、mongodb、solr、memcached、imagick；PHP 8.6.1 的官方映像檔已移除 pecl
RUN apk add --no-cache libmemcached-libs cyrus-sasl zlib libssl3 imagemagick-libs \
        libcurl libxml2 icu-libs zstd-libs snappy \
    && apk add --no-cache --virtual .pie-build-deps \
        $PHPIZE_DEPS \
        pkgconf \
        libmemcached-dev \
        imagemagick-dev \
        cyrus-sasl-dev \
        zlib-dev \
        openssl-dev \
        curl-dev \
        libxml2-dev \
        icu-dev \
        zstd-dev \
        snappy-dev \
        unzip
RUN --mount=type=bind,from=ghcr.io/php/pie:bin,source=/pie,target=/usr/local/bin/pie \
    pie install phalcon/cphalcon:5.24.1 \
    && pie install mongodb/mongodb-extension \
    && pie install pecl/solr \
    && pie install php-memcached/php-memcached:dev-master \
    && pie install imagick/imagick:dev-master \
    && apk del .pie-build-deps

# 4. 預設 Mercure JWT 金鑰環境變數
ENV MERCURE_PUBLISHER_JWT_KEY="!ChangeThisMercureHubJWTSecretKey!" \
    MERCURE_SUBSCRIBER_JWT_KEY="!ChangeThisMercureHubJWTSecretKey!"

# 5. 複製 Caddyfile
COPY Caddyfile /etc/caddy/Caddyfile

# 6. 驗證擴充套件皆正常載入（順便檢查 mbstring）
RUN php -v && php -m | grep -E "phalcon|mbstring|mongodb|imagick|solr|memcached"

# 7. 預設啟動 FrankenPHP
CMD ["frankenphp", "run", "--config", "/etc/caddy/Caddyfile"]
