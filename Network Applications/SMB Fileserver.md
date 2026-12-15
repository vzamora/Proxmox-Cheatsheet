# SMB Fileserver

This gives computers on your LAN access to the bulk data storage on your Proxmox machine.

The easiest way by a mile is the TurnKey Linux Fileserver CT template.

## Download the template

1. Click the **local** storage on the far left of the Proxmox UI, then click **CT Templates** in the second column.
2. Click the **Templates** button across the top.
3. Search the list for **turnkey-fileserver** and download it.

If it doesn't appear, run `pveam update` in the Proxmox node shell and look again.

## Create the container

Once you've downloaded the template, click **Create CT** in the top-right corner and use the **turnkey-fileserver** template to create a new LXC.

It doesn't need much CPU, memory, or storage, since it's just letting Windows (and Linux, Mac, iOS, and Android via SMB apps) see the storage location.

**Do not start the container when it's built.** First:

1. Click the newly created LXC, select **Options**, then **Features**, and enable **Nesting**.
2. Follow the instructions in [ZFS Info](<../General Proxmox Setup and Notes/ZFS Info.md>) to bind-mount your ZFS dataset(s) into the container.

**Now** you can start the container, and go to its WebUI (`https://ipaddr`, then click **Webmin**, or `https://ipaddr:12321`).

## Set up the shares

From there, it's a matter of using the WebUI to set up file sharing. Most likely you'll want to go to **Servers > Samba Windows File Sharing** on the left-hand side, delete all of the suggested file shares, and then add a new file share pointing at your bind-mounted storage.

I strongly suggest you keep all of your data in Proxmox directly and only use the fileserver LXC for SMB sharing. Bind-mounting is the best way to do that.
