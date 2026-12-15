# NVIDIA GPU Passthrough to an LXC

How to share an NVIDIA GPU from the Proxmox host with an LXC (e.g. for Plex/Jellyfin transcoding or Frigate NVR).

Most of this is stolen from a combination of [TheOrangeOne](https://theorangeone.net/posts/lxc-nvidia-gpu-passthrough/) and [Craft Computing's vGPU guide](https://www.youtube.com/watch?v=jTXPMcBqoi8).

## On the Proxmox host

### Install the driver

Download the latest NVIDIA driver from [the NVIDIA website](https://www.nvidia.com/download/index.aspx?lang=en-us). At the time of writing, the file was `NVIDIA-Linux-x86_64-525.60.13.run`.

You can `wget` it on Proxmox, but I recommend downloading it to your client computer and using WinSCP (or similar) to copy it to `/root/` on Proxmox. It is **critical** that the host and the container run exactly the same driver version, so you'll want to keep this exact file.

The installer builds a kernel module, so make sure the kernel headers and build tools are installed first:

```bash
apt install -y build-essential dkms proxmox-headers-$(uname -r)
```

(On older Proxmox versions, the headers package is `pve-headers-$(uname -r)`.)

Then make the `.run` file executable and run it:

```bash
chmod +x NVIDIA*.run
./NVIDIA*.run --dkms
```

### Load the modules at boot

```bash
nano /etc/modules-load.d/modules.conf
```

Paste in:

```text
# Nvidia modules
nvidia
nvidia_uvm
```

Then update the initramfs:

```bash
update-initramfs -u -k all
```

### Create the device files

The final step on the host is a udev rule that creates the device files the NVIDIA driver needs, which for some reason aren't created automatically:

```bash
nano /etc/udev/rules.d/70-nvidia.rules
```

Paste in:

```text
KERNEL=="nvidia", RUN+="/bin/bash -c '/usr/bin/nvidia-smi -L && /bin/chmod 666 /dev/nvidia*'"
KERNEL=="nvidia_uvm", RUN+="/bin/bash -c '/usr/bin/nvidia-modprobe -c0 -u && /bin/chmod 0666 /dev/nvidia-uvm*'"
SUBSYSTEM=="module", ACTION=="add", DEVPATH=="/module/nvidia", RUN+="/usr/bin/nvidia-modprobe -m"
```

Reboot, and run `nvidia-smi` to see if the GPU shows up. It should look like this:

![nvidia-smi output on the host](https://user-images.githubusercontent.com/449075/201356065-7398355f-10dc-4f66-a8c2-eab5802933a0.png)

> **Note:** The screenshot shows driver 510.x. That version is too old for Frigate NVR, so use a newer one; I believe Frigate needs 525.x or higher.

Congrats, Proxmox can now see and use the GPU. Don't get too excited, though; you're not that close yet.

### Find the device numbers

Run:

```bash
ls -l /dev/nvidia*
```

You should get output similar to this:

```text
crw-rw-rw- 1 root root 195, 254 Dec 22 20:51 /dev/nvidia-modeset
crw-rw-rw- 1 root root 243,   0 Dec 22 20:51 /dev/nvidia-uvm
crw-rw-rw- 1 root root 243,   1 Dec 22 20:51 /dev/nvidia-uvm-tools
crw-rw-rw- 1 root root 195,   0 Dec 22 20:51 /dev/nvidia0
crw-rw-rw- 1 root root 195, 255 Dec 22 20:51 /dev/nvidiactl
```

If you don't see those files, something probably got loaded wrong. Go back and make sure you didn't miss a step.

The first number after `root root` is the device's **major number**. In the example above, you need `195` and `243`. Yours may differ (especially the `nvidia-uvm` one).

### Give the container access

Edit the container's config:

```bash
nano /etc/pve/lxc/<id>.conf
```

And paste the following at the bottom, using your major numbers:

```text
# Allow cgroup access
lxc.cgroup2.devices.allow: c 195:* rwm
lxc.cgroup2.devices.allow: c 243:* rwm

# Pass through device files
lxc.mount.entry: /dev/nvidia0 dev/nvidia0 none bind,optional,create=file
lxc.mount.entry: /dev/nvidiactl dev/nvidiactl none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm dev/nvidia-uvm none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-modeset dev/nvidia-modeset none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm-tools dev/nvidia-uvm-tools none bind,optional,create=file
```

Now restart your container, and you've got an NVIDIA GPU in it!

## In the container

Now it gets fun and picky: the container still doesn't have any drivers installed.

Remember the driver you downloaded to your client instead of using `wget`? Now's the time to use it. (If you used `wget`, make sure you use the exact same link.) Copy the `.run` file to `/root` in the container and install it **without** the kernel module:

```bash
chmod +x NVIDIA*.run
./NVIDIA*.run --no-kernel-module
```

This will likely throw errors referencing something like X.Org and libglvnd. Install those:

```bash
apt install -y libglvnd-dev xorg-dev
```

Then re-run the driver installer:

```bash
./NVIDIA*.run --no-kernel-module
```

And reboot the container.

Now run `nvidia-smi` in the container, and you should get the same kind of output as on the host, listing the driver version, CUDA version, utilization, etc.

Congratulations, your GPU is now usable by your LXC.
