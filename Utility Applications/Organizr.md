# Organizr

Organizr is a dashboard for your self-hosted apps.

> **This guide is missing a step:** I think I haven't told the web server which files to serve as the website. I can't get this to work right now, although I have in the past.

Shamelessly stolen from the [Organizr docs](https://docs.organizr.app/installation/installing-organizr).

## Install

Create a new Debian container, then update, clean up, and install `git` and `sudo`:

```bash
apt update && apt upgrade -y && apt autoremove -y && apt install -y git sudo
```

Then download the installer, go to the install location, and run it:

```bash
git clone https://github.com/elmerfdz/OrganizrInstaller /opt/OrganizrInstaller
cd /opt/OrganizrInstaller/ubuntu/oui
sudo bash ou_installer.sh
```

When the installer comes up, you'll be greeted with a message. Select **Option 4** if this is a new container you're installing Organizr on.

For the next prompts, I'd suggest:

```text
2
2a
organizr.local
(leave blank)
LE
y
(any key)
S
```
