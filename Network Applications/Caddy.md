# Caddy

Caddy is a web server and reverse proxy that handles HTTPS/TLS certificates for you automatically. Use it to access your self-hosted apps from outside your LAN.

## Install

Create a new Debian LXC and run the following to get a clean slate to start from:

```bash
apt update && apt upgrade -y
```

Now install the prerequisites, add Caddy's signing key and repository, and install Caddy:

```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl gnupg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
apt update
apt install caddy
```

## Caddyfile

Each program may need its own specific Caddy setup, but here's an example Caddyfile covering many of the LXCs in this cheatsheet.

To edit it, run:

```bash
nano /etc/caddy/Caddyfile
```

Then paste in the below, editing the domain, IP addresses, and ports as needed:

```text
radarr.domain.org {
	reverse_proxy 192.168.1.XXX:7878
}

sonarr.domain.org {
	reverse_proxy 192.168.1.XXX:8989
}

plex.domain.org {
	reverse_proxy 192.168.1.XXX:32400
}

nextcloud.domain.org {
	reverse_proxy 192.168.1.XXX:443 {
		transport http {
			tls_insecure_skip_verify
		}
	}
	header {
		Strict-Transport-Security max-age=31536000;
	}
	redir /.well-known/webfinger /public.php?service=webfinger 301
}

hassos.domain.org {
	reverse_proxy 192.168.1.XXX:8123
}

overseerr.domain.org {
	reverse_proxy 192.168.1.XXX:5055
}

dashboard.domain.org {
	reverse_proxy 192.168.1.XXX:PORT
}

heimdall.domain.org {
	reverse_proxy 192.168.1.XXX
}

passwords.domain.org {
	reverse_proxy 192.168.1.XXX:8000
}

guac.domain.org {
	reverse_proxy 192.168.1.XXX:8080
}
```

> **Notes:**
> - Each `*.domain.org` name needs a DNS record pointing at your public IP, and ports 80 and 443 need to be forwarded from your router to the Caddy LXC, so Caddy can get certificates.
> - `dashboard.domain.org` is a placeholder; use the port of whichever dashboard you run (Heimdall, Organizr, Flame, ...).

Now reload Caddy from the directory with the Caddyfile to apply it:

```bash
cd /etc/caddy
caddy reload
```
