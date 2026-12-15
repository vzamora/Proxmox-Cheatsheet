# Flame Dashboard

Flame is a dashboard for your self-hosted apps.

> **I can't recommend this dashboard.** A lot of the packages it's built on are deprecated, and Heimdall and Organizr both run well enough that I recommend those over Flame.
>
> **This guide is incomplete:** it stops after creating the `.env` file and doesn't cover starting Flame or running it as a service.

This guide is compiled from several sources, but mostly the [official wiki page](https://github.com/pawelmalak/flame/wiki/Installation-without-docker).

## Install

Start with a new Debian CT. Update everything and install some prerequisites (this might take some time):

```bash
apt update && apt upgrade -y && apt autoremove -y
apt install -y curl
curl -fsSL https://deb.nodesource.com/setup_16.x | bash -
apt install -y nodejs git
npm install -g npm@8.15.0
```

Now download the source code, `cd` into it, and install its dependencies (this might take some time too):

```bash
cd ~
git clone https://github.com/pawelmalak/flame
cd flame
npm run dev-init
```

The installer seems old, and there will still be plenty of vulnerabilities, but to reduce the number of deprecated packages, run the fix you'll likely be prompted for:

```bash
npm audit fix
```

Build the client, create `data` and `public` directories in the project root, and move everything in `client/build` to `public`:

```bash
cd client
npm run build
mkdir ~/flame/data
mkdir ~/flame/public
mv ~/flame/client/build/* ~/flame/public
```

Now edit the `.env` file in the project root:

```bash
nano ~/flame/.env
```
