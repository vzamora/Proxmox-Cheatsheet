# Radarr

Radarr tracks upcoming/wanted movies and downloads them automatically with qBittorrent.

## Install

In a new Debian LXC, update and install the prerequisites (`sqlite3` is required by Radarr):

```bash
apt update && apt upgrade -y && apt autoremove -y && apt install -y curl mediainfo sqlite3
```

Download the latest release:

```bash
wget --content-disposition 'http://radarr.servarr.com/v1/update/master/updatefile?os=linux&runtime=netcore&arch=x64'
```

Extract the tarball:

```bash
tar -xvzf Radarr*.linux*.tar.gz
```

Move the files to `/opt`, create a `radarr` user, and give it the files:

```bash
mv Radarr /opt
adduser radarr
chown radarr:radarr -R /opt/Radarr
```

## Run Radarr as a service

Create a new service file:

```bash
nano /etc/systemd/system/radarr.service
```

Then add the following to the blank file:

```ini
[Unit]
Description=Radarr Daemon
After=syslog.target network.target

[Service]
Type=simple
ExecStart=/opt/Radarr/Radarr -nobrowser -data=/var/lib/radarr/
TimeoutStopSec=20
KillMode=process
Restart=always

[Install]
WantedBy=multi-user.target
```

> **Note:** This service runs Radarr as `root` (there's no `User=` line), which sidesteps permission issues with bind-mounted media. To run it as the `radarr` user instead, add `User=radarr` and `Group=radarr` under `[Service]`, then `mkdir /var/lib/radarr && chown radarr:radarr /var/lib/radarr`, and make sure that user can write to your media folders.

Then reload systemd:

```bash
systemctl -q daemon-reload
```

Then enable and start the service, and check on it:

```bash
systemctl enable --now radarr.service
systemctl status radarr.service
```

Now you can access the WebUI at `http://ipaddr:7878`
