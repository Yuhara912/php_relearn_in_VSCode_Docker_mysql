FROM php:8.4-apache-bookworm

# 変更メモ:
# 以前は docker-php-ext-install と同じ RUN ブロック内に
# `git clone https://github.com . && \` があったが削除済み。
# 現在は git 導入と PHP 拡張インストールを分離している。
RUN docker-php-ext-install \
    pdo_mysql \
    mysqli

RUN sed -i 's|http://deb.debian.org|https://deb.debian.org|g' /etc/apt/sources.list.d/debian.sources \
    && apt-get update \
    && apt-get install -y --no-install-recommends git openssh-client \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html

COPY ./src/ /var/www/html/