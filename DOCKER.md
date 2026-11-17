# Docker
[Return to Main Directory](README.md)

The majority of services on this VPS run inside Docker containers.  This architecture has been chosen for a couple of reasons:

1) It makes deployment easy and transferable to any machine.
2) It keeps various applications isolated, enhancing security
3) It means apps can run whatever software versions they require without a virtual environment.

## Contents:

[Installing Docker](#installing-docker)\
[Basic Docker Commands](#basic-docker-commands)

## Installing Docker
([back to top](#docker))

The following steps are to install Docker on your local machine in Ubuntu distros - this process worked perfectly for Linux Mint.

- update packages:
    ```
    sudo apt update
    ```
- install prerequisites:
    ```
    sudo apt install apt-transport-https ca-certificates curl software-properties-common
    ```
- add Docker's official GPG key:
    ```
    curl -fsSL https://download-docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
    ```
- check Ubuntu version; note the DISTRIB_CODENAME from the result.
    ```
    cat /etc/upstream-release/lsb-release
    ```
- add correct Docker repository (replacing 'codename' with the result from the previous step):
    ```
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu <codename> stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
- install Docker:
    ```
    sudo apt update
    sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
    ```
- add your user to the Docker group (use the name of your system user):
    ```
    sudo usermod -aG docker <user>
    ```
- verify the user has been added (docker should be returned):
    ```
    groups <user>
    ```
- test Docker is working:
    ```
    docker run hello-world
    ```

## Upgrading Docker on the Server

Your VPS may ship with the docker.io Ubuntu version which lags behind latest versions, and the old Python docker-compose v1 which is end-of-life.  It is well worth upgrading before doing anything else - here's how:

### Remove the Ubuntu Packages

```
apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc 2>/dev/null | cut -f1)
```

### Add Docker's apt repo

```
apt update
apt install ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
```

### Install the New Docker Package

```
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Make Sure the Socket and Service are Running

It’s possible the daemon won’t come up after the install (it didn’t for me). This step makes sure the socket and service are enabled and running.

```
systemctl daemon-reload
systemctl enable --now docker.socket docker
systemctl status docker.socket docker --no-pager
```

### Verify it Works

The Docker version should show Docker's build, not "ubuntu"

```
docker --version
docker compose version
docker run --rm hello-world
```

### Troubleshooting

If docker.service has already failed with "no sockets found via socket activation" or "Start request repeated too quickly":

```
systemctl daemon-reload
systemctl reset-failed docker.service docker.socket
systemctl start docker.socket
systemctl start docker
```

If docker.socket itself won’t start, check the following log:

```
journalctl -u docker.socket --no-pager -n 20
```

There are two likely causes:

- **Missing `docker` group:** `getent group docker` prints nothing. Fix with `groupadd --system docker`, then start the socket again.
- **Stale socket file:** the journal complains about `/run/docker.sock`. Remove it with `rm /run/docker.sock` and retry.

Once troubleshooting steps have been followed, try verifying again.

## Basic Docker Commands
([back to top](#docker))


### Global commands

show running containers:
```bash
    docker ps
```
show all images:
```bash
    docker images
```
stop a specific container from running (effectively pauses it):
```bash
    docker stop <container>
```
remove a specific container:
```bash
    docker rm <container>
```
Run a terminal command inside a container:
```bash
    docker exex <container> <command>
```
Open a terminal inside a container (NB use the second option if bash isn't available):
```bash
    docker exex -it <container> /bin/bash
    docker exex -it <container> /bin/sh
```

### Container Actions

 - Note that all docker commands below should be run from the folder containing the docker-compose.yml file.
 - The '-d' flag runs containers in the background - it's included because it means they run indefinitely which is what you want from a web service.  Note that omitting it means you see the logs streaming in the terminal, which can be useful for debugging.

stop all containers defined in the compose file; removes the containers and the network created by compose (volumes/images preserved).  Used for updates.
```bash
    docker compose down
```
start a container (NB if the Docker image doesn't exist this will automatically BUILD it):
```bash
    docker compose up -d
```
restart a container (restart only, doesn't change files (apart from mounted volumes)):
```bash
    docker compose restart
```
re-build container, (if no Dockerfile (all cases) or if updates to docker-compose file, mounted config or .env files (ie most cases)). NB no need for docker compose down:
```bash
    docker compose up -d
```
re-build container, (updates to config or .env files if baked into image (bad practice), adding new packages to Dockerfile, updating COPY/ADD steps, or if the static assets are baked into the image (eg a React app)):
```bash
    docker compose up --build -d
```
force clean re-build (if major version changes, or there is a suspicion of corruption or an error in the image).  Requires image prune afterwards (see next section):
```bash
    docker compose build --no-cache && docker compose up -d
```

### Image management

Docker images can accumulate if there are repeated re-builds (dangling) or the service related to them no longer exists.

remove all dangling images only (leftover untagged images from rebuilds)
```bash
    docker image prune
```
remove all unused images (more aggressive, however in practice any images that were required will be rebuild with docker-compose up)
```bash
    docker image prune -a
```
remove a specific image (can run anywhere)
```bash
    docker rmi <image-name>
```
([back to top](#docker))