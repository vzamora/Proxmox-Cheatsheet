# Plex

Plex is a media server, similar to Jellyfin but with more devices supported natively.

## Install

In a new Debian LXC, go to the [Plex downloads page](https://www.plex.tv/media-server-downloads/#plex-media-server) and copy the download link for the latest Debian release. The example below uses the latest link at the time of writing; replace the URL with the current one.

```bash
wget https://downloads.plex.tv/plex-media-server-new/1.32.5.7349-8f4248874/debian/plexmediaserver_1.32.5.7349-8f4248874_amd64.deb
```

Then install it. The wildcard picks up whichever version you downloaded:

```bash
dpkg -i plexmediaserver_*.deb
```

Check the status with:

```bash
systemctl status plexmediaserver
```

And start it, if it isn't running, with:

```bash
systemctl start plexmediaserver
```

## Enable updates through apt

Add the Plex repository so `apt upgrade` keeps Plex up to date:

```bash
apt install -y curl gnupg
curl -fsSL https://downloads.plex.tv/plex-keys/PlexSign.key | gpg --dearmor -o /usr/share/keyrings/plex.gpg
echo "deb [signed-by=/usr/share/keyrings/plex.gpg] https://downloads.plex.tv/repo/deb public main" | tee /etc/apt/sources.list.d/plexmediaserver.list
apt update
```

To open the Plex WebUI, visit: `http://ipaddr:32400/web`
