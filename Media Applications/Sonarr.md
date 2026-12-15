# Sonarr

Sonarr tracks upcoming/wanted shows and downloads them automatically with qBittorrent.

> **Warning: this guide is out of date.** It installs Sonarr v3 from the old `apt.sonarr.tv` repository using `apt-key`, which is deprecated. Sonarr v4 is installed from a tarball instead, the same way as [Radarr](Radarr.md), [Lidarr](Lidarr.md), and [Prowlarr](Prowlarr.md). See the [Servarr wiki](https://wiki.servarr.com/sonarr/installation/linux) for the current steps.

## Install

In a new Debian LXC, update, upgrade, remove leftovers, and install a few dependencies:

```bash
apt update && apt upgrade -y && apt autoremove -y && apt install -y sudo gnupg2
```

Add Sonarr's signing key and repository so `apt` accepts Sonarr as an install source:

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 2009837CBFFD68F45BC180471F4F90DE2A9B4BF8
echo "deb https://apt.sonarr.tv/debian buster main" | sudo tee /etc/apt/sources.list.d/sonarr.list
```

Now update the repositories, install Sonarr, then update and clean up again. A little unnecessary, but minor, and it makes life easier.

```bash
sudo apt update && sudo apt install -y sonarr && sudo apt upgrade -y && sudo apt autoremove -y
```

To avoid major permission issues, set the user and group to `root` when prompted, **not** `sonarr`. This isn't the safest way, and there are better options, but I know it works.

Now you can go to the Sonarr WebUI at `http://ipaddr:8989`
