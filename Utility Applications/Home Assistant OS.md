# Home Assistant OS

Home Assistant is a home automation platform. This installs Home Assistant OS as a VM using the community helper script originally written by tteck (now maintained by the [Proxmox VE Helper-Scripts](https://github.com/community-scripts/ProxmoxVE) community). Thanks to tteck for putting it together!

## Install

In your Proxmox host console, run the script below. Be patient; there's a lot going on.

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/vm/haos-vm.sh)"
```

> **Note:** As with any script piped into bash, it's worth reading it on GitHub before running it as root on your host.

Open Home Assistant in the browser at the address the script gives you (port `8123`).

## Access it through Caddy

If you want to reach Home Assistant from outside your LAN through [Caddy](<../Network Applications/Caddy.md>), set up Caddy first, then tell Home Assistant to trust it.

Go to **Settings > Add-ons > Add-on Store** and install the **File Editor** add-on.

Using the File Editor WebUI, edit `/config/configuration.yaml` and add the following lines. Replace the URLs and IP addresses with your own: `internal_url` is Home Assistant's own LAN address, and `trusted_proxies` is the IP of your Caddy LXC.

```yaml
homeassistant:
  external_url: https://hassos.domain.org
  internal_url: http://192.168.1.XXX:8123

http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 192.168.1.YYY
```

Then restart Home Assistant (**Settings > System > Restart**).
