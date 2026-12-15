# TP-Link Omada Controller

The Omada Controller lets you manage TP-Link Omada access points on your network.

> **Warning: this guide is out of date.** It was written for Omada v4.4 on Debian 10/11. The AdoptOpenJDK repository it uses has been shut down, `apt-key` is deprecated, and current Omada versions need newer Java and MongoDB. Check TP-Link's current Linux install notes on the [Omada download page](https://www.tp-link.com/us/support/download/omada-software-controller/) before following it.

## Install

Create a new Debian LXC, then open its terminal.

Start by installing the prerequisites, Java 8 and MongoDB older than v4:

```bash
apt install gnupg
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8AC3B29174885C03
add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/
```

If `add-apt-repository` gives an error, run `apt install software-properties-common` and try again.

```bash
apt update
apt install adoptopenjdk-8-hotspot
```

Check that you have the right version installed:

```bash
java -version
```

It should output OpenJDK version `1.8.X`. If it doesn't, you probably have another Java installed; select Java 8 with:

```bash
update-alternatives --config java
```

Then download and install MongoDB server:

```bash
wget https://repo.mongodb.org/apt/debian/dists/stretch/mongodb-org/3.6/main/binary-amd64/mongodb-org-server_3.6.23_amd64.deb
dpkg -i mongodb-org-server_3.6.23_amd64.deb
```

Then download and install the Omada SDN Controller, substituting the latest link and version numbers:

```bash
wget https://static.tp-link.com/software/2021/202107/20210701/Omada_SDN_Controller_v4.4.3_linux_x64.deb
dpkg -i Omada_SDN_Controller_v4.4.3_linux_x64.deb
```

Check for errors. Sometimes you need to run:

```bash
apt install curl
apt install jsvc
apt --fix-broken install
```

You should get output that looks like:

```text
==========================
Omada Controller will start up with system boot. You can also control it by [/usr/bin/tpeap].
check omada
Starting Omada Controller. Please wait............................................
Started successfully.
You can visit http://localhost:8088 on this host to manage the wireless network.
========================
```

Now you can visit the WebUI at `http://ipaddr:8088`

## Updating

To update the Omada Controller, first back up your settings. You can do this via the WebUI and save the backup to your computer.

Now uninstall the old version using `dpkg -r` with the package name (as opposed to `dpkg -i` with the `.deb` file used to install). The package is normally called `omadac`; check with `dpkg -l | grep -i omada` if you're not sure.

```bash
dpkg -r omadac
```

It'll take a minute or two to stop the program and start uninstalling. It'll ask if you want to back up the settings. I suggest you do, on top of the WebUI backup.

Now start back at the `wget` command for the new version and `dpkg -i` the newest version. I suggest deleting the old `.deb` once the new version is confirmed working.

When you run the install, it should tell you it detected a backup. Hit "yes" to restore from it.

If it doesn't detect the backup, no problem. Start it up, go to the WebUI, and restore the backup you saved on your computer.
