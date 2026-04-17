# Docker
[Return to Main Directory](README.md)

The majority of services on this VPS run inside Docker containers.  This architecture has been chosen for a couple of reasons:

1) It makes deployment easy and transferable to any machine.
2) It keeps various applications isolated, enhancing security
3) It means apps can run whatever software versions they require without a virtual environment.

## Contents:

[Installing Docker](#installing-docker)\
[Basic Docker Commands](#basic-docker-commands)\
[Setting up Database Containers on Docker Network](#setting-up-databases-in-docker)

## Installing Docker
([back to top](#contents))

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

## Basic Docker Commands
([back to top](#contents))

Note that in dev the syntax is docker compose but in production the version installed by default uses the older version (docker-compose).  I've used the version that runs on the server for the below (at least until I update it).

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

### Container actions

 - Note that all docker commands below should be run from the folder containing the docker-compose.yml file.
 - The '-d' flag runs containers in the background - it's included because it means they run indefinitely which is what you want from a web service.  Note that omitting it means you see the logs streaming in the terminal, which can be useful for debugging.

stop all containers defined in the compose file; removes the containers and the network created by compose (volumes/images preserved).  Used for updates.
```bash
    docker-compose down
```
start a container (NB if the Docker image doesn't exist this will automatically BUILD it):
```bash
    docker-compose up -d
```
restart a container (restart only, doesn't change files (apart from mounted volumes)):
```bash
    docker-compose restart
```
re-build container, (if no Dockerfile (all cases) or if updates to docker-compose file, mounted config or .env files (ie most cases)). NB no need for docker-compose down:
```bash
    docker-compose up -d
```
re-build container, (updates to config or .env files if baked into image (bad practice), adding new packages to Dockerfile, updating COPY/ADD steps, or if the static assets are baked into the image (eg a React app)):
```bash
    docker-compose up --build -d
```
force clean re-build (if major version changes, or there is a suspicion of corruption or an error in the image).  requires image prune afterwards (see next section):
```bash
    docker-compose build --no-cache && docker-compose up -d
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