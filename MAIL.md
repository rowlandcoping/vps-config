# Postfix Mail Server
[Return to Main Directory](README.md)

The Postfix mail server handles all mail relay on hosted sites; it also enables personal mailboxes and gmail forwarding.  It is also possible to migrate entire gmail or Workspace mailboxes to the mailserver.

## Contents

[Setting up the Mailserver](#setting-up-the-mailserver)\
[Adding a new domain](#adding-a-new-domain)\
[Adding a new mail user](#adding-a-new-mail-user)\
[Adding mail relay for sub-domains](#adding-mail-relay-for-sub-domains)\
[Gmail forwarding](#gmail-forwarding)\
[Migrating from Gmail](#)\
[Migrating to Workspace](#)\
[Workspace setup guides](#)

## Setting up the Mailserver
([back to top](#postfix-mail-server))

This covers setting up the mailserver on a new VPS, ie disaster recovery or a dedicated server, using existing config files and file structures.

### Postfixadmin Setup


- Navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- If you are restoring an existing server please follow the [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) guide first. For a clean setup you want to use the templates backup folder when you run the restore script:
    ```
    ./restore-config postfixadmin
    ./restore-config postfixadmin templates
    ```    
- If it is a clean install you need to create a .env file in the postfixadmin folder with the following values, which will be picked up by the config.local.php file.  NB - this contains .env settings for the entire mail application, not just postfixadmin.  NNB the mailserver_domain controls all mail sent via the postfix server instance even if other domains on the same server use it.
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
- In the terminal (assuming you're still in scripts) create the mailserver database using values from the .env file.
    ```
    ./mysql-create.sh <mailserver_database_name> <mailserver_database_user> <mailserver_database_password>
    ```
- Spin up the container for the postfixadmin server:
    ```
    cd $WEBAPPS_ROOT/shared-services/postfixadmin
    docker-compose up -d
    ```
- Set up an endpoint by following the steps in the [Deployment Guide](DEPLOY.md) from [Nginx Configuration Files](DEPLOY.md#nginx-configuration-files) onwards.
- Once you can access the endpoint, go to <postfixadminurl>/setup.php> and enter the POSTFIXADMIN_SETUP_PASSWORD to set up a superuser.
- From this point you will be able to log into postfixadmin to add domains or e-mail users and reset passowrds, etc.

### Postfix Setup

- Navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- If you are restoring an existing server please follow the [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) guide first. For a clean setup you want to use the templates backup folder when you run the restore script:
    ```
    ./restore-config postfix
    ./restore-config postfix templates
    ```  
- Create a .env file symlinked to the .env file in postfixadmin (enables use of variables in docker-compose):
    ```
    ln -s $WEBAPPS_ROOT/shared-services/postfixadmin/.env $WEBAPPS_ROOT/shared-services/postfix/.env
    ```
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
- Finally add an nginx .conf file to ensure traffic to the mail. sub-domain isn't resolved to deter attackers, using [this template](templates/mail.template.conf). This assumes there is an app at the main domain, if not simply choose a distinct name or settle for mail.conf:
    ```
    $WEBAPPS_ROOT/infrastructure/nginx/conf.d/mail_<mailserver-app-folder-name>.conf
    ```
- Test the settings then restart nginx from inside the container:
    ```
    docker exec <nginx_container_name> nginx -t
    docker exec <nginx_container_name> nginx -s reload
    ```

### Dovecot Setup

- Navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- If you are restoring an existing server please follow the [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) guide first. For a clean setup you want to use the templates backup folder when you run the restore script:
    ```
    ./restore-config dovecot
    ./restore-config dovecot templates
    ```
- Create .env file symlinked to the .env file in postfixadmin (pulls in MAIL_HOST to docker-compose):
    ```
    ln -s $WEBAPPS_ROOT/shared-services/postfixadmin/.env $WEBAPPS_ROOT/shared-services/dovecot/.env
    ```
- In config/dovecot.conf open the file and update the 'MySQL connection' section with the database credentials from the .env file:
    ```conf
    mysql shared-mysql {
        host = shared-mysql
        user = mailuser
        password = MYSQL_PASSWORD
        dbname = mailserver
    }
    ```
- Spin up the container.
    ```
    docker-compose up -d
    ```

### Roundcube Setup

- Navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- If you are restoring an existing server please follow the [R2 Backup restoration](BACKUPS.md#r2-backup-restoration) guide first. For a clean setup you want to use the templates backup folder when you run the restore script:
    ```
    ./restore-config roundcube
    ./restore-config roundcube templates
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
- Still in the scripts, create the Roudcube database using values from the .env file.
    ```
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
- Once the mailserver is all set up, if it's a clean install go into crontab and uncomment the lines to backup the mailserver folders and databases.
    ```
    10 3 * * * /opt/webapps/scripts/backup-mail.sh
    5 3 * * * /opt/webapps/scripts/mysql-backup.sh mailserver >> /opt/webapps/logs/cron/db-backups.log 2>&1
    5 3 * * * /opt/webapps/scripts/mysql-backup.sh roundcube >> /opt/webapps/logs/cron/db-backups.log 2>&1
    ```

### SSL certificatation

NB if a mailserver is being restored from backups then the certs should already be in place.  Only follow this step if it is a new server.

- To create an SSL certificate for a new mailserver with Let's Encrypt follow [this guide](OTHER.md#lets-encrypt).
- Restart the containers to ensure the certificates are picked up:
    ```
    docker restart mail-postfix mail-dovecot
    ```

## Adding a new domain
([back to top](#postfix-mail-server))

Adding a domain to the mailserver enables mailboxes to be added to the domain - it is also essential to enable mail handling within an app, such as password reset functionality. These are instructions for adding a pre-existing domain on the VPS to the mailserver.  In order to set up a brand new domain start [here](DEPLOY.md#setting-up-nameservers).

- Navigate to the scripts folder on the server and run the add domain script
    ```
    cd $WEBAPPS_ROOT/scripts
    ./postfix-add-domain.sh <domain>
    ```
- The script outputs the next steps in the console which makes it easy to follow, however keep the terminal open as you proceed to the following stages as it contains the DKIM key you require on Cloudflare. 
- First up log in to postfixadmin and add the domain there (Domain List/New Domain)
- [Log in](https://dash.cloudflare.com/login) to Cloudflare, then navigate to the domain and select DNS before adding the various DNS records.
- Add DKIM key, pasting and formatting the DKIM key outputted by the add domain script (ensuring everything is fully enclosed by a single set of double quotes and removing any additional ones) as DKIM_key:
    ```
    Type: TXT
    Name: default._domainkey
    TTL: Auto
    Content: <DKIM_key>
- Add the SPF key, pasting the value outputted by the script as SPF_content (ensure it is enclosed by double quotes).  NB this value will include the ip of whatever server the script was run on:
    ```
    Type: TXT
    Name: @
    TTL: Auto
    Content: <SPF_content>
    ```
- Add the DMARC record:
    ```
    Type: TXT
    Name: _dmarc
    TTL: Auto
    Content: "Value: v=DMARC1; p=none"
    ```
- For anything other than the main mailserver domain (this is added at setup) you will also need to add an MX record.  Once again post in content the value outputted by the script as MX_server
    ```
    Type: MX
    Name: @
    Mail Server: <MX_server>
    TTL: Auto
    Priority: 10
    ```
- Whilst the mail will work at this point, in order to provide webmail access and enable users to change from the password they are initially given, we will need to provide Roundcube access.
- Still in the Cloudflare DNS settings, add a new A record for the webmail sub-domain, which we will point at the Roundcube instance:
    ```
    Type: A
    Name: webmail
    IPv4 address: <Server IP>
    Proxy status: Proxied
    TTL: Auto
    ```
- Back on the server, add a new .conf file in the nginx/conf.d folder, based on [this template](templates/webmail.template.conf) (remove any comments after updating). It should be named the same as the main .conf file for the domain, with a mail_ prefix.  Note if this is for the main domain, simply add it to the existing .conf file beneath the current content.
    ```
    $WEBAPPS_ROOT/infrastructure/nginx/conf.d/mail_<conffile-name>.conf
    ```
- Test the settings then restart nginx from inside the container:
    ```
    docker exec <nginx_container_name> nginx -t
    docker exec <nginx_container_name> nginx -s reload
    ```

## Adding a new mail user
([back to top](#postfix-mail-server))

- Ensure you have received the user's details - these include the mailbox they want at the domain, and a recovery e-mail where they can receive their password.
- Generate a random password (leave the terminal output open - you will need this):
    ```
    gpg --gen-random --armor 1 24 | base64
    ```
- Log into postfixadmin and add the mail user - include whatever constraints are agreed with the client/user and use the password generated at the prior step (Domain List/Domain List/select domain/Add Mailbox)
- Send the password and e-mail address to the user's recovery e-mail along with instructions of how to change it in Roundcube - use [this template]().

## Adding mail relay for sub-domains
([back to top](#postfix-mail-server))

Sub-domains can be set up to use the parent domain as a relay.  This is essential for making things like password reset in Wordpress work.  Note that for Wordpress sites specifically the setup scripts already configure Wordpress to work with these settings.

- For this to work at all the parent domain has to be set up on the mailserver - use [this guide](#adding-a-new-domain) first if that isn't the case.
- [Log in](https://dash.cloudflare.com/login) to Cloudflare, then navigate to the domain and select DNS before adding a new SPF record fo the sub-domain:
    ```
    Type: TXT
    Name: <sub-domain>
    TTL: Auto
    Content: "v=spf1 include:<domain> ~all"
- In the postfix/config folder, add the sub-domain to the SIGNING TABLE (this points it at the DKIM key for the parent)
    ```
    $WEBAPPS_ROOT/shared-services/postfix/config/SigningTable
    *@<sub-domain>.<domain> default._domainkey.<domain>
    ```
- Restart postfix for the changes to take effect:
    ```
    docker-compose down && docker-compose up -d
    ```
    
## Gmail Forwarding
([back to top](#postfix-mail-server))

Note to tomorrow self - check how gmail forwarding affects an apps functionlity, eg password reset.  I feel like it shouldn't but you know.

Another note to tomorrow self - when setting up forwarding check how Cloudflare settings interacts with exiting MX / SPF records.


([back to top](#postfix-mail-server))




