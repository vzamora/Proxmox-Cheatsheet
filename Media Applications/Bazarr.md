# Bazarr

Bazarr finds and downloads subtitles, and links with Sonarr and Radarr.

## Install

In a new Debian LXC, update and install the prerequisites:

```bash
apt update && apt upgrade -y && apt install -y libxml2-dev libxslt1-dev python3-libxml2 python3-lxml unrar-free ffmpeg libatlas-base-dev python3-pip unzip
```

Then download and unzip the latest Bazarr:

```bash
wget https://github.com/morpheus65535/bazarr/releases/latest/download/bazarr.zip
unzip -q bazarr.zip -d /opt/bazarr
```

`cd` to the folder you unzipped Bazarr into and install its requirements from `requirements.txt`:

```bash
cd /opt/bazarr
python3 -m pip install -r requirements.txt
```

> **Note:** On Debian 12 and newer, `pip` refuses to install into the system Python ("externally-managed-environment"). Either add `--break-system-packages` to the command above, or install Bazarr into a virtual environment (in which case, use the venv's `python3` in the service file below too).

Start Bazarr to make sure it runs (`Ctrl+C` to stop it):

```bash
python3 bazarr.py
```

## Run Bazarr as a service

Create a new service file:

```bash
nano /etc/systemd/system/bazarr.service
```

And copy/paste the following in:

```ini
[Unit]
Description=Bazarr Daemon
After=multi-user.target

[Service]
Type=simple
Restart=always
ExecStart=/usr/bin/python3 /opt/bazarr/bazarr.py

[Install]
WantedBy=multi-user.target
```

Hit `Ctrl+X`, `Y`, `Enter` to save and quit nano. Then reload systemd, enable and start the service, and check on it:

```bash
systemctl -q daemon-reload && systemctl enable --now bazarr.service && systemctl status bazarr.service
```

To access Bazarr's WebUI, visit `http://ipaddr:6767`
