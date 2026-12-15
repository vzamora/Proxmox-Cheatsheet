# Nextcloud (Manual Install) — Work in Progress

Nextcloud is a self-hosted cloud storage server, similar to Google Drive or OneDrive.

> **This guide is a work in progress.** It's mostly functioning, but has been inconsistent on the prerequisites. It was written for Debian 11 (PHP 7.4) and Nextcloud 24. Current Nextcloud versions need a newer PHP (Debian 12's PHP 8.2 works; drop the `7.4` from the package names below).

## Create the container

Create a new Debian LXC **without starting it**, then enable **Nesting** in the GUI: select your new container, go to **Options > Features > Edit**, and check **Nesting**.

Now start the container and run the usual updates:

```bash
apt update && apt upgrade -y
```

## Install Apache, MariaDB, and PHP

Install PHP and a bunch of PHP modules. Note: `libxml` must be >= 2.7.0.

```bash
apt install -y apache2 mariadb-server libapache2-mod-php7.4 sudo php
```

```bash
apt install -y php-ctype php-curl php-dom php-iconv php7.4-mbstring php-posix php7.4-zip php-fileinfo php-bz2 php-intl php-ldap php-ftp php-imap php7.4-bcmath php-exif php-apcu php-memcached php-redis zlib1g-dev libgd-dev php-mysql php7.4-gd php7.4-mysql php7.4-curl php7.4-xml php7.4-intl php7.4-gmp php7.4-imagick
```

I think I'm missing `php-libxml` and `php-openssl`, but I'm not sure.

## Set up the database

Start MariaDB and open the database shell:

```bash
/etc/init.d/mariadb start
mariadb -uroot -p
```

(The root password is blank by default on a fresh install; just hit `Enter`.)

Now create the user and database, and grant privileges. Caps matter below. The password being created here is literally `password`: keep the single quotes, but **please** change it to something real.

```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'password';
CREATE DATABASE IF NOT EXISTS nextcloud CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
GRANT ALL PRIVILEGES ON nextcloud.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
quit;
```

## Download Nextcloud

Go to the [Nextcloud download page](https://nextcloud.com/install/#instructions-server) and copy the link for either the `.tar.bz2` or `.zip` archive. I'm using `.tar.bz2`.

Then extract it and copy the new directory to `/var/www/`:

```bash
wget https://download.nextcloud.com/server/releases/nextcloud-24.0.2.tar.bz2
tar -xjvf nextcloud-24.*.tar.bz2
cp -r nextcloud /var/www/
```

(For the `.zip`, use `unzip nextcloud-x.y.z.zip` instead of `tar`.)

## Configure Apache

Now tell Apache about the Nextcloud site. Create the config file:

```bash
nano /etc/apache2/sites-available/nextcloud.conf
```

And paste in the below, then `Ctrl+X`, `Y`, `Enter` to save and exit:

```apache
Alias /nextcloud "/var/www/nextcloud/"

<Directory /var/www/nextcloud/>
  Require all granted
  AllowOverride All
  Options FollowSymLinks MultiViews

  <IfModule mod_dav.c>
    Dav off
  </IfModule>
</Directory>
```

Now some more Apache configuration and cleanup:

```bash
a2ensite nextcloud.conf
a2enmod rewrite
a2enmod headers
a2enmod env
a2enmod dir
a2enmod mime
systemctl reload apache2
chown -R www-data:www-data /var/www
```

## Finish in the browser

Find the IP address of the container (`ip addr show`), then browse to `http://ipaddr/nextcloud` and use the GUI to finish setup, using the database user and password you created above.

> **Note:** You **must** enable **External Storage Support** under **Your apps** if you want Nextcloud to see the bind-mount that I suggest you attach to the LXC.
