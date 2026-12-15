# Prowlarr

Prowlarr connects your download client and *arr apps to torrent trackers and Usenet indexers, similar to Jackett.

There's a great all-in-one script on [wiki.servarr.com](https://wiki.servarr.com) for installing Lidarr, Sonarr, Radarr, Prowlarr, Readarr, and Whisparr, but I'll show the hands-on version here, because the big install script doesn't create a CT per app.

## Install

On a new Debian CT, check for updates and install some prerequisites:

```bash
apt update && apt upgrade -y && apt autoremove -y
apt install -y curl sqlite3
```

Now create a `prowlarr` user and group, with a home directory (`/var/lib/prowlarr`) that Prowlarr will use for its data:

```bash
adduser \
	--system \
	--disabled-password \
	--group \
	--home /var/lib/prowlarr \
	prowlarr
```

Now download the binaries for your system. I'm assuming you're on AMD64 (x64); change `arch=` as needed. Then extract the files and move them to `/opt/`:

```bash
wget --content-disposition 'http://prowlarr.servarr.com/v1/update/master/updatefile?os=linux&runtime=netcore&arch=x64'
tar -xvzf Prowlarr*.linux*.tar.gz
mv Prowlarr/ /opt
```

Now set the permissions:

```bash
chown prowlarr:prowlarr -R /opt/Prowlarr
```

## Run Prowlarr as a service

Create a service file:

```bash
nano /etc/systemd/system/prowlarr.service
```

...and copy/paste in the below:

```ini
[Unit]
Description=Prowlarr Daemon
After=syslog.target network.target

[Service]
User=prowlarr
Group=prowlarr
Type=simple
ExecStart=/opt/Prowlarr/Prowlarr -nobrowser -data=/var/lib/prowlarr/
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Now reload systemd, enable and start the service, and remove the downloaded tarball to free up some space:

```bash
systemctl -q daemon-reload
systemctl enable --now -q prowlarr
rm Prowlarr*.linux*.tar.gz
```

Now you should be up and running with Prowlarr. Access the WebUI at `http://ipaddr:9696`
