# Entering the Shell of a Container

After you've provisioned a container, you'll probably want to enter its shell to actually do stuff with it. Here's a quick how-to for that.

## The sysadmin way (from the Proxmox host)

1. SSH into your Proxmox host:

   ```bash
   ssh root@your-proxmox-server
   ```

2. Enter the container. The container ID is the number you pick when you create a VM or container in Proxmox; you can see it in the list of your virtual machines. So if you created a container with the ID 101:

   ```bash
   pct enter 101
   ```

3. Done! You're in the shell. You can do everything you need here, or you can change the sshd config (below) to SSH into the container directly.

## Allow SSH as root directly into the container

In the Proxmox WebUI, open the console for the LXC and run:

```bash
nano /etc/ssh/sshd_config
```

Scroll down with the arrow keys until you see this line:

```text
#PermitRootLogin prohibit-password
```

Change it to the line below (note the `#` is removed, and the line should change color in the editor):

```text
PermitRootLogin yes
```

Hit `Ctrl+X`, `Y`, `Enter` to save and exit, then restart SSH so the change takes effect:

```bash
systemctl restart ssh
```

> **Note:** Allowing root to log in with a password is convenient on a home LAN, but don't expose a container configured like this to the internet. SSH keys plus `PermitRootLogin prohibit-password` (the default) is the safer option.
