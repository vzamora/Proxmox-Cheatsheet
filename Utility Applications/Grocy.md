# Grocy

Grocy is a self-hosted ERP system built around grocery and household management.

## Install

Create a clean Debian LXC, then install nginx, PHP, and SQLite, and download Grocy into the web root:

```bash
apt update && apt full-upgrade -y && apt install -y nginx sqlite3 php-fpm php-sqlite3 php-gd php-intl unzip
wget https://releases.grocy.info/latest
unzip latest -d /var/www/html
```

> **Note:** You might have to `mkdir -p /var/www/html/data` first.

Give the web server the files, and create the config file:

```bash
chown -R www-data:www-data /var/www
cp /var/www/html/config-dist.php /var/www/html/data/config.php
```

## Configure nginx

Find the PHP-FPM socket name, because it includes your PHP version:

```bash
ls /var/run/php/
```

You'll see something like `php7.4-fpm.sock` (Debian 11) or `php8.2-fpm.sock` (Debian 12). Use that name below.

Edit the default nginx site:

```bash
nano /etc/nginx/sites-available/default
```

Delete everything in it and paste in the following, then `Ctrl+X`, `Y`, `Enter` to save:

```nginx
server {
	listen 80 default_server;
	root /var/www/html/public;
	index index.html index.htm index.nginx-debian.html index.php;
	server_name _;
	location / {
		try_files $uri /index.php;
	}
	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
	}
}
```

Then check the config and reload nginx:

```bash
nginx -t && systemctl reload nginx
```

Now you can access the WebUI at `http://ipaddr` (the default login is `admin` / `admin`).
