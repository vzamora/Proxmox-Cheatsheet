# VZamora's Proxmox Cheatsheet

A collection of notes and step-by-step guides for running self-hosted apps on Proxmox VE, mostly as one Debian LXC (container) per app.

Everything is still a work in progress, but most of these will get you a working CT. Guides that don't, or that are out of date, say so at the top.

## Conventions

- Code blocks are things you type into a console. Unless a guide says otherwise, commands are run as `root` inside the container.
- `ipaddr` means the IP address of your container or VM (find it with `ip addr show`).
- `XXX`, `####`, `<id>`, etc. are placeholders for your own values, usually the container ID.
- To save and exit `nano`: `Ctrl+X`, then `Y`, then `Enter`.
- Download links and version numbers go stale. When a guide `wget`s a specific version, check the project's site for the current one.

Status key: ✅ complete and working · 🚧 work in progress / missing steps · ⚠️ outdated, check upstream docs before using

## General Proxmox Setup and Notes

| Guide | Description | Status |
| --- | --- | --- |
| [Initial Proxmox Setup](<General Proxmox Setup and Notes/1- Initial Proxmox Setup.md>) | Rough notes on general Proxmox setup (repositories, templates). | 🚧 |
| [LXC Updater - CronTab](<General Proxmox Setup and Notes/LXC Updater - CronTab.md>) | Automatically update all of your containers. The example runs daily at 2 AM. | ✅ |
| [SSH as 'root' into LXCs](<General Proxmox Setup and Notes/SSH as 'root' into LXCs.md>) | Getting a shell in your containers, and allowing SSH as root. | ✅ |
| [USB Passthrough Notes](<General Proxmox Setup and Notes/USB Passthrough Notes.md>) | Notes (not really a guide) on passing USB devices to containers. For the "I'm starting to feel confident in the CLI" crowd. | 🚧 |
| [ZFS Info](<General Proxmox Setup and Notes/ZFS Info.md>) | Mounting ZFS datasets into containers, checking pool status, moving data, and replacing drives. | ✅ |

## Media Applications

Media and media management on your home network.

| Guide | Description | Status |
| --- | --- | --- |
| [Bazarr](<Media Applications/Bazarr.md>) | Subtitle downloader/finder; links with Sonarr and Radarr. | ✅ |
| [Jackett](<Media Applications/Jackett.md>) | Connects qBittorrent to torrent trackers. | ✅ |
| [Jellyfin](<Media Applications/Jellyfin.md>) | Free media server, similar to Plex. | ✅ |
| [Lidarr](<Media Applications/Lidarr.md>) | Music: tracks wanted artists/albums and downloads them automatically. | ✅ |
| [Plex](<Media Applications/Plex.md>) | Media server, similar to Jellyfin, with more devices supported natively. | ✅ |
| [Prowlarr](<Media Applications/Prowlarr.md>) | Indexer manager for the *arr apps, similar to Jackett. | ✅ |
| [qBittorrent LXC](<Media Applications/qBittorrent LXC.md>) | BitTorrent client with a WebUI and RSS feed support. | ✅ |
| [Radarr](<Media Applications/Radarr.md>) | Movies: tracks upcoming/wanted movies and downloads them automatically. | ✅ |
| [Sonarr](<Media Applications/Sonarr.md>) | Shows: tracks upcoming/wanted shows and downloads them automatically. | ⚠️ |

## Network Applications

Network apps and utilities, both LAN and WAN.

| Guide | Description | Status |
| --- | --- | --- |
| [Caddy](<Network Applications/Caddy.md>) | Web server and reverse proxy with automatic HTTPS. Use it to reach your self-hosted apps from outside your LAN. | ✅ |
| [OPNsense](<Network Applications/OpnSense.md>) | FOSS router/firewall OS, run as a VM for a full dedicated router. | ✅ |
| [Pi-hole](<Network Applications/PiHole.md>) | Whole-network ad blocking. | ✅ |
| [SMB Fileserver](<Network Applications/SMB Fileserver.md>) | Gives computers on your LAN access to the bulk storage on your Proxmox machine. | ✅ |
| [TP-Link Omada Controller](<Network Applications/TP Link Omada Controller.md>) | Manage TP-Link Omada access points. | ⚠️ |

## Utility Applications

Other applications that didn't have a specific home.

| Guide | Description | Status |
| --- | --- | --- |
| [Docker and Portainer in CT](<Utility Applications/Docker and Portainer in CT.md>) | Docker and Portainer in an LXC. Some things are much easier to install and manage in Docker than manually in an LXC. | ✅ |
| [Docker and Portainer in VM](<Utility Applications/Docker and Portainer in VM.md>) | Docker and Portainer in an Ubuntu-based VM. | ✅ |
| [Duplicati](<Utility Applications/Duplicati.md>) | Encrypted backups to lots of destinations, including Google Drive. Good, not great; I've had some issues with it, but it's fairly stable. | ✅ |
| [Flame Dashboard](<Utility Applications/Flame Dashboard.md>) | Dashboard for your self-hosted apps. Not recommended; use Heimdall or Organizr instead. | 🚧 |
| [GPU Passthrough to LXC](<Utility Applications/GPU Passthrough to LXC.md>) | Share an NVIDIA GPU from the host with a container (transcoding, Frigate, etc.). | ✅ |
| [Grocy](<Utility Applications/Grocy.md>) | Self-hosted ERP system built around grocery and household management. | ✅ |
| [Guacamole](<Utility Applications/Guacamole.md>) | Clientless remote desktop gateway: VNC, RDP, and SSH to all your computers from a browser. | ⚠️ |
| [Heimdall](<Utility Applications/Heimdall.md>) | Dashboard for your self-hosted apps. Missing one step I haven't tracked down yet. | 🚧 |
| [Home Assistant OS](<Utility Applications/Home Assistant OS.md>) | Home automation platform, installed as a VM with a helper script. | ✅ |
| [Network UPS Tools (NUT)](<Utility Applications/Network UPS Tools (NUT).md>) | Monitor your UPS, shut down cleanly on low battery, and report to Home Assistant. | ✅ |
| [NextCloud Manual Install (wip)](<Utility Applications/NextCloud Manual Install (wip).md>) | Self-hosted cloud storage, like Google Drive or OneDrive. Has been a bit inconsistent on the prerequisites. | 🚧 |
| [NextCloud TKL Install](<Utility Applications/NextCloud TKL Install.md>) | Nextcloud from the TurnKey Linux template. Has hurdles to clear before updating. | 🚧 |
| [OctoPrint](<Utility Applications/OctoPrint.md>) | VM for controlling 3D printers over USB; replaces a dedicated Raspberry Pi. | ✅ |
| [Organizr](<Utility Applications/Organizr.md>) | Dashboard for your self-hosted apps. Missing one step I haven't tracked down yet. | 🚧 |
| [Vaultwarden](<Utility Applications/VaultWarden.md>) | Self-hosted password vault for the Bitwarden apps. | ✅ |
