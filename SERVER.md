# Setting up the Server
[Return to Main Directory](README.md)

The VPS is run on an Ubuntu service without any kind of graphical UI.  Most interaction is via the command line so it's important to be able to run basic commands.

## Contents:

[Connecting to the Server](#connecting-to-the-server)\
[Initial Setup](#initial-setup)\
[Basic Server Commands](#basic-server-commands)\
[Utility Commands](#utility-commands)\
[Git Commands](#git-commands)

## Connecting to the Server
([back to top](#setting-up-the-server))

You can connect direct to the server from the command line in a Linux or Windows terminal.  In Ubuntu distros:

```
ssh root@<server_ip>
```
You can also connect using VS Code.  Once you are connected you can use it in exactly the same way as you do on your local machine.

1) Install 'Remote-SSH extension in VS Code.
2) Click "Connect to Host".
3) Add: root@<server_ip>
4) Enter the password your VPS provider gave you.

For better security / convenience it's worth taking the time to set up key-based authentication.  Which I have not done yet.  Watch this space.

## Initial Setup
([back to top](#setting-up-the-server))

The idea of using Docker and Ubuntu in dev is that it's matched in production, so that everything just works.  Here are a few setup steps.

### Directory structure

The directory structure for the server is as follows - this should be set up now and matched in dev replacing opt with your Home folder (ie ~webapps).  Create everything except the scripts folder, as that will be created using git clone later in this section.
```
/opt
    /webapps
        /apps (any web applications)
        /backups (local backups)
        /infrastructure (things like nginx which make it run)
        /logs
        /scripts (bash scripts which control backups/imports/setups/migrations)
        /shared-services (Containers used by apps.  Includes mail and databases)
```

### Setting Webapps Root Directory

Sets this varaible so that whenever a Bash script runs it looks in the right place on your machine.  The scripts won't work without setting this value.

In development:
- open the file:
    ```
    nano ~/.bashrc
    ```
- add to the bottom of the file:
    ```
    export WEBAPPS_ROOT="$HOME/webapps"
    ```
- CTRL-O / Enter / CTRL-X to save and exit the file

In production:
- open the file:
    ```
    nano /root/.bashrc
    ```
- add to the bottom of the file:
    ```
    export WEBAPPS_ROOT="/opt/webapps"
    ```
- CTRL-O / Enter / CTRL-X to save and exit the file

### Create PAT and share it with GitHub

The following is the process based on creating a Personal Access Token which is valid for the root user.  Deploy Keys are per project and might be used for a future stage when auto-deployment is implemented.

- Create an SSH key on the server (in this case we're calling it "vps-deploy")
    ```bash
    ssh-keygen -t ed25519 -C "vps-deploy"
    ```
- Press enter to select default file location, ignore the randomart image.
- Retrieve the key from file and copy the terminal output in its entirety (include ssh-ed25519 at the beginning and the name (vps-deploy) at the end):
    ```bash
    cat ~/.ssh/id_ed25519.pub
    ```    
- In GitHub go to Settings (your account, top right) / SSH and GPG keys / New SSH key
- Paste the key into the window and save.
- Test the key (output should be "Hi username! ...")
    ```
    ssh -T git@github.com
    ```

### Import Scripts

If it is a new server or a new server instance, life will be much better once the Bash scripts for the server have been imported.  From the scripts directory, they will just work.

- Navigate to the root folder
    ```
    cd $WEBAPPS_ROOT
    ```
- Clone the scripts folder from the repository
    ```
    git clone git@github.com:rowlandcoping/vps-scripts.git scripts
    ```
- Make the scripts in the folder executable
    ```
    cd $WEBAPPS_ROOT/scripts
    chmod +x *.sh
    ```

### Import Config Templates

If it is a new server setup, rather than updating with R2 backups there is a repo with clean templates of everything ready to use as needed.

- Create the backups/configs folder on the server:
    ```
    $WEBAPPS_ROOT/backups/configs
    ```
- Clone the files in the repository to the templates folder:
    ```
    git clone git@github.com:rowlandcoping/vps-templates.git templates
    ```
- the restore-configs script in scripts can now pull a clean config for anything (or everything) running on the server from this templates folder.  This is about all you need to get it all up and running.
    ```
    cd $WEBAPPS_ROOT/scripts
    ./restore-config.sh <service> templates
    ```
### Set up Crontab

Crontab runs scheduled jobs, which on this server consists of backing up files, renewing SSL certs with Certbot and updating Cloudflare IPs.  The crontab template already contains basic backups for scripts and configs, as well as other cron tasks which can be uncommented as services are brought online.

- Navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- Run restore-config.sh script to restore the crontab template from the templates folder:
    ```
    ./restore-config.sh crontab templates
    ```
- Open the crontab, then at the top line add the filepath for WEBAPPS_ROOT on the VPS server.  This is essential to ensure backups are picked up from the right location. Note this will be different locally (if using crontab)
    ```
    crontab -e
    WEBAPPS_ROOT=/opt/webapps
    ```

## Basic Server Commands
([back to top](#setting-up-the-server))

List files in the current directory (-a includes hidden files):
```
ls -a
```
Show the current directory:
```
pwd
```
Show disk space:
```
df -h
```
Show memory usage:
```
free -h
```
Show running processes:
```
top
htop
```
Show system info:
```
uname -a
```
Show network info:
```
ip a
```
List all processes:
```
ps aux
```
Show path to program if installed:
```
which <program_name>
```
Show file structure (top level):
```
ls -la
```
Show file structure (directory):
```
ls -la /<directory>
```
Make a script executable:
```
chmod +x <filename>
```
Make all scripts in current folder executable:
```
chmod +x *.sh
```

## Utility Commands
([back to top](#setting-up-the-server))

Create a new secure password:
```
gpg --gen-random --armor 1 24 | base64
```

## Git Commands
([back to top](#setting-up-the-server))

### Create new repo using files from server

- Create an empty repo in GitHub
- Initialise the contents of the folder you're in as a github repository:
    ```bash
    git init
    ```
- Links repo to the current folder:
    ```bash
    git remote add origin https://github.com/<username>/<repo_name>.git
    ```
- Add files to commit queue
    ```bash
    git add .
    ```
- Commit files
    ```bash
    git commit -m "INITIAL COMMIT"
    ```
- Push files to the repo, setting origin for future pushes
    ```bash
    git push -u origin main
    ```

### Clone a repository to a new folder

Navigate to the parent directory (example):
```bash
cd $WEBAPPS_ROOT/apps
```
Clone the repository you want to link to:
```bash
git clone git@github.com:<username>/<repo-name>.git <folder-name>
```

### Basic git commands

Pull down latest repository version (ideally prior to making changes):
```bash
git pull
```
Add uncommitted files to commit queue (. adds everything or a filename adds a specific file):
```bash
git add .(or filename)
```
Commit files and add message:
```bash
git commit -m "<COMMIT_TYPE>: <describe_changes>"
```
Push changes to github:
```bash
git push
```
First push to github, setting the origin for subsequent pushes, or if you're pushing to a new branch.  NB best practice is now to set origin to main.  If you get an error using this, it may mean git init set the branch to something else - in git out of the box it's still set to master.  If running the following command you get an error, follow the step below this to change the branch and try again.
```bash
git push -u origin <origin>
```
Changes default branch of current folder:
```
git branch -m <current_name> <desired_name>
```
Sets global origin default with git init - it's best to set this to main on any new machine (it's best practice and the git default is still master)
```
git config --global init.defaultBranch <your_default>
```

([back to top](#setting-up-the-server))



