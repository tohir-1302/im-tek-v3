FROM yiisoftware/yii2-php:8.3-apache

RUN apt-get update && apt-get install -y \
    libpq-dev libicu-dev libzip-dev libpng-dev libjpeg-dev libfreetype6-dev \
    && docker-php-ext-install intl pdo_pgsql zip gd opcache

RUN sed -i -e 's|/app/web|/app/frontend/web|g' /etc/apache2/sites-available/000-default.conf
