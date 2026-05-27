# Backups
[Return to Main Directory](README.md)

## Contents

[Using Crontab](#using-crontab)\
[R2 Backup Setup](#r2-backup-setup)\
[R2 Backup Restoration](#r2-backup-restoration)\
[Restoring from local backups](#restoring-from-local-backups)


## Using Crontab
([back to top](#backups))

Where backups are needed throughout this documentation there is a prompt to add a task to crontab - here is a brief overview of what it can do.

### Basic Commands

Edit crontab from the terminal:
```
crontab -e
```
Save current changes ready to commig:
```
Ctrl-o
```
Commit saved changes to crontab:
```
Enter
```
Exit crontab
```
Ctrl-x
```

### Crontab Syntax

Crontab entries take the following format:
```
m h dod mon dow $WEBAPPS_ROOT/scripts/<script_to_run> <script parameters> >> $WEBAPPS_ROOT/logs/cron/<optional_log_file> 2>&1
```

#### Parameters

- m = 0-59, minute past the hour
- h = 0-23, 24h clock (note the server runs on CET)
- dom = 1-31, day of the month
- mon = 1-12, month of the year
- dow = 0-7, where 0 OR 7 is Sunday

#### Additional

- \* = any/every valid value - eg in the day field the task runs every day.
- / = step operator, functions as 'every N units'.  Can be used in any field.
- */ = combined with the step operator, the asterix means starting from the beginning of the valid range.  You can also specify a value here.
- m h dod mon dow [ condition ] && /your/script.sh = can apply a condition using shell before executing the cron task.  

### Examples

- 15 3 * * * = task runs every day at 3:15
- */15 * * * * = task runs every 15 minutes
- 30/15 * * * * = task runs every 15 minutes starting from minute 30 (ie 30, 45)
- 0 0 * * 0 [ $(( $(date +%W) % 2 )) -eq 0 ] && ..... = task runs midnight every other sunday.  Pulls week of year (0-53), checks if it is odd or even using modulo 2 to return 0 or 1, tests if it equals 0 and only runs the script if it is (&& only executes right side if left side succeeds). Handy.

## R2 Backup Setup
([back to top](#backups))

All files on the server should really be backed up in the cloud.  For now the server uses R2 by Cloudflare, an Amazon S3-like service, because of its free tier and integration with existing proxy services. rclone is used to back up and synchronise files via the R2 backup script.

### Create R2 Bucket and API Token

- [Log in](https://dash.cloudflare.com/login) to Cloudflare.
- From the dashboard go to Storage & Databases / R2 Object Storage / Overview then click 'Create Bucket'.  Name it something appropriate - the existing backup is called vps1-backup
- Go back to Overview and at the bottom of the page below 'Account Details' you should see 'API Tokens'.  Click the button on the right that says 'Manage'.
- Click 'Create Account API token', then select 'Object Read & Write'.  
- Where it asks you to 'Specify buckets' check the 'Apply to specific buckets only' radial and select the bucket you just created.
- Click 'Create Accout API Token' and then either keep the next window open or make a note of the Access Key ID and Secret Access Key - please note this is the only chance you will have to view the Secret Access Key.  You will need all of these details to configure rclone.

### Setup rclone

- The first step is to install rclone on the server, then run the config tool:
    ```
    apt install rclone
    rclone config
    ```
- Type 'n' for new remote, then name it r2.
- It will ask you to select a type of storage, pick 'Amazon S3 Compliant Storage Providers' or similar.
- Select Cloudflare from the provider list.
- Select the option to enter credentials manually, then enter your Access Key ID and Secret Access Key when prompted.
- Leave the region blank when prompted.
- When it requests the endpoint paste the account-level S3 endpoint URL.  It is listed beneath the API Token credentials if you still have that page open, or can be found in the Account Details section in the Storage & Databases / R2 Object Storage / Overview tab.
- Hit enter to skip advanced config - rclone should provide a summary of the configuration.  Confirm it's ok, then hit 'q' to quit the config program.
- Finally, test that rclone is working:
    ```
    rclone ls r2:<bucket_name>
    ```
- The test should return empty and without any errors.
- Update crontab and uncomment the line running the r2 backup script.
    ```
    crontab -e
    0 4 * * *  $WEBAPPS_ROOT/scripts/r2-backup.sh
    ```
- In the .env file in the scripts folder, set the bucket name variable to the name of the bucket for the server (this will also be used by the restore script):
    ```
    R2_BACKUP_BUCKET="<bucket_name>"
    ```
## R2 Backup Restoration
([back to top](#backups))

The R2 restore script can be used to restore any or all files to backup folders on the server.  The restore script will restore the files to the 'latest' backup folder or one with today's date, depending on the syntax of that backup.  In the case of databases it will restore to ```<database_name>_backup```.  This provides the data in a format that will work with the restore scripts on the server to get the services back up and running. 

### Running the restore script

- First navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- Run the r2 restore script, which takes the following parameters:
    ```
    r2-restore.sh <service> <folder> <user>
    ```

### Notes on the script

- ```r2-restore.sh```: restores everything
- ```r2-restore.sh <service>```: restores a specific service or config.   This can be mail, wordpress (all sites), the entire configs folder, etc.  It can also be used to specify services within the config folder, eg postfix.
- ```r2-restore.sh <service> <folder>```: If a service has sub-folders - eg a specific wordpress site or database, or a mail domain with mail, or a particular database in the mysql folder then you can specify it here.
- ```r2-restore.sh <service> <folder> <user>```: for mail only, you can select a specific mail user (ie their e-mail address prefix) to restore their mailbox.

## Restoring from Local Backups
([back to top](#backups))

Once data has been restored from R2 (or even if you have the local backups already and want to restore the backup for a specific service) you can run local backup scripts to restore the backups to the live applications or services.

Ensure you are in the scripts folder to begin restoring backups:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```

### Restoring Configs

The restore-config.sh script restores anything in the configs folder apart from nginx - these include postfix, dovecot, postfixadmin, roundcube, imapsync, fail2ban, letsencrypt and crontab:

- ```./restore-config.sh all```: restores everything from the most recent date
- ```./restore-config.sh all yyyymmdd```: restores everything from a specific date
- ```./restore-config.sh all templates```: clean install of all services from templates folder (if on the server).

- ```./restore-config.sh <service>```: restores a specific service
- ```./restore-config.sh <service> yyyymmdd```: restores a particular service from a specific date
- ```./restore-config.sh <service> templates```: clean install of a service from the templates folder

### Restoring Nginx

Nginx has its own restore script:

- ```./restore-nginx.sh```: restores settings from the most recent date
- ```./restore-nginx.sh yyyymmdd```: restores settings from a specific date
- ```./restore-nginx.sh templates```: clean install of nginx from templates folder (if on the server).

### Restoring Mail

You can either restore mailboxes for all mail domains, a particular domain, or a specific user.

- ```./restore-mail.sh```: restores all mailboxes from latest backup.
- ```./restore-mail.sh -d yyyymmdd```: restores all mailboxes from a specific date.
- ```./restore-mail.sh -D <domain_name>```: restores entire domain from latest backup.
- ```./restore-mail.sh -d yyyymmdd -D <domain_name>```: restores entire domain from a specific date.
- ```./restore-mail.sh -u <user_email_address>```: restores mailbox for a specific user.
- ```./restore-mail.sh -d yyyymmdd -u <user_email_address>```: restores mailbox for user from a specific date.

### Restoring a Wordpress site

You can use the wordpress restore script for this.  Please note you will need to restore the related database seperately.

#### Restoring site files

- ```./restore-wordpress.sh <site_folder>```: Restore a wordpress site files from latest
- ```./restore-wordpress.sh <site_folder> yyyymmdd```: Restore a wordpress site files from a specific date

#### Restoring the database

- Create the databse, using values from the .env file in the site folder:
    ```
    ./mysql-create.sh <database_name> <username> <password>
    ```
- Import the database from backup, using values from the .env file.  Note if importing the site files from a specific date the database should use the backup from the same date:\
    ```./mysql-import.sh <database_name>```: Uses latest backup, ie ```<database_name>_backup.sql```\
    ```./mysql-import.sh <database_name> <database_name>_backup_yyyymmdd```: Uses backup from the specified date in the filename.\
    ```./mysql-import.sh <database_name> <external_import>.sql```: Uses specific imported file.

([back to top](#backups))







