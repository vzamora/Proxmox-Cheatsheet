# Docker and Portainer in a VM

Create a new Ubuntu-based VM. I'm using Lubuntu for the lighter-weight desktop; the result is the same.

## Install Docker

Update and install some dependencies:

```bash
sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get autoremove -y
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release
```

Add Docker's GPG key and the Docker repository:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

And now it's time to install Docker!

```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

Add your user to the `docker` group. `$USER` is filled in automatically with your username (everything before the `@` in your terminal prompt):

```bash
sudo usermod -aG docker $USER
```

Check that it installed correctly. You should get output with the version number:

```bash
docker version
```

If you get an error at the bottom like `Got permission denied while trying to connect to the docker daemon socket at unix:...`, check that you're in the right group:

```bash
grep docker /etc/group
```

and look for something like `docker:x:998:yourusername`. As long as that's there, run:

```bash
newgrp docker
```

Now run `docker version` again; you should see a slightly longer output with no error at the bottom.

## Install Portainer

First, create a volume for Portainer's database:

```bash
docker volume create portainer_data
```

Then download and run the Portainer Server container. I'm using the Community Edition:

```bash
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

This will take a while, but it's worth it. Docker looks for the image locally, doesn't find it, downloads it, and runs it.

Now see if Docker has any containers running:

```bash
docker ps
```

You should see `portainer/portainer-ce:latest` listed as a running image.

Now you can log into Portainer from the VM at `https://localhost:9443`, or from another machine at `https://ip.of.the.vm:9443`
