# Heimdall

Heimdall is a dashboard for your self-hosted apps.

> **This guide is missing a step:** nothing here tells a web server to serve Heimdall permanently. `php artisan serve` is a development server that stops when you close the terminal. See the note at the end of the install section.

## Install

Create a new LXC (I used Ubuntu, but Debian should work).

Go to the [Heimdall releases page](https://github.com/linuxserver/Heimdall/releases), find the link to the latest `.tar.gz`, and use it in place of the link below. If you don't, you'll probably just have to update right after installing.

```bash
apt update && apt upgrade -y && apt install -y php php-sqlite3 php-zip
wget https://github.com/linuxserver/Heimdall/archive/refs/tags/2.4.12.tar.gz
tar xvzf 2.*.tar.gz
cd Heimdall*/
php artisan serve --host 0.0.0.0
```

`--host 0.0.0.0` makes the server reachable from other machines; without it, `php artisan serve` only listens on `127.0.0.1`. It serves on port 8000 by default, so Heimdall will be at `http://ipaddr:8000` (find the IP with `ip addr show`).

### If you get an error in ArrayInput.php

If you get an error mentioning `ArrayInput.php` line 135, edit that file and comment out two lines:

```bash
nano ./vendor/symfony/console/Input/ArrayInput.php
```

Use `Ctrl+_` to "Jump To Line" and enter `135`. Comment out these two lines by adding `//` in front of them:

```php
//} elseif ('-' === $key[0]) {
//	$this->addShortOption(substr($key, 1), $value);
```

Save and exit, then run the server again (I had to run it twice for it to take):

```bash
php artisan serve --host 0.0.0.0
```

### The missing step

To run Heimdall permanently, it should be served by a real web server (nginx or Apache with PHP-FPM) with its document root pointing at Heimdall's `public/` directory, similar to the nginx setup in the [Grocy guide](Grocy.md). I haven't written that part up yet.

## Adding apps

Download the "App Requests" archive (Enhanced or Foundation) from <https://apps.heimdall.site/request>, extract it, and use WinSCP (or similar) to connect to the Heimdall container.

Upload the extracted files to `SupportedApps/` inside your Heimdall directory (e.g. `/opt/heimdall/app/SupportedApps/`, or wherever you extracted Heimdall). Then, from the Heimdall directory, register the apps:

```bash
php artisan register:app all
```

or, for a single app:

```bash
php artisan register:app APPNAME
```

Then, when adding a new shortcut in Heimdall, click the **Update App List** button before adding the new app, and you should be able to find it.
