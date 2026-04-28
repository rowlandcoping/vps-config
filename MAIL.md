# Postfix Mail Server

The Postfix mail server handles all mail relay on hosted sites; it also enables personal mailboxes and gmail forwarding.  It is also possible to migrate entire gmail or Workspace mailboxes to the mailserver.

## Contents

[Setting up the Mailserver](#setting-up-the-mailserver)\
[Adding a new domain](#)\
[Adding mail relay for sub-domains](#)\
[Gmail forwarding](#)\
[Migrating from Gmail](#)\
[Migrating to Workspace](#)\
[Workspace setup guides](#)

## Setting up the Mailserver

This covers setting up the mailserver on a new VPS, ie disaster recovery or a dedicated server, using existing config files and file structures.

### Postfixadmin Setup

- Copy the docker-compose.yml and config.local files from the postfixadmin backup either on the local VPS or the R2 backup (see [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) for more detail) to the following folder:
    ```
    $WEBAPPS_ROOT/shared-services/postfixadmin
    ```
- In the same folder create a .env file with the following values, which will be picked up by the config.local.php file you just copied.  NB - this contains .env settings for the entire mail application, not just postfixadmin.  NNB the mailserver_domain controls all mail sent via the postfix server instance even if other domains on the same server use it.
    ```
    MYSQL_HOST=shared-mysql
    MYSQL_DB=<mailserver_database_name>
    MYSQL_USER=<mailserver_database_user>
    MYSQL_PASSWORD=<mailserver_database_password>
    MAIL_SERVER=mail-postfix
    MAIL_HOST=mail.<mailserver_domain>
    MAIL_ORIGIN=<mailserver_domain>
    ADMIN_EMAIL=<admin_email_address>
    ADMIN_EMAIL_FROM=<admin_email_address_from>
    POSTFIXADMIN_SETUP_PASSWORD=<postfix_setup_password>
    ```
- Navigate to the scripts folder on the server and create the mailserver database using values from the .env file.
    ```
    cd $WEBAPPS_ROOT/scripts
    ./mysql-create.sh <mailserver_database_name> <mailserver_database_user> <mailserver_database_password>
    ```
- Spin up the container from the postfixadmin server:
    ```
    docker-compose up -d
    ```
- Set up an endpoint by following the steps in the [Deployment Guide](DEPLOY.md) from [Nginx Configuration Files](DEPLOY.md#nginx-configuration-files) onwards.
- Once you can access the endpoint, go to <postfixadminurl>/setup.php> and enter the POSTFIXADMIN_SETUP_PASSWORD to set up a superuser.
- From this point you will be able to log into postfixadmin to add domains or e-mail users and reset passowrds, etc.

### Postfix Setup

- Copy the config folder, dkim folder, docker-compose.yml file and Dockerfile from an existing backup (see [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) or use local/VPS backup) to the following folder:
    ```
    $WEBAPPS_ROOT/shared-services/postfix
    ```
- Create .env file symlinked to the .env file in postfixadmin (enables use of variables in docker-compose):
    ```
    ln -s $WEBAPPS_ROOT/shared-services/postfixadmin/.env $WEBAPPS_ROOT/shared-services/postfix/.env
    ```
- For a fresh server, remove the contents of the KeyTable and SigningTable files in config:
    ```
    $WEBAPPS_ROOT/shared-services/postfix/config/KeyTable
    $WEBAPPS_ROOT/shared-services/postfix/config/SigningTable
    ```
- For a fresh server, open TrustedHosts in config, and remove everything apart from 127.0.0.1 and localhost.
- On a new server remove any files in the dkim folder.
- Build the container - all the details required are included in the .env file we set up previously:
    ```
    docker-compose up -d
    ```
- [Log in](https://dash.cloudflare.com/login) to Cloudflare, then navigate to the parent domain for the mail server and select DNS.
- Add an MX record for the host, pointing to the mail server. 
    ```
    Type: MX
    Name: @
    Mail Server: mail.<mailserver_domain>
    TTL: auto
    Priority: 10
    ```

### Dovecot Setup

- Copy the config folder and docker-compose.yml file from an existing backup (see [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) or use local/VPS backup) to the following folder:
    ```
    $WEBAPPS_ROOT/shared-services/dovecot
    ```
- Create .env file symlinked to the .env file in postfixadmin (enables use of variables in docker-compose):
    ```
    ln -s $WEBAPPS_ROOT/shared-services/postfixadmin/.env $WEBAPPS_ROOT/shared-services/dovecot/.env
    ```
- In config/dovecot.conf open the file and update the 'MySQL connection' section with the database credentials from the .env file:
    ```conf
    mysql shared-mysql {
        host = MYSQL_HOST
        user = MYSQL_USER
        password = MYSQL_PASSWORD
        dbname = MYSQL_DB
    }
    ```
- Spin up the container.
    ```
    docker-compose up -d
    ```

### Roundcube Setup

- Copy the config folder and docker-compose.yml file from an existing backup (see [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) or use local/VPS backup) to the following folder:
    ```
    $WEBAPPS_ROOT/shared-services/roundcube
    ```
- Roundcube sets up its own database to store various things regarding the install, so create a .env in the directory and set up the following values (you only need to change the password/des key really, apart from in the unlikely case you are running multiple instances on the same server):
    ```
    ROUNDCUBE_DB_HOST=shared-mysql
    ROUNDCUBE_DB_NAME=roundcube
    ROUNDCUBE_DB_USER=roundcube_user
    ROUNDCUBE_DB_PASS=<roundcube_password>
    ROUNDCUBE_DES_KEY=<roundcube_des_key>
    ROUNDCUBE_HOSTNAME=mail-dovecot
    ```
- Navigate to the scripts folder on the server and create the Roudcube database using values from the .env file.
    ```
    cd $WEBAPPS_ROOT/scripts
    ./mysql-create.sh roundcube roundcube_user <roundcube_password>
    ```
- Roundcube will also have the ability to change password setup, which is essential for user onboarding.  This means that it needs access to the main mail database.  In config/password.inc.php, update the following line with the correct database url using values from the .env in postfixadmin:
    ```
    $config['password_db_dsn'] = 'mysql://<MYSQL_USER>:<MYSQL_PASSWORD>@<MYSQL_HOST>/<MYSQL_DB>';
    ```
- Spin up Roundcube - onboarded domains will now be able to access webmail once an endpoint has been created for them:
    ```
    docker-compose up -d
    ```

### SSL certificatation

NB if a mailserver is being restored from backups then the certs should already be in place.  Only follow this step if it is a new server.

- To create an SSL certificate for a new mailserver with Let's Encrypt follow [this guide](OTHER.md#lets-encrypt).
- Restart the containers to ensure the certificates are picked up:
    ```
    docker restart mail-postfix mail-dovecot
    ```




