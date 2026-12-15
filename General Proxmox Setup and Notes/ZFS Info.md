# ZFS Info

General information on ZFS setup, checking status, and handling large amounts of data.

## Mount points in an LXC

To give an LXC container access to a ZFS dataset, open the Proxmox host shell and edit the container's config:

```bash
nano /etc/pve/lxc/XXX.conf
```

Where `XXX` is the ID of your LXC container in PVE.

Then add a mount point line to the config file. This assumes `ZFSPool1` is the name of your ZFS pool and `media` is the name of your dataset:

```text
mp0: /ZFSPool1/media,mp=/mnt/media
mp1: /ZFSPool1/XXXX,mp=/mnt/YYYY
```

Where `XXXX` and `YYYY` are the names of the datasets/directories you want to add.

You can keep adding lines for more mount points. For example, to add a `Shows` mount point:

```text
mp2: /ZFSPool1/Shows,mp=/mnt/Shows
```

When you're done adding lines, hit `Ctrl+X`, `Y`, `Enter` to save and exit. Restart the container for the mount points to show up.

> **Note:** Don't use spaces in the directory or dataset names. There might be a way to make it work, but I haven't found it.

## Create, rename, or destroy datasets

```bash
zfs create ZFSPool1/YYYY
zfs destroy ZFSPool1/XXXX
zfs rename ZFSPool1/XXXX ZFSPool1/YYYY
```

Where `XXXX` is the name of the existing dataset, and `YYYY` is the name you want the dataset to have. Notice there are no leading slashes on the dataset names.

## Check pool status

```bash
zpool status
```

This lists information like this:

```text
ZFS Pool Name
    ZFS Pool VDev0 Name
        Disk0 in vDev
        Disk1 in vDev
...etc
```

## List datasets

```bash
zfs list
```

This simply lists the datasets in each ZFS pool.

## Move data safely

`rsync` is the best way to move data from one place to another.

The trailing slash on the "from" directory is **critical**: with it, the *contents* of the directory are copied; without it, the directory itself is copied into the destination.

```bash
rsync -rva /ZFSPool1/storage/subvol-100-disk-0/XXXX/ /ZFSPool1
```

## Replace a drive in a pool

It's simple; you just run:

```bash
zpool replace ZFSPOOLNAME DRIVE_YOU_WANT_GONE DRIVE_YOU_WANT_TO_USE
```

At least for me, `zpool status ZFSPOOLNAME` shows a bunch of `wwn-0x5000...` style names for my drives. I'm about 90% sure that's because I'm passing them through an HBA.

Either way, figure out which drive you want to replace (like `/dev/sda`), then find its `/dev/disk/by-id/` name:

```bash
udevadm info --query=all --name=/dev/sda
```

Nearly at the bottom is a line called `DEVLINKS` that lists the `/dev/disk/by-id` names in both `wwn-` format and `ata-DRIVE_SKU-SERIAL_NUMBER` format. Write down the `wwn-` one.

You can also follow the output of this command to find the same info:

```bash
ls -ahl /dev/disk/by-id
```

Do this for both drives, because `wwn-` names are more stable than `/dev/sd#` names. Your command will then look like the one below. Remember, the drive you're taking out is the first one, and the drive replacing it is the second one:

```bash
zpool replace ZFSPOOLNAME /dev/disk/by-id/wwn-0x5000######### /dev/disk/by-id/wwn-0x5000#########
```
