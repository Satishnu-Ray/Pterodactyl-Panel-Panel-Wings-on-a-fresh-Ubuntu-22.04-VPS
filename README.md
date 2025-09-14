# 🖥️ Pterodactyl Panel Installation Guide (Ubuntu 22.04)

[![Pterodactyl Panel](https://img.shields.io/badge/Pterodactyl-Panel-blue?logo=laravel&logoColor=white)](https://github.com/pterodactyl/panel)
[![Wings](https://img.shields.io/badge/Pterodactyl-Wings-green?logo=docker&logoColor=white)](https://github.com/pterodactyl/wings)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS-orange?logo=ubuntu&logoColor=white)
[![License](https://img.shields.io/github/license/pterodactyl/panel)](https://github.com/pterodactyl/panel/blob/develop/LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen)](#)

> Step-by-step commands to install the [Pterodactyl Panel](https://github.com/pterodactyl/panel) and [Wings](https://github.com/pterodactyl/wings) on a fresh VPS.  
> This guide follows the official documentation.

---

## 📑 Table of Contents

- [⚡ Requirements](#-requirements)
- [📦 Step 1 — Update & install base tools](#-step-1--update--install-base-tools)
- [🐘 Step 2 — Install PHP, MariaDB, Nginx, Redis](#-step-2--install-php-mariadb-nginx-redis)
- [🎼 Step 3 — Install Composer](#-step-3--install-composer)
- [📁 Step 4 — Download Panel from GitHub](#-step-4--download-panel-from-github)
- [🗃️ Step 5 — Create database and user](#️-step-5--create-database-and-user)
- [⚙️ Step 6 — Install dependencies & configure environment](#️-step-6--install-dependencies--configure-environment)
- [⚡ Step 7 — Environment setup (interactive)](#-step-7--environment-setup-interactive)
- [📊 Step 8 — Database migration & admin user](#-step-8--database-migration--admin-user)
- [🔒 Step 9 — Permissions](#-step-9--permissions)
- [⏰ Step 10 — Cron + Queue worker](#-step-10--cron--queue-worker)
- [🌐 Step 11 — Nginx setup](#-step-11--nginx-setup)
- [🐳 Step 12 — Install Wings (Daemon)](#-step-12--install-wings-daemon)
- [⚙️ Step 13 — Connect Node](#️-step-13--connect-node)
- [✅ Done!](#-done)
- [📚 References](#-references)

---

## ⚡ Requirements

- Ubuntu 22.04 LTS (64-bit)
- Root or sudo access
- Domain name pointed to your VPS (recommended)
- Virtualization that supports Docker (KVM preferred)

Check virtualization support:
```bash
systemd-detect-virt
uname -r
```

# 📦 Step 1 — Update & install base tools
```
sudo apt update && sudo apt -y upgrade
sudo apt -y install software-properties-common curl apt-transport-https ca-certificates gnupg lsb-release unzip git tar
```
# PHP repo
```
LC_ALL=C.UTF-8 sudo add-apt-repository -y ppa:ondrej/php
```
# Redis repo
```
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt update
```


# 🐘 Step 2 — Install PHP, MariaDB, Nginx, Redis
```
sudo apt -y install \
  php8.3 php8.3-common php8.3-cli php8.3-gd php8.3-mysql php8.3-mbstring \
  php8.3-bcmath php8.3-xml php8.3-fpm php8.3-curl php8.3-zip

sudo apt -y install mariadb-server nginx redis-server
```

# 🎼 Step 3 — Install Composer
```
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
composer --version
```

# 📁 Step 4 — Download Panel from GitHub
```
sudo mkdir -p /var/www/pterodactyl
```
```
cd /var/www/pterodactyl
```
```
curl -Lo panel.tar.gz https://github.com/pterodactyl/panel/releases/latest/download/panel.tar.gz
tar -xzvf panel.tar.gz
```
```
sudo chmod -R 755 storage/* bootstrap/cache/
```


# 🗃️ Step 5 — Create database and user
```
sudo mariadb
```
# inside MariaDB
```
CREATE USER 'pterodactyl'@'127.0.0.1' IDENTIFIED BY 'yourPassword';
CREATE DATABASE panel;
GRANT ALL PRIVILEGES ON panel.* TO 'pterodactyl'@'127.0.0.1' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

# ⚙️ Step 6 — Install dependencies & configure environment
```
cd /var/www/pterodactyl
cp .env.example .env
COMPOSER_ALLOW_SUPERUSER=1 composer install --no-dev --optimize-autoloader
php artisan key:generate --force
```


# ⚡ Step 7 — Environment setup (interactive)
```
php artisan p:environment:setup
php artisan p:environment:database
php artisan p:environment:mail
```

# 📊 Step 8 — Database migration & admin user
```
php artisan migrate --seed --force
php artisan p:user:make
```

# 🔒 Step 9 — Permissions
```
sudo chown -R www-data:www-data /var/www/pterodactyl/*
```


# ⏰ Step 10 — Cron + Queue worker

# cron job
```
(sudo crontab -l 2>/dev/null; echo "* * * * * php /var/www/pterodactyl/artisan schedule:run >> /dev/null 2>&1") | sudo crontab -
```
# queue worker
```
sudo tee /etc/systemd/system/pteroq.service > /dev/null <<'EOF'
[Unit]
Description=Pterodactyl Queue Worker
After=redis-server.service

[Service]
User=www-data
Group=www-data
Restart=always
ExecStart=/usr/bin/php /var/www/pterodactyl/artisan queue:work --queue=high,standard,low --sleep=3 --tries=3
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF
```
```
sudo systemctl daemon-reload
sudo systemctl enable --now pteroq.service
```
# 🌐 Step 11 — Nginx setup
```
Create /etc/nginx/sites-available/pterodactyl.conf

Point it to /var/www/pterodactyl/public

Enable SSL using Let's Encrypt
```


# 🐳 Step 12 — Install Wings (Daemon)

# Install Docker
```
curl -sSL https://get.docker.com/ | CHANNEL=stable bash
sudo systemctl enable --now docker
```
# Install Wings
```
sudo mkdir -p /etc/pterodactyl
sudo curl -L -o /usr/local/bin/wings "https://github.com/pterodactyl/wings/releases/latest/download/wings_linux_amd64"
sudo chmod u+x /usr/local/bin/wings
```

# Test run:
```
sudo wings --debug
```

# Systemd service:
```
sudo tee /etc/systemd/system/wings.service > /dev/null <<'EOF'
[Unit]
Description=Pterodactyl Wings Daemon
After=docker.service
Requires=docker.service

[Service]
User=root
WorkingDirectory=/etc/pterodactyl
ExecStart=/usr/local/bin/wings
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF
```
```
sudo systemctl daemon-reload
sudo systemctl enable --now wings
```
# ⚙️ Step 13 — Connect Node

##Go to Panel → Admin → Nodes → Create Node

Copy the auto-deploy command or config.yml

Place config.yml inside ```/etc/pterodactyl/``` on your daemon server

✅ Done!

You now have:

Panel running at https://your.domain.tld

Wings daemon running on the same VPS
