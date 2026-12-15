# Docker and Portainer in an LXC

Sets up Docker and Portainer in an LXC on Proxmox. Mostly stolen shamelessly from [docs.docker.com](https://docs.docker.com/engine/install/debian/).

## Create the container

Create a privileged Debian CT, but **do not start it**. Before you start it, you need to enable **Nesting** and **FUSE**, which can be done in the GUI or the CLI.

**GUI:** Select the new CT and click **Options** in the second column. Select the **Features** row and click **Edit** across the top. Check **Nesting** and **FUSE**, then hit **OK**.

**CLI:** In your Proxmox host console, run the below, where `????` is the CT number:

```bash
nano /etc/pve/lxc/????.conf
```

Add this line to the bottom of the config file (both features go on one line; a second `features:` line would replace the first):

```text
features: fuse=1,nesting=1
```

## Install Docker

Start the container and do the usual updating:

```bash
apt update && apt upgrade -y && apt autoremove -y
```

Then install some prerequisites and add Docker's official GPG key:

```bash
apt install -y ca-certificates curl gnupg lsb-release fuse-overlayfs && \
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

Set up the stable repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker Engine:

```bash
apt update && apt install -y docker-ce docker-ce-cli containerd.io
```

## Use the fuse-overlayfs storage driver

Create (or edit) Docker's daemon config:

```bash
nano /etc/docker/daemon.json
```

and make it contain:

```json
{
  "storage-driver": "fuse-overlayfs"
}
```

Then restart the container (or run `systemctl restart docker`).

> **Note:** Newer Proxmox/Docker combinations often work fine with the default `overlay2` driver. If Docker starts and `docker info` shows `overlay2` without errors, you can skip this step.

## Install Portainer

Create the volume, then download and run the Portainer Server container:

```bash
docker volume create portainer_data
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

To access the Portainer WebUI, go to `https://ipaddr:9443/`
