# Docker
[Return to Main Directory](README.md)

The majority of services on this VPS run inside Docker containers.  This architecture has been chosen for a couple of reasons:

1) It makes deployment easy and transferable to any machine.
2) It keeps various applications isolated, enhancing security
3) It means apps can run whatever software versions they require without a virtual environment.

## Contents:

### [Installing Docker](#installing-docker)
### [Basic Docker Commands](#basic-docker-commands)
### [Deploying Applications from Github](#deploying-applications-from-github)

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

## Deploying Applications From Github
([back to top](#contents))