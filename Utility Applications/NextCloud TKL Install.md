# Nextcloud (TurnKey Linux Install)

Nextcloud is a self-hosted cloud storage server, similar to Google Drive or OneDrive. The easiest way to get it is the TurnKey Linux (TKL) Nextcloud CT template.

> **Note:** This installs whatever Nextcloud version the TKL template ships with, and there are hurdles to clear before updating it. I know I need to update this section to cover installing the latest Nextcloud.

## Create the container

Download the TKL Nextcloud template and create the LXC like normal (see [SMB Fileserver](<../Network Applications/SMB Fileserver.md>) for how to download a TurnKey template), but **do not start it** until you've enabled Nesting.

This can be done two ways.

**GUI:** Select your LXC, select **Options**, then select the **Features** row. Click **Edit** at the top, and check **Nesting**.

**CLI:** Edit the container's config file, where `####` is the CT number:

```bash
nano /etc/pve/lxc/####.conf
```

and enable nesting by adding the line:

```text
features: nesting=1
```

**Then** start the LXC.

## First login

Once the LXC has started, find the WebUI address with:

```bash
ip addr show
```

Then go to the WebUI at `http://ipaddr`, click the **Admin** user circle in the top-right, go to **Apps**, and enable **External Storage Support**. This lets you link Nextcloud to any ZFS datasets you've mounted into the container.

> **Note:** I've only been able to access the WebUI by setting up [Caddy](<../Network Applications/Caddy.md>).

## Notes

The Nextcloud install is located in `/srv/nextcloud`.

Running `occ` commands requires `sudo -u www-data` in front of whatever Nextcloud tells you to run.

For example, if it says to run `./occ upgrade`, run this from anywhere:

```bash
sudo -u www-data php /srv/nextcloud/occ upgrade
```

or this from inside `/srv/nextcloud`:

```bash
sudo -u www-data php occ upgrade
```
