# qBittorrent

qBittorrent (`qbittorrent-nox`) is a BitTorrent client with a WebUI and RSS feed support.

## Install

Create a new Debian container, then install `sudo` and `curl` and run updates:

```bash
apt update && apt upgrade -y && apt autoremove -y && apt install -y sudo curl
```

Then install `qbittorrent-nox` using the [qbittorrent-nox-static](https://github.com/userdocs/qbittorrent-nox-static) install script:

```bash
bash <(curl -sL usrdx.github.io/s/qi.bash)
```

Add `-lt v1` to the end of that command if you want the libtorrent v1.2 build of qBittorrent. Without it, you get the default libtorrent v2 build.

Now you can access the WebUI at `http://ipaddr:8080`

## Updating

To update, stop the service, run the script again, and start the service:

```bash
systemctl stop qbittorrent.service
bash <(curl -sL usrdx.github.io/s/qi.bash)
systemctl start qbittorrent.service
```

### If you installed with the old (manual) method below

When you upgrade, you'll need to change one thing. Skip this if you installed with the script.

```bash
nano /etc/systemd/system/qbittorrent.service
```

Change the `ExecStart=` line to:

```ini
ExecStart=/root/bin/qbittorrent-nox
```

Then reload systemd and restart the service, and you're good to go:

```bash
systemctl daemon-reload
systemctl restart qbittorrent.service
```

---

<details>
<summary>Old manual install method (deprecated, kept for reference)</summary>

Shamelessly stolen from: <https://wiki.owenyoung.com/qbittorrent-setup-for-debian/>

Create a new Debian container, then install `sudo` and run updates:

```bash
apt install sudo && apt update && apt upgrade -y && apt autoremove
```

Download the build script:

```bash
wget -qO ~/qbittorrent-nox-static.sh https://git.io/qbstatic
chmod +x ~/qbittorrent-nox-static.sh
```

Prep:

```bash
sudo ~/qbittorrent-nox-static.sh
```

Build:

```bash
~/qbittorrent-nox-static.sh all
```

Install:

```bash
sudo ~/qbittorrent-nox-static.sh install
```

Configure qBittorrent:

```bash
mkdir -p ~/.config/qBittorrent/
nano ~/.config/qBittorrent/qBittorrent.conf
```

And paste in the below:

```ini
[LegalNotice]
Accepted=true

[Preferences]
WebUI\Port=8080
WebUI\HostHeaderValidation=false
```

Create the service file:

```bash
nano /etc/systemd/system/qbittorrent.service
```

And paste in the below:

```ini
[Unit]
Description=qBittorrent-nox service
Wants=network-online.target
After=network-online.target nss-lookup.target

[Service]
Type=exec
ExecStart=/usr/local/bin/qbittorrent-nox
Restart=on-failure
SyslogIdentifier=qbittorrent-nox

[Install]
WantedBy=multi-user.target
```

Then reload systemd, enable and start qBittorrent, and check on it:

```bash
systemctl daemon-reload && systemctl enable --now qbittorrent.service && systemctl status qbittorrent
```

Now you can access the WebUI at `http://ipaddr:8080`

</details>
