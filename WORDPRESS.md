# Wordpress
[Return to Main Directory](README.md)

Wordpress sites generally have minimal changes between dev and production so it makes sense to build and test in development before deploying to the server.  Due to the volume of files and their dynamic nature it also makes no sense deploying from Github.  As such Wordpress sites are deployed direct to production (or staging) from dev and then backed up daily.

## Contents:

[Creating a new Wordpress Site](#creating-a-new-wordpress-site)\
[Exporting a Wordpress Site](#exporting-a-wordpress-site)\
[Importing a Wordpress Site](#importing-a-wordpress-site)\
[Deploying to the Server](#deploying-to-the-server)

## Creating a new Wordpress Site
([back to top](#wordpress))

### Set up the site

- Create the site directory on your local machine - it should mirror the directory structure of the server.
    ```
    $WEBAPPS_ROOT/apps/<site_name>
    ```
- Create the .env file in the site directory (see the [.env template](templates/.env.example.wordpress) for wordpress) and then populate it.  See [Utility Commands](SERVER.md#utility-commands) for the command to create a secure password.  Note the database name and user should be unique to other databases in mysql so it's recommended to base them on the site name.  Also note the WP_PORT only applies in dev when serving the site directly.
    ```
    WP_DB_NAME=<site_name>
    WP_DB_USER=<database_name>_user
    WP_DB_PASSWORD=<secure_password>
    WP_DB_HOST=shared-mysql:3306
    WP_PORT=<next_available_port>
    ```
- Create the docker-compose.yml file in the folder using [this template](templates/docker-compose-template-wp-dev.yml).  Please note this is the dev template which exposes the port designated above.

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
    ```
    $WEBAPPS_ROOT/apps/<site_name>
    ```
- Build the container with the docker-compose.yml file
    ```
    docker compose up -d
    ```
- Open the port the site is running on in a browser and complete the setup steps.
    ```
    localhost:<WP_PORT>
    ```
- Navigate back to the scripts folder.
    ```
    $WEBAPPS_ROOT/scripts
    ```
- Run the setup script (setup-wp.sh). Note this script needs to run after site initialisation because it requires wp-config to exist.
    ```
    ./setup-wp.sh <site_name>
    ```
- Run the update urls script to work with the localhost setup
    ```
    ./wordpress-update-urls.sh <WP_DB_NAME> http://localhost:<WP_PORT>
    ```

At this point the site is ready to continue development on the local machine.

## Exporting a Wordpress Site

Wordpress sites are hosted in a variety of ways, some easier than others to get hold of data. 

### VPS

If it is hosted on a VPS (most likely by a 3rd party) this will need to be co-ordinated with the host - VPS setups vary greatly.

### Shared Hosting

Shared Hosting will normally provide access to cpanel or similar which makes database export much easier. For hosts with access to CPanel the process would look something like this, but keep in mind it may vary.  If it's a 3rd party hosting you might need to rely on them to provide the files.

- Enable SSH access in CPanel (Security/SSH Access/Enable)
- Open the CPanel terminal (Advanced/Terminal)
- If they are not provided then grab the DB credentials from wp-config.php (NB this will usually be in 'public_html' if only a single site is hosted - check first):
    ```
    cat ~<wordpress_folder>/wp-config.php
    ```
- Note the DB_NAME, DB_USER and DB_PASSWORD then dump the database to the same folder (we'll pull this whole folder via FTP):
    ```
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













