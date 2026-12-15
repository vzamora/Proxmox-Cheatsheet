# Jackett

Jackett connects qBittorrent (and the *arr apps) to torrent trackers.

## Install

In a new Debian LXC, create a `jackett` user:

```bash
adduser \
	--system \
	--gecos "jackett service" \
	--disabled-password \
	--group \
	--home /var/lib/jackett \
	jackett
```

Now download and extract the release in a temp directory. Grab the link for the latest `Jackett.Binaries.LinuxAMDx64.tar.gz` from the [releases page](https://github.com/Jackett/Jackett/releases) and swap it in:

```bash
cd `mktemp -d`
wget https://github.com/Jackett/Jackett/releases/download/v0.20.1300/Jackett.Binaries.LinuxAMDx64.tar.gz
tar zxvf *.tar.gz
```

Copy the binaries to the user's home and `chown` the directory:

```bash
cp -r ./Jackett /var/lib/jackett
chown -R jackett:jackett /var/lib/jackett/Jackett
```

Now run the service install script:

```bash
cd /var/lib/jackett/Jackett
./install_service_systemd.sh
```

Verify the service is running:

```bash
systemctl status jackett
```

Now you can access the WebUI at `http://ipaddr:9117/UI/Dashboard`
