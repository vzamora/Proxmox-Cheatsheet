# Network UPS Tools (NUT)

NUT monitors your UPS over USB and can shut your server down cleanly when the battery runs low. It can also report the UPS status to Home Assistant.

This guide is my combination of [TechnoTim's guide](https://docs.technotim.live/posts/NUT-server-guide/) and [TheSmartHomeBook's guide](https://www.thesmarthomebook.com/2022/09/02/setting-up-monitor-your-ups-proxmox-home-assistant/).

## Host or container?

I'm installing this directly on my Proxmox host. I probably shouldn't, and I should probably use USB passthrough to a container instead, but both guides I found install it on the host, and I've had enough small issues with USB passthrough to CTs that I've gone the basic-but-slightly-riskier route. The good news is that NUT's config all lives in `/etc/nut/`, and NUT is installed via apt, so `apt purge nut nut-client nut-server` should cleanly undo it.

If you want to go the container route, create a new Debian LXC, follow the [USB Passthrough Notes](<../General Proxmox Setup and Notes/USB Passthrough Notes.md>) to give that LXC access to the UPS's USB connection, and then follow along from here.

## Find the UPS

Plug your UPS into your server with its USB cable (typically USB-B to USB-A).

Next, find the device:

```bash
lsusb
```

This should output something like this:

![lsusb output](https://user-images.githubusercontent.com/449075/231248768-16e86d4d-f558-409f-8e4c-dfe776022722.png)

My UPS is on Bus 004, Device 005.

For an initial check that NUT will work, run the following with your bus and device numbers (I'd use `4:5`):

```bash
lsusb -v -s [bus]:[device]
```

You should see output like this:

![lsusb -v output](https://user-images.githubusercontent.com/449075/231249512-88b294b1-f855-4937-b39b-335ba47c2b44.png)

If it looks like that, NUT *should* work fine once installed.

## Install NUT

Update (per usual) and install NUT, NUT client, and NUT server:

```bash
apt update && apt install -y nut nut-client nut-server
```

Now let NUT scan for your UPS:

```bash
nut-scanner -U
```

You're looking for output like this:

![nut-scanner output](https://user-images.githubusercontent.com/449075/231250506-b1c909de-8358-41a1-b2be-ad05d1379375.png)

## Configure NUT

The guides I've linked don't back up the original config files, but I'm going to, just to be sure.

### nut.conf

```bash
cp /etc/nut/nut.conf /etc/nut/nut_backup.conf && cp /etc/nut/ups.conf /etc/nut/ups_backup.conf
nano /etc/nut/nut.conf
```

Change `MODE=none` to:

```ini
MODE=netserver
```

### ups.conf

```bash
nano /etc/nut/ups.conf
```

Paste in the below, replacing the last line with the output you got from `nut-scanner -U` above:

```ini
pollinterval = 15
maxretry = 3

offdelay = 120
ondelay = 240

NOW_PASTE_HERE_YOUR_OUTPUT_FROM_NUT-SCANNER-U
```

The name in square brackets at the top of the `nut-scanner` output (e.g. `[nutdev1]`) is your UPS's name. You can rename it to something friendlier (e.g. `[apc]`); just use the same name everywhere below.

To test, run:

```bash
upsdrvctl start
```

You should get something that looks like this:

![upsdrvctl start output](https://user-images.githubusercontent.com/449075/231256205-14be6a85-c850-4186-ab5c-06e0d297b031.png)

### upsd.conf

Back up `upsd.conf`, create a new one, and paste in the below to get the server listening on the right ports:

```bash
mv /etc/nut/upsd.conf /etc/nut/upsd_backup.conf
nano /etc/nut/upsd.conf
```

```text
LISTEN 0.0.0.0 3493
LISTEN :: 3493
```

### upsd.users

Now set up the users:

```bash
mv /etc/nut/upsd.users /etc/nut/upsd_backup.users
nano /etc/nut/upsd.users
```

Paste in the below, with your own passwords:

```ini
[upsadmin]
password = insert.your.password.here
actions = SET
actions = FSD
instcmds = ALL
upsmon master

[upsuser]
password = insert.your.password.here
upsmon slave
```

> **Note:** NUT 2.8+ prefers `primary`/`secondary` instead of `master`/`slave`. Both work.

### upsmon.conf

Now set up monitoring:

```bash
mv /etc/nut/upsmon.conf /etc/nut/upsmon_backup.conf
nano /etc/nut/upsmon.conf
```

Paste in the below. In the `MONITOR` line, replace `apc` with your UPS's name from `ups.conf`, and use the `upsadmin` password you set above.

```text
RUN_AS_USER root
MONITOR apc@localhost 1 upsadmin insert.your.password.here master

MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h"
NOTIFYCMD /usr/sbin/upssched
POLLFREQ 4
POLLFREQALERT 2
HOSTSYNC 15
DEADTIME 24
MAXAGE 24
POWERDOWNFLAG /etc/killpower

NOTIFYMSG ONLINE "UPS %s on line power"
NOTIFYMSG ONBATT "UPS %s on battery"
NOTIFYMSG LOWBATT "UPS %s battery is low"
NOTIFYMSG FSD "UPS %s: forced shutdown in progress"
NOTIFYMSG COMMOK "Communications with UPS %s established"
NOTIFYMSG COMMBAD "Communications with UPS %s lost"
NOTIFYMSG SHUTDOWN "Auto logout and shutdown proceeding"
NOTIFYMSG REPLBATT "UPS %s battery needs to be replaced"
NOTIFYMSG NOCOMM "UPS %s is unavailable"
NOTIFYMSG NOPARENT "upsmon parent process died - shutdown impossible"

NOTIFYFLAG ONLINE SYSLOG+WALL+EXEC
NOTIFYFLAG ONBATT SYSLOG+WALL+EXEC
NOTIFYFLAG LOWBATT SYSLOG+WALL+EXEC
NOTIFYFLAG FSD SYSLOG+WALL+EXEC
NOTIFYFLAG COMMOK SYSLOG+WALL+EXEC
NOTIFYFLAG COMMBAD SYSLOG+WALL+EXEC
NOTIFYFLAG SHUTDOWN SYSLOG+WALL+EXEC
NOTIFYFLAG REPLBATT SYSLOG+WALL
NOTIFYFLAG NOCOMM SYSLOG+WALL+EXEC
NOTIFYFLAG NOPARENT SYSLOG+WALL

RBWARNTIME 43200
NOCOMMWARNTIME 600

FINALDELAY 5
```

### upssched.conf

Next, set up the scheduling:

```bash
mv /etc/nut/upssched.conf /etc/nut/upssched_backup.conf
nano /etc/nut/upssched.conf
```

And paste in this:

```text
CMDSCRIPT /etc/nut/upssched-cmd
PIPEFN /etc/nut/upssched.pipe
LOCKFN /etc/nut/upssched.lock

AT ONBATT * START-TIMER onbatt 30
AT ONLINE * CANCEL-TIMER onbatt online
AT ONBATT * START-TIMER earlyshutdown 30
AT ONLINE * CANCEL-TIMER earlyshutdown
AT LOWBATT * EXECUTE onbatt
AT COMMBAD * START-TIMER commbad 30
AT COMMOK * CANCEL-TIMER commbad commok
AT NOCOMM * EXECUTE commbad
AT SHUTDOWN * EXECUTE powerdown
```

> **Note:** The `earlyshutdown` timer shuts the server down after **30 seconds** on battery. That's aggressive; raise the number (in seconds) if you'd rather ride out short outages.

### upssched-cmd

Now the script that runs the scheduled commands:

```bash
nano /etc/nut/upssched-cmd
```

Paste this in:

```bash
#!/bin/sh
case $1 in
    onbatt)
        logger -t upssched-cmd "UPS running on battery"
        ;;
    earlyshutdown)
        logger -t upssched-cmd "UPS on battery too long, early shutdown"
        /usr/sbin/upsmon -c fsd
        ;;
    shutdowncritical)
        logger -t upssched-cmd "UPS on battery critical, forced shutdown"
        /usr/sbin/upsmon -c fsd
        ;;
    upsgone)
        logger -t upssched-cmd "UPS has been gone too long, can't reach"
        ;;
    *)
        logger -t upssched-cmd "Unrecognized command: $1"
        ;;
esac
```

Now we're really coming into the final stretch! Make it executable (because why wouldn't we have to?):

```bash
chmod +x /etc/nut/upssched-cmd
```

## Start it up

That's it. Now you can reboot the system, which both guides suggest. Mine is a pain to reboot, so I just run the following commands instead (pause after each `upsdrvctl` command; they take a moment):

```bash
systemctl restart nut-server
systemctl restart nut-client
systemctl restart nut-monitor
upsdrvctl stop
upsdrvctl start
```

Now test that it's working. Use your UPS's name from `ups.conf` (in my case, `nutdev1`):

```bash
upsc [your.ups.name]@localhost
```

You should get a bunch of variable names (`battery.charge`, `battery.charge.low`, `battery.charge.warning`, etc.) with a value for each, and no real failures. If you have any failures, go back and see what happened.

[TechnoTim's Ultimate Guide](https://www.youtube.com/watch?v=vyBP7wpN72c) is absolutely awesome, and worth checking out.

---

## Linking to Home Assistant

Add the **Network UPS Tools (NUT)** integration. When you add it, it will ask for the host address, plus the username and password.

Since I installed NUT on my Proxmox host, `127.0.0.1`/`localhost` is wrong and won't autofill. Use the address of your Proxmox host (or LXC) as the host address.

My username was `upsadmin`, as defined in `/etc/nut/upsd.users`, and the password is what I typed into that file. The port should come filled in as `3493`, which is correct unless you changed it earlier.

![Home Assistant NUT integration](https://user-images.githubusercontent.com/449075/231262501-fcfa8eee-5b92-4040-be0e-d1b9aad8cd8b.png)

That's it. You should now have your UPS in Home Assistant.
