# LXC Updater (CronTab)

How to create an automated script that updates all of your LXC containers daily at 2:00 AM.

## Create the script

In your Proxmox host console, create a new bash file named `autoupdate.sh`:

```bash
nano /opt/autoupdate.sh
```

Copy/paste in the code below. It'll start any stopped containers, update them, and then shut them down again. Containers that are already running get updated and left on.

```bash
#!/bin/bash
# update all containers

# list of container ids we need to iterate through
containers=$(/usr/sbin/pct list | tail -n +2 | cut -f1 -d' ')

function update_container() {
  container=$1
  echo "[Info] Updating $container"
  # to chain commands within one exec we will need to wrap them in bash
  /usr/sbin/pct exec $container -- bash -c "apt update && apt upgrade -y && apt autoremove -y"
}

for container in $containers
do
  status=`/usr/sbin/pct status $container`
  if [ "$status" == "status: stopped" ]; then
    echo [Info] Starting $container
    /usr/sbin/pct start $container
    echo [Info] Sleeping 5 seconds
    sleep 5
    update_container $container
    echo [Info] Shutting down $container
    /usr/sbin/pct shutdown $container &
  elif [ "$status" == "status: running" ]; then
    update_container $container
  fi
done; wait
```

Use `Ctrl+X`, `Y`, and `Enter` to save and exit nano.

Optionally, run it once and watch it to make sure it works:

```bash
/bin/bash /opt/autoupdate.sh
```

> **Note:** The script assumes every container is Debian/Ubuntu based (it uses `apt`). Containers based on other distros will just show an error and be skipped.

## Schedule it

Still in your Proxmox host console, open your cron jobs file. Select `nano` if it asks.

```bash
crontab -e
```

At the bottom, add a new line that says:

```text
0 2 * * * /bin/bash /opt/autoupdate.sh
```

Then use `Ctrl+X`, `Y`, and `Enter` to save and exit. You're all set.

To change when your system updates, [crontab.guru](https://crontab.guru) is a great site to help build the line in your `crontab -e` file.
