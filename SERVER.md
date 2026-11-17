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

### Direct Connection

You can connect direct to the server from the command line in a Linux or Windows terminal.  In Ubuntu distros:

```
ssh root@<server_ip>
```

Once connected you will be prompted for the password which should have been provided by your VPS host.

The first thing to do is change this password to something secure.  First generate a password:

```
gpg --gen-random --armor 1 24 | base64
```

Now change the password (be sure to store this somewhere safe like a secure password manager), entering the new password when prompted:

```
passswd
```

### Connecting via VS Code

You can also connect using VS Code.  Once you are connected you can use it in exactly the same way as you do on your local machine.

1) Install 'Remote-SSH' extension in VS Code.
2) Click "Connect to Host".
3) Add: root@<server_ip>
4) Enter the password provided by your VPS host.

You can then create a new password in the terminal in exactly the same way.

### SSH Key Authentication

For better security / convenience it's worth taking the time to set up key-based authentication.

On your local Linux machine, check that the default key location is available. If this returns id_ed25519 or id_rsa then it probably contains another key.  Check this whenever creating a new key to avoid over-writing anything!:

```
ls ~/.ssh
```

If it doesn't you can run this line then press enter to select the default file location - the key label is just to identify the key later and on the server so it should be identifiable.

Default:
```
ssh-keygen -t ed25519 -C "<key-label>"
```
If default is taken define the filename:
```
ssh-keygen -t ed25519 -C "<key-label>" -f ~/.ssh/id_ed25519_<key-label>
```

You will now be prompted for a passphrase (if you want to use one).  You will be asked for this once per login session.  Leaving it blank avoids this, but only do that if you know your .ssh files are secure.

Copy the public key to the VPS server from your local machine - you will be prompted again for the server password:

Default: 
```
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@<server_ip>
```
Defined Filename:
```
ssh-copy-id -i ~/.ssh/id_ed25519_<key-label>.pub root@<server_ip>
```

You should now be able to log in using the key without being prompted for the main server password.

### Removing Password Access

Once you have SSH key access set up it is possible to switch off password access altogether, for an added layer of security particularly when multiple users have access to the server.  

On the VPS server, first check your security settings:
```
sshd -T | grep -iE "passwordauthentication|kbdinteractiveauthentication|permitrootlogin"
```

Edit the config to change the PasswordAuthentication setting to 'no' and remove any preceding '#', then press CTRL+O to write the changes and CTRL+X to exit.
```
nano /etc/ssh/sshd_config
```

Check for any overriding config files:
```
grep -ri passwordauthentication /etc/ssh/sshd_config.d/
```

If any of these files have the setting to 'yes' then use nano as before on each file to change them to 'no'
```
nano <full-path-from-grep-output>
```

Check the setting - it should now output as 'no'
```
sshd -T | grep -i passwordauthentication
```

Finally test the settings work, then restart the SSH service
```
sshd -t
systemctl restart ssh
```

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

If it is a new server setup, there is a repo with clean templates of everything ready to use as needed.

- Create the backups/configs folder on the server:
    ```
    $WEBAPPS_ROOT/backups/configs
    ```
- Clone the files in the repository to the templates folder:
    ```
    git clone git@github.com:rowlandcoping/vps-templates.git templates
    ```
- the restore scripts can now pull a clean config for anything running on the server from this templates folder.  This is about all you need to get it all up and running, eg:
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



