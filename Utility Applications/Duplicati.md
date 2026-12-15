# Duplicati

Duplicati is an encrypted backup tool that can back up to lots of destinations, including Google Drive.

> **Note:** This guide was written for Duplicati 2.0.x, which runs on Mono. Duplicati 2.1 and newer ship as self-contained .NET packages and **don't need Mono**: if you're installing a current release, skip the Mono section and download the current `.deb` from [duplicati.com/download](https://duplicati.com/download).

## Install Mono

In a new Debian CT, run the initial update/upgrade/cleanup:

```bash
apt update && apt upgrade -y && apt autoremove -y
```

Install some requirements and add the key that allows Mono to install:

```bash
apt install -y apt-transport-https dirmngr gnupg ca-certificates
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
```

Enable the Mono repo, update, and install Mono:

```bash
echo "deb https://download.mono-project.com/repo/debian stable-buster main" | tee /etc/apt/sources.list.d/mono-official-stable.list
apt update
apt install -y mono-complete
```

(`mono-devel` also works, instead of `mono-complete`.)

Check that it's working:

```bash
mono --version
```

## Install Duplicati

Download Duplicati (update the version number as needed):

```bash
wget https://updates.duplicati.com/beta/duplicati_2.0.6.3-1_all.deb
```

Run the installer:

```bash
apt install -y ./duplicati_2.*.deb
```

## Run Duplicati as a service

Create the service file:

```bash
nano /etc/systemd/system/duplicati.service
```

Paste in the below:

```ini
[Unit]
Description=Duplicati web-server
After=network.target

[Service]
Nice=19
IOSchedulingClass=idle
EnvironmentFile=-/etc/default/duplicati
ExecStart=/usr/bin/duplicati-server $DAEMON_OPTS
Restart=always

[Install]
WantedBy=multi-user.target
```

Edit `/etc/default/duplicati` to set the `DAEMON_OPTS` options to your liking:

```bash
nano /etc/default/duplicati
```

Paste in the below:

```bash
# Defaults for duplicati initscript
# sourced by /etc/init.d/duplicati
# installed at /etc/default/duplicati by the maintainer scripts

#
# This is a POSIX shell fragment
#

# Additional options that are passed to the Daemon.
DAEMON_OPTS="--webservice-interface=any --webservice-port=8200 --portable-mode"
```

Now reload systemd, then enable, start, and check on the Duplicati service:

```bash
systemctl daemon-reload
systemctl enable duplicati.service
systemctl start duplicati.service
systemctl status duplicati.service
```

Now you can access the Duplicati WebUI at `http://ipaddr:8200/ngax/index.html#/`
