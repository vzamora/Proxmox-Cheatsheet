# Pi-hole

Pi-hole is a whole-network ad blocker.

## Install

Create a new Debian LXC and open its terminal.

Install Pi-hole with a single command:

```bash
apt update && apt upgrade -y && apt autoremove -y && apt install -y curl && curl -sSL https://install.pi-hole.net | bash
```

To access the WebUI, go to `http://ipaddr/admin`

## Automatic updates

To get Pi-hole to update at regular intervals, open the Pi-hole terminal and edit your crontab file:

```bash
crontab -e
```

Then paste in the line below:

```text
30 2 * * * pihole -up
```

This will make Pi-hole update itself every morning at 2:30 AM. Use [crontab.guru](https://crontab.guru) to help change the first 5 values of that line to suit your needs.
