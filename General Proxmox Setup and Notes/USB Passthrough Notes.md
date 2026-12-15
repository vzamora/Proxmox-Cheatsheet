# USB Passthrough Notes

> This isn't really a guide, just a bunch of notes I compiled. You can scrape together a "guide" from this, but I'm not confident enough in it to do a pretty version yet. Consider this one for the "I'm starting to feel confident in the CLI" crowd.

## Passing a USB device to an LXC

First, locate the device you want to pass through. On the **Proxmox host**, `lsusb` lists the connected USB devices.

> **Note:** `lsusb` will not work inside the container, because there are no devices there yet.

Here is the output in my case:

```text
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 013: ID 045e:0800 Microsoft Corp.
Bus 001 Device 020: ID 04a9:1746 Canon, Inc.
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

I want to pass my Canon MP printer through to the container, so I look specifically at the `Canon, Inc.` line.

The bus and device numbers lead to the device path under `/dev`. In this case they are `001` and `020`, so the device path to mount into the container is `/dev/bus/usb/001/020`.

Mounting is done with the `lxc.mount.entry` option. But mounting the device path isn't enough; the container must also be allowed to use the device. That's done via cgroups, specifically the `lxc.cgroup2.devices.allow` option. To use it, we need the device's major and minor numbers:

```bash
ls -al /dev/bus/usb/001/020
```

I got:

```text
crw-rw-r-- 1 root lp 189, 19 Jul 10 17:32 /dev/bus/usb/001/020
```

The major and minor numbers are `189` and `19` respectively.

### Configure the container

Proxmox keeps container configs in `/etc/pve/lxc/<container_id>.conf`. Add two lines to it:

```text
lxc.cgroup2.devices.allow: c 189:* rwm
lxc.mount.entry: /dev/bus/usb/001/020 dev/bus/usb/001/020 none bind,optional,create=file
```

- The first line gives the container permission to access devices with that major number. `189:*` means we only care about the major number; all minors apply. `rwm` means read, write, mknod.
- The second line bind-mounts the device file into the container.

Here I mount the exact device. It's probably a better idea to map the whole bus directory, because the device number is likely to change (e.g. when the device is unplugged or reset):

```text
lxc.mount.entry: /dev/bus/usb/001 dev/bus/usb/001 none bind,optional,create=dir
```

> **Note:** The target mount path does **not** begin with a slash. It's `dev`, not `/dev`.

Now stop and start the container. You should be able to run `lsusb` inside the container and see the same results as on the host.

---

## Notes: Z-Wave stick dropping out of an LXC

I have an intermittent problem with an Aeon Z-Wave stick not showing up correctly under LXC. I found out it had happened again when all of the motion-controlled lights stopped working: Home Assistant told me that no Z-Wave devices had been online for the last 11 hours.

To have the USB dongle show up when I created the container, I had to explicitly tell Proxmox to bind-mount it from the host:

```text
lxc.cgroup2.devices.allow: c 166:* rwm
lxc.mount.entry: /dev/ttyACM0 dev/ttyACM0 none bind,optional,create=file
```

> **Note:** Older notes (and older Proxmox versions, before PVE 7) use `lxc.cgroup.devices.allow`. On PVE 7+ the host uses cgroup v2, so use `lxc.cgroup2.devices.allow`.

This works, but sometimes the device resets or something happens that causes the bind-mount to fail. When that happens, the device shows up in the container with mode `000`:

```text
c--------- 1 root dialout 166, 0 Sep 21 02:45 /dev/ttyACM0
```

This shows up in Home Assistant's `OZW_Log.txt` as a mess of errors about not being able to write to the device.

Stéphane Graber recommends using `mknod` to create the device file in a different directory, outside `/dev`, and bind-mounting that instead. The non-`/dev` entry keeps its permissions when the `/dev` entry resets, so the bind-mounted entry inside the container doesn't reset to `000`.

I created `/var/lib/lxc/112/devices`, and from inside that directory ran:

```bash
mknod -m 660 ttyACM0 c 166 0
```

This gave me the correct character file. I then changed the container's config file in `/etc/pve/lxc`:

```text
lxc.mount.entry: /var/lib/lxc/112/devices/ttyACM0 dev/ttyACM0 none bind,optional,create=file
```

After rebooting the container, the mount works correctly. Time will tell if it survives the random reset issue.
