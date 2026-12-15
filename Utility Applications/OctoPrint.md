# OctoPrint

OctoPrint runs in a VM and connects to your 3D printer over USB. This replaces needing a dedicated Raspberry Pi to manage your printer wirelessly.

## Create the VM

Create a new Debian VM. I'm doing this with no desktop for a more lightweight install, similar to a Debian "server" install.

During install, deselect the desktop environment, but install the SSH server. I'm using a 16 GB disk, 2 GB RAM, and 2 cores, which should be overkill compared to a Pi.

Create a second user called `pi`; the installer should walk you through that. Initially, log in as `root`.

Pass the printer's USB connection through to the VM (**Hardware > Add > USB Device** in Proxmox).

## Prepare the system

Make sure you have Python 3 installed:

```bash
python3 --version
```

If not, install it with `apt install python3`.

Install `sudo`, make `pi` a sudoer, and log out:

```bash
apt install -y sudo
usermod -aG sudo pi
logout
```

## Install OctoPrint

Log in as `pi` and run:

```bash
cd ~
sudo apt update
sudo apt install -y python3-pip python3-dev python3-setuptools python3-venv git libyaml-dev build-essential
mkdir OctoPrint && cd OctoPrint
python3 -m venv venv
source venv/bin/activate
```

Now you have all the prerequisites, and you've created a virtual environment (venv) for OctoPrint to run in.

Now install OctoPrint:

```bash
pip install pip --upgrade
pip install octoprint
```

Make sure `pi` can use serial ports by adding it to the `tty` and `dialout` groups:

```bash
sudo usermod -a -G tty pi
sudo usermod -a -G dialout pi
```

Now exit the venv:

```bash
deactivate
```

## Run OctoPrint as a service

Create the service file:

```bash
sudo nano /etc/systemd/system/octoprint.service
```

Paste in the below:

```ini
[Unit]
Description=The snappy web interface for your 3D printer
After=network-online.target
Wants=network-online.target

[Service]
Environment="LC_ALL=C.UTF-8"
Environment="LANG=C.UTF-8"
Type=exec
User=pi
ExecStart=/home/pi/OctoPrint/venv/bin/octoprint serve

[Install]
WantedBy=multi-user.target
```

Then enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now octoprint.service
```

Now you can access the WebUI at `http://ipaddr:5000`
