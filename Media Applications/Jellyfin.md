# Jellyfin

Jellyfin is a free media server, similar to Plex.

This guide borrows heavily from the [official Debian install docs](https://jellyfin.org/docs/general/installation/linux). If you're not on a supported architecture (amd64, arm64), you may need to use the generic Linux install from the same page.

## Install

In a new Debian CT, start by getting everything up to date as a clean slate, plus a couple of dependencies.

This takes a little longer than the absolute minimum required, but I like doing it to make sure things are fine. It shouldn't be more than a couple of extra minutes.

```bash
apt update && apt upgrade -y && apt autoremove -y && apt install -y sudo apt-transport-https gnupg lsb-release curl && apt update && apt upgrade -y && apt autoremove -y
```

Jellyfin is available for Debian through `extrepo`, so:

```bash
sudo apt install -y extrepo && sudo extrepo enable jellyfin
```

Now update again and install Jellyfin:

```bash
sudo apt update && sudo apt install -y jellyfin
```

Lastly, check on the status of Jellyfin:

```bash
sudo systemctl status jellyfin
```

Now you should be up and running with Jellyfin. Access the WebUI at `http://ipaddr:8096`

The best thing to do is to bind-mount your media storage into this container (see [ZFS Info](<../General Proxmox Setup and Notes/ZFS Info.md>)), and then point Jellyfin at that mount.

For hardware transcoding, see [GPU Passthrough to LXC](<../Utility Applications/GPU Passthrough to LXC.md>).
