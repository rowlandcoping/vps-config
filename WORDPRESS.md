# Wordpress
[Return to Main Directory](README.md)

Wordpress sites generally have minimal changes between dev and production so it makes sense to build and test in development before deploying to the server.  Due to the volume of files and their dynamic nature it also makes no sense deploying from Github.  As such Wordpress sites are deployed direct to production (or staging) from dev and then backed up daily.

## Contents:

[Creating a new Wordpress Site on the Server](#creating-a-new-wordpress-site-on-the-server)\
[Creating a new Wordpress Site Locally](#creating-a-new-wordpress-site-locally)\
[Exporting a Wordpress Site](#exporting-a-wordpress-site)\
[Importing a Wordpress Site](#importing-a-wordpress-site)\
[Migrating to the Server](#migrating-to-the-server)


## Creating a new Wordpress Site on the Server
([back to top](#wordpress))

Most of this guide was created with the intention Wordpress would be set up like any other site, ie developed locally then deployed on the server when ready.  Given Wordpress is effectively a cloud platform and all the development work takes place within the application itself, this seems unnecessary.  

It is a lot simpler and more practical to deploy to the server on a staging sub-domain, then move the site to its own domain as and when it's required.  I've left the local deployment instructaionds in place because it's useful to have, but this is (mcuh streamlined) best practice going forward.

Note the first steps are identical but I've added them in full here anyhow.

### Set up the site

- Create the site directory on your server in the apps folder.
    ```
    $WEBAPPS_ROOT/apps/<site_name>
    ```
- Create the .env file in the site directory (see the [.env template](templates/.env.example.wordpress) for wordpress) and then populate it.  See [Utility Commands](SERVER.md#utility-commands) for the command to create a secure password.  Note the database name and user should be unique to other databases in mysql so it's recommended to base them on the site name.  To find the WP_DB_PREFIX in an imported site search wp-config for '$table_prefix' and paste in the result.  For newly created sites this value is always 'wp_'.
NB both database and user names cannot contain hyphens, SQL does not like this.
    ```
    WP_DB_NAME=<site_name>
    WP_DB_USER=<database_name>_user
    WP_DB_PASSWORD=<secure_password>
    WP_DB_HOST=shared-mysql:3306
    WP_DB_PREFIX=<table_prefix>
    ```
- Create the docker-compose.yml file in the folder using [this template](templates/docker-compose_template_wp_prod.yml).

### Create the Database

- Navigate to the scripts directory
    ```
    $WEBAPPS_ROOT/scripts
    ```
- Run the mysql-create.sh script using the values from the .env file you just created
    ```
    ./mysql-create.sh <WP_DB_NAME> <WP_DB_USER> <WP_DB_PASSWORD>
    ```

### Spin up the Site

In the site directory, start the container:
    ```
    docker compose up -d
    ```

### Set up a Sub-Domain for staging

Before the site can be initialised it needs a url to sit on.  When naming the sub-domain I recommend using the name of the project as the sub-domain for clarity, but equally if you want to secure the sub-domain randomly generated alphanumeric sub-domains might be better so that nobody can stumble upon them.


 - Decide what domain you are staging the site on and an appropriate sub-domain in the format:
    ```
    <subdomain>.<domain>
    ```
 - Go to nginx folder and create conf file for the sub-domain in the conf.d folder, using [this template](templates/nginx_template.conf) and entering the sub-domain you have chosen.
 - Test nginx settings then restart if they work
    ```
    docker exec <nginx_container_name> nginx -t
    docker exec <nginx_container_name> nginx -s reload
    ```
 - Log in to CloudFlare and add a new A record for the sub-domain
    ```
    Type: A
    Name: <subdomain>
    IPv4 address: <server_IP>
    Proxy status: Proxied
    ```

### Initialise the Site

Visit the newly created sub-domain to initialise the site and set up a user.  At this point Wordpress will download all its config files enabling you to take the next step.

- Navigate to the scripts folder, then run the setup script.
    ```
    $WEBAPPS_ROOT/scripts
    ./setup-wp.sh <site_folder>
    ```
- This is an optional step, but essential if you want full functionality (eg password reset).  Whilst mail will send at this point, it lands in spam unless the domain is added to postfix.  In order to do this add the following to the SigningTable file in postfix/config:
    ```
    *@<subdomain>.<domain> default._domainkey.<domain>
    ```
NB: This step will only work if mail is configured on the parent domain.  If it isn't do [this first](MAIL.md#adding-a-new-domain).

## Creating a new Wordpress Site Locally
([back to top](#wordpress))

These are the steps to follow setting up Wordpress initially on your local machine, should you wish to for whatever reason.

### Set up the site

- Create the site directory on your local machine - it should mirror the directory structure of the server.
    ```
    $WEBAPPS_ROOT/apps/<site_name>
    ```
- Create the .env file in the site directory (see the [.env template](templates/.env.example.wordpress) for wordpress) and then populate it.  See [Utility Commands](SERVER.md#utility-commands) for the command to create a secure password.  Note the database name and user should be unique to other databases in mysql so it's recommended to base them on the site name.  To find the WP_DB_PREFIX in an imported site search wp-config for '$table_prefix' and paste in the result.  For newly created sites this value is always 'wp_'.
NB both database and user names cannot contain hyphens, SQL does not like this.
    ```
    WP_DB_NAME=<site_name>
    WP_DB_USER=<database_name>_user
    WP_DB_PASSWORD=<secure_password>
    WP_DB_HOST=shared-mysql:3306
    WP_DB_PREFIX=<table_prefix>
    WP_PORT=<next_available_port>
    ```
- Create the docker-compose.yml file in the folder using [this template](templates/docker-compose_template_wp_dev.yml).  Please note this is the dev template which exposes the port designated above.

### Create the Database

- Navigate to the scripts directory
    ```
    $WEBAPPS_ROOT/scripts
    ```
- Run the mysql-create.sh script using the values from the .env file you just created
    ```
    ./mysql-create.sh <WP_DB_NAME> <WP_DB_USER> <WP_DB_PASSWORD>
    ```

### Initialise the Site

- Navigate to the site folder
    ```bash
    $WEBAPPS_ROOT/apps/<site_name>
    ```
- Build the container with the docker-compose.yml file
    ```bash
    docker compose up -d
    ```
- Open the port the site is running on in a browser and complete the setup steps.
    ```bash
    localhost:<WP_PORT>
    ```
- Navigate back to the scripts folder.
    ```bash
    $WEBAPPS_ROOT/scripts
    ```
- Run the setup script (setup-wp.sh). Note this script needs to run after site initialisation because it requires wp-config to exist.
    ```bash
    ./setup-wp.sh <site_name>
    ```
- Run the update urls script to work with the localhost setup
    ```bash
    ./wordpress-update-urls.sh <site_name> http://localhost:<WP_PORT>
    ```

At this point the site is ready to continue development on the local machine.

## Exporting a Wordpress Site
([back to top](#wordpress))

Wordpress sites are hosted in a variety of ways, some easier than others to get hold of data. 

### VPS

If it is hosted on a VPS (most likely by a 3rd party) this will need to be co-ordinated with the host - VPS setups vary greatly.

### Shared Hosting

Shared Hosting will normally provide access to cpanel or similar which makes database export much easier. For hosts with access to CPanel the process would look something like this, but keep in mind it may vary.  If it's a 3rd party hosting you might need to rely on them to provide the files.

- Enable SSH access in CPanel (Security/SSH Access/Enable)
- Open the CPanel terminal (Advanced/Terminal)
- If they are not provided then grab the DB credentials from wp-config.php (NB this will usually be in 'public_html' if only a single site is hosted - check first):
    ```bash
    cat ~<wordpress_folder>/wp-config.php
    ```
- Note the DB_NAME, DB_USER and DB_PASSWORD then dump the database to the same folder (we'll pull this whole folder via FTP):
    ```bash
    mysqldump -u DB_USER -p DB_NAME > ~<wordpress_folder>/dump.sql
    ```
- Export the whole folder to your local machine.  If you are able to get access, this is a simple matter using FileZilla.   Or if not request the files from whoever runs the shared host, it should be trivial. It may be they an set you up as a user just to do this. My settings for NameCheap:
    ```
    Protocol: FTP
    Host: <Host_IP>
    User: <username>
    Password: <password>
    ```

### Managed Wordpress Host

These organisations vary but generally they will provide SFTP for files, and phpmyadmin or WP-CLI to export databases.  Examples include WP Engine, Kinsta, etc.

### wordpress.com Business/Commercial Tier

The higher tier wordpress.com services now work in the same way as a managed host, offering SFTP file access and phpmyadmin to export the database.

### wordpress.com lower tiers/Squarespace

There is much more manual process involved here - all that is provided is a WXR export (essentially an XML file) which provides any posts or related images.  It is then up to you to re-create any styling or formatting on the new site.

- Create a new Wordpress site [using the guide above](#creating-a-new-wordpress-site).
- On the existing site, go to tools/export/all content/Download Export File
- Go to the new site, go to import/install wordpress importer/run importer and select the XML file you just downloaded.
- Tick 'download and import file attachments' to also import images.
- From this point you are on your own, setting up the theme and formatting to match the original site.

NB if you also want to export the media files seperately, go to tools/export media files/Download to retrieve them all.

## Importing a Wordpress Site
([back to top](#wordpress))

This guide assumes you have the access to a 'wordpress' folder with all the site contents, as well as a sql file with the related database.  It also assumes that the site owner has set you up with an admin login on the site itself.

- Follow the same steps as for creating a new site to [set up the site](#set-up-the-site) and [create the database](#create-the-database)
- Copy the wordpress folder into the site folder (or transfer it directly via FTP or SFTP) - path below:
    ```bash
    $WEBAPPS_ROOT/apps/<site_folder>/wordpress
    ```
- Create a folder for the site in backups and save the .sql file there.  The path and naming convention is outlined below, where the database_name matches that in the .env file.
    ```bash
    $WEBAPPS_ROOT/backups/mysql/<database_name>/<database_name>_backup.sql
    ```
- Navigate to the scripts folder and run the database import script. NB if using the naming convention above that file will automatically be imported, otherwise specify the name of the backup file.
    ```bash
    cd $WEBAPPS_ROOT/scripts
    ./mysql-import.sh <database_name>
    ```
- Run the update script to update permissions, enable password reset functionality and set the existing wp-config file to run with Docker and the .env settings created earlier.
    ```bash
    ./update-wp-config.sh <site_folder>
    ```
- Run the update urls script to set any hardcoded urls in the database to the location of the site.  In dev this will be based on the port number you are running the container in, set in the .env file.
    ```bash
    ./wordpress-update-urls.sh <site_name> http://localhost:<WP_PORT>
    ```
- Rename the .htaccess file in the wordpress folder as .htaccess.bak - it's best with Docker to use a clean one to avoid any issues but you may need some of the re-write rules from the existing one.
    ```bash
    $WEBAPPS_ROOT/apps/<site_folder>/wordpress/.htaccess.bak
    ```
- Copy one of these clean .htaccess templates to the folder to replace the old one. Use either the [minimal template](templates/.htaccess.wordpress.minimal) (default with a new site) or this [full template](templates/.htaccess.wordpress.full) as starting points - both of these will work with any site.
    ```bash
    $WEBAPPS_ROOT/apps/<site_folder>/wordpress/.htaccess
    ```
- Navigate back to the site folder, start the container then test to ensure it's working on the designated port.  Note that all wp-admin logins will remain unchanged.
    ```bash
    docker compose up -d
    ```
- If you need to create a new admin user for yourself it's possible to do this with the add-admin script.  First navigate to scripts, then run the script passing user name, password and e-mail as well as the site you want it added to:
    ```bash
    cd $WEBAPPS_ROOT/scripts
    ./wordpress-add-admin.sh <site_name> <username> <password> <email>
    ```
- Once the container is running and you are able to log in, remove any spurious plugins - for example anything to do with caching (eg litespeed - this is handled by Cloudflare) or backups (this is handled on the server).
- If necessary you can then go to settings/permalinks in order to re-create any missing re-write rules.

## Migrating to the Server
([back to top](#wordpress))

- On your local machine, navigate to the scripts folder, then back up the database using the database backup script (see .env file for the WP_DB_NAME):
    ```bash
    cd $WEBAPPS_ROOT/scripts
    ./mysql-backup.sh <WP_DB_NAME>
    ```
- ensure you are connected to the VPS server via SFTP.  In Filezilla (the password is what you use to connect via SSH):
    ```
    Protocol: SFTP - SSH File Transfer Protocol
    Host: <VPS_IP>
    Logon Type: Normal
    User: root
    Password: <VPS_password>
    ```
- On the server create an app folder and database backup folder (the WP_DB_NAME is in the .env file) for the site to be imported, matching what is already on the dev server:
    ```bash
    $WEBAPPS_ROOT/apps/<site_name>
    $WEBAPPS_ROOT/backups/mysql/<WP_DB_NAME>
    ```
- transfer the local database backup file to the database backup folder you just created on the VPS Server, ie the following file:
    ```bash
    ~/backups/mysql/<WP_DB_NAME>_backup.sql
    ```
- transfer the site foler on your local machine to the site folder on the VPS server. This may take 10 minutes or so, and is the following folder:
    ```bash
    ~/apps/<site_name>/
    ```
- Once the transfer is complete, for security reasons you may want to update the password in the .env file to a different one for production.  You can find the command to create a new one [here](SERVER.md#utility-commands).
- In docker-compose.yml on the server remove the following lines - this is redundant in production:
    ```yml
    ports:
      - "${WP_PORT}:80"
    ```
- On the server, navigate to the scripts folder, then run the script to create a new database, passing the details from the .env file.
    ```bash
    cd $WEBAPPS_ROOT/scripts
    ./mysql-create.sh <WP_DB_NAME> <WP_DB_USER> <WP_DB_PASSWORD>
    ```
- Run the import script to import the database you have just copied across:
    ```bash
    ./mysql-import <WP_DB_NAME>
    ```
- Because the files have been copied to a new machine, you will need to re-grant access for everything to work using the set-permissions script:
    ```bash
    ./wordpress-set-permissions.sh <site_folder>
    ```
- Before the site will run, you need to update all the URLs in the database to match the site's domain (ensure you include the full path, ie https://my-site.com):
    ```bash
    ./wordpress-update-urls.sh <site_name> <site_domain>
    ```
- Spin up the container, then you are ready to start pointing traffic at it:
    ```bash
    docker compose up -d
    ```
- Set up daily backups for the new database in crontab.  ensure that the numbers in xx (minutes, between 0 and 59) don't match any other backups for the hour. NB this assumes a clean install where backups have not previously been set:
    ```
    crontab -e
    xx 3 * * * $WEBAPPS_ROOT/scripts/mysql-backup.sh <DB_NAME> >> $WEBAPPS_ROOT/logs/cron/db-backups.log 2>&1
    ctrl-o
    enter
    ctrl-x
    ```
- Do the same for the Wordpress files NB this assumes a clean install where backups have not previously been set.
    ```
    crontab -e
    xx 3 * * * $WEBAPPS_ROOT/scripts/backup-wordpress.sh <SITE_FOLDER>
    ctrl-o
    enter
    ctrl-x
    ```
- If you want password resets etc to land you also need to set up an e-mail relay for the site.  If it's running on its own domain see [adding a new domain](MAIL.md#adding-a-new-domain). If it's just a sub-domain then see [adding a mail relay for sub-domains](MAIL.md#adding-mail-relay-for-sub-domains).
- In order to complete the deployment you can follow the steps from [Setting up Nameservers](DEPLOY.md#setting-up-nameservers) onwards in the [Serving Applications to the Web](DEPLOY.md) document, which are identical.

([back to top](#wordpress))




















