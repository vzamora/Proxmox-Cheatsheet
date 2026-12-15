# Lidarr

Lidarr tracks the music you want and downloads it automatically through your download client.

There's a great all-in-one script on [wiki.servarr.com](https://wiki.servarr.com) for installing Lidarr, Sonarr, Radarr, Prowlarr, Readarr, and Whisparr, but I'll show the hands-on version here, because the big install script doesn't create a CT per app.

## Install

On a new Debian CT, check for updates and install some prerequisites:

```bash
apt update && apt upgrade -y
apt install -y curl mediainfo sqlite3 libchromaprint-tools
```

Now create a `media` group, and a `lidarr` user in that group with a home directory for Lidarr's data:

```bash
addgroup media
adduser \
	--system \
	--disabled-password \
	--ingroup media \
	--home /var/lib/lidarr \
	lidarr
```

Now download, extract, and move Lidarr to `/opt/`:

```bash
wget --content-disposition 'http://lidarr.servarr.com/v1/update/master/updatefile?os=linux&runtime=netcore&arch=x64'
tar -xvzf Lidarr*.linux*.tar.gz
mv Lidarr/ /opt
```

Change ownership of the directory so Lidarr can update itself. This assumes you created the `lidarr` user as above. You can use `root:root` instead if you'd like, even though it's less secure (and then change `User`/`Group` in the service file below to match).

```bash
chown -R lidarr:media /opt/Lidarr
```

## Run Lidarr as a service

Create a systemd service so Lidarr runs in the background and starts at boot:

```bash
nano /etc/systemd/system/lidarr.service
```

Paste in the below, then save and exit with `Ctrl+X`, `Y`, `Enter`:

```ini
[Unit]
Description=Lidarr Daemon
After=syslog.target network.target

[Service]
User=lidarr
Group=media
Type=simple
ExecStart=/opt/Lidarr/Lidarr -nobrowser -data=/var/lib/lidarr/
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then reload systemd, enable and start the service, and check the status:

```bash
systemctl -q daemon-reload
systemctl enable --now -q lidarr
systemctl status lidarr
```

And remove the tarball to save space:

```bash
rm Lidarr*.linux*.tar.gz
```

Now you should be up and running with Lidarr. Access the WebUI at `http://ipaddr:8686`
