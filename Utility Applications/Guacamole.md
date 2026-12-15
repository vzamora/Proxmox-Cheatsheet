# Apache Guacamole

Apache Guacamole is a clientless remote desktop gateway. It lets you connect to all of your computers in one place, from a browser, using standard protocols like VNC, RDP, and SSH.

> **Note:** This guide uses the community [guac-install](https://github.com/MysticRyuujin/guac-install) script, which is no longer actively maintained and may not work on current Debian releases. The `add-apt-repository ppa:...` step is also an Ubuntu PPA, which isn't really meant for Debian; if it errors, skip it and install `freerdp2-dev` from the Debian repos.

## Install

Create a new Debian LXC, then:

```bash
apt update && apt upgrade -y
apt install -y software-properties-common gnupg
add-apt-repository ppa:remmina-ppa-team/freerdp-daily
apt update && apt install -y freerdp2-dev freerdp2-x11 sudo
adduser remotegod
usermod -aG sudo remotegod
systemctl reboot
```

Log into the container as the newly created user `remotegod`, then:

```bash
wget https://raw.githubusercontent.com/MysticRyuujin/guac-install/master/guac-install.sh
chmod +x guac-install.sh
sudo ./guac-install.sh
```

Answer `N` to TOTP and Duo, and `Y` to MySQL. You must provide passwords when prompted.

You can now access Guacamole at `http://ipaddr:8080/guacamole`
