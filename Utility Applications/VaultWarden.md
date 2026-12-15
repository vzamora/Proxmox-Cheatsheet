# Vaultwarden

Vaultwarden is a lightweight, self-hosted server for the Bitwarden password manager apps.

This guide mostly follows [heinoldenhuis's guide](https://gist.github.com/heinoldenhuis/f8164f73e5bff048e76fb4fff2e824e1).

> **Notes:**
> - Building needs **at least 2 GB of RAM**, or the build will fail. You can reduce the LXC's memory after the build.
> - This was written for Debian 11. On Debian 12+, `libssl1.1` doesn't exist; just leave it out of the `apt install` line.
> - The `bitwarden/web` repo used for the web vault below has since been archived. An easier option today is to download a prebuilt web vault from the [bw_web_builds releases](https://github.com/dani-garcia/bw_web_builds/releases) and extract it to `/var/lib/vaultwarden/web-vault` instead of building it.

## Install the build tools

On a new Debian LXC, update and install the required packages:

```bash
apt update && apt upgrade -y && apt install -y sudo git nano curl wget htop pkg-config openssl libssl1.1 libssl-dev
apt install -y build-essential
```

Now install Rust:

```bash
curl https://sh.rustup.rs -sSf | sh
```

I suggest selecting option 1 here and just installing as suggested. Then add Rust to your `PATH`:

```bash
echo 'export PATH=~/.cargo/bin:$PATH' >> ~/.bashrc
export PATH=~/.cargo/bin:$PATH
which rustc
```

Now install Node.js:

```bash
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs
npm -g install npm@7
which npm
npm i npm@latest -g
```

## Build Vaultwarden

```bash
git clone https://github.com/dani-garcia/vaultwarden && pushd vaultwarden
cargo clean && cargo build --features sqlite --release
file target/release/vaultwarden
```

## Build the web vault

```bash
pushd target/release/
git clone --recurse-submodules https://github.com/bitwarden/web.git web-vault.git && cd web-vault.git
```

Now apply the patches and build:

```bash
git checkout v2.28.0
git submodule update --init --recursive
wget https://raw.githubusercontent.com/dani-garcia/bw_web_builds/master/patches/v2.28.0.patch
git apply v2.28.0.patch
npm ci && npm audit fix || true && npm run dist:oss:selfhost
```

NEARLY THERE! Now copy the `build/` directory to Vaultwarden's `release/` directory as `web-vault`:

```bash
cp -a build ../web-vault
```

Optionally, test-run it (`Ctrl+C` to stop it). Anything you create during this test run stays in this folder and won't carry over to the service below.

```bash
cd ..
mkdir data
./vaultwarden
```

## Run Vaultwarden as a service

The service below runs Vaultwarden as its own `vaultwarden` user, from `/usr/bin/vaultwarden`, with its data in `/var/lib/vaultwarden`. Set that up first. From the `target/release` directory:

```bash
adduser --system --group --home /var/lib/vaultwarden vaultwarden
cp vaultwarden /usr/bin/vaultwarden
cp -a web-vault /var/lib/vaultwarden/
chown -R vaultwarden:vaultwarden /var/lib/vaultwarden
touch /etc/vaultwarden.env
```

`/etc/vaultwarden.env` holds your settings; an empty file uses the defaults (port `8000`, data in `/var/lib/vaultwarden/data`). See the [`.env.template`](https://github.com/dani-garcia/vaultwarden/blob/main/.env.template) for the available options.

Now create the service file:

```bash
nano /etc/systemd/system/vaultwarden.service
```

And paste in the below:

```ini
[Unit]
Description=Bitwarden Server (Powered by Vaultwarden)
Documentation=https://github.com/dani-garcia/vaultwarden
# If you use a database like mariadb, mysql or postgresql,
# you have to add them like the following and uncomment them
# by removing the `# ` before it. This makes sure that your
# database server is started before vaultwarden ("After") and has
# started successfully before starting vaultwarden ("Requires").

# Only sqlite
After=network.target

# MariaDB
# After=network.target mariadb.service
# Requires=mariadb.service

# Mysql
# After=network.target mysqld.service
# Requires=mysqld.service

# PostgreSQL
# After=network.target postgresql.service
# Requires=postgresql.service

[Service]
# The user/group vaultwarden is run under. The working directory (see below) should allow write and read access to this user/group
User=vaultwarden
Group=vaultwarden

# The location of the .env file for configuration
EnvironmentFile=/etc/vaultwarden.env

# The location of the compiled binary
ExecStart=/usr/bin/vaultwarden

# Set reasonable connection and process limits
LimitNOFILE=1048576
LimitNPROC=64

# Isolate vaultwarden from the rest of the system
PrivateTmp=true
PrivateDevices=true
ProtectHome=true
ProtectSystem=strict

# Only allow writes to the following directory and set it to the working directory (user and password data are stored here)
WorkingDirectory=/var/lib/vaultwarden
ReadWriteDirectories=/var/lib/vaultwarden

# Allow vaultwarden to bind ports in the range of 0-1024
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

Then reload systemd, enable and start the service, and check the status:

```bash
systemctl daemon-reload && systemctl enable --now vaultwarden.service
systemctl status vaultwarden.service
```

Vaultwarden is now at `http://ipaddr:8000`.

> **Note:** Browsers only allow the Bitwarden web vault over HTTPS (except on `localhost`), so put it behind [Caddy](<../Network Applications/Caddy.md>) to actually use it.
