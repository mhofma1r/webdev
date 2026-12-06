FROM php:8.5-apache

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        bash ca-certificates curl git gnupg jq libcurl4-openssl-dev libxml2-dev libzip-dev \
        nano net-tools openssh-client ripgrep sqlite3 unzip \
    && rm -rf /var/lib/apt/lists/*

# Install PHP extensions
ADD https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/
RUN chmod +x /usr/local/bin/install-php-extensions && sync
RUN install-php-extensions pdo pdo_mysql curl zip bcmath calendar dom mbstring xml pdo_sqlite intl

# XDEBUG
RUN pecl install xdebug && docker-php-ext-enable xdebug
RUN touch "/var/log/apache2/xdebug.log"

RUN echo "ServerName localhost" >> /etc/apache2/apache2.conf
RUN a2enmod rewrite

RUN groupadd -r --gid 1000 webuser \
    && useradd -r --uid 1000 --gid webuser --create-home --home-dir /home/webuser webuser

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
COPY .conf/apache2.conf "/etc/apache2/sites-available/000-default.conf"
COPY .conf/envvars "/etc/apache2/"
COPY .conf/php/8.3/mods-available/xdebug.ini "/usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini"
COPY --chmod=0644 .conf/chow-agent.gitconfig /etc/chow-agent.gitconfig
COPY --chmod=0644 .conf/chow-ssh.conf /etc/ssh/ssh_config.d/60-chow-ssh.conf
COPY --chmod=0644 .conf/chow-known-hosts /etc/ssh/chow-known-hosts
RUN mv "/usr/local/etc/php/php.ini-development" "/usr/local/etc/php/php.ini"

# Install Node.js
RUN curl --fail --silent --show-error --location https://deb.nodesource.com/setup_24.x -o /tmp/nodesource-setup.sh \
    && bash /tmp/nodesource-setup.sh \
    && apt-get install -y --no-install-recommends nodejs \
    && test "$(node --version | cut -d. -f1)" = v24 \
    && rm -f /tmp/nodesource-setup.sh \
    && rm -rf /var/lib/apt/lists/*

COPY --chmod=0755 agent /usr/local/bin/agent
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/playwright-browsers
RUN npm install --global @openai/codex playwright \
    && playwright install --with-deps chromium \
    && rm -rf /var/lib/apt/lists/*

CMD ["apache2-foreground"]
USER 1000:1000
