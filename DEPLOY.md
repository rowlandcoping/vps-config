# Deploying Applications to the Web
[Return to Main Directory](README.md)

The server uses Cloudflare as a proxy and nginx to serve the various containers. This setup guide covers everything required to get a site up and running online.  Please note that Wordpress Applications have their own (similar but different) deployment/import process which you can find [HERE](WORDPRESS.md). Once deployed you can continue following this guide from the stage [Setting up Nameservers](#setting-up-nameservers).

## Contents:

[Deploying the Web Application](#deploying-your-web-application)\
[Setting Up Databases](#setting-up-databases)\
[Setting Up Nameservers](#setting-up-nameservers)\
[Setting Up Nginx](#set-up-nginx)
[SSL Certificates with Cloudflare](#ssl-certificates-with-cloudflare)\
[Nginx Configuration Files](#nginx-configuration-files)\
[DNS Settings](#dns-settings)

## Deploying Your Web Application
([back to top](#deploying-applications-to-the-web))

All applications on the server (barring Wordpress) can now be pulled directly from Github and run without changes due to multi-stage Dockerfile builds.  The only updates are to the .env files (see [Appendix A](APPENDIX-A.md) for individual app notes).

Please note it is highly recommended to test the app and database file you're importing in local dev before deploying to the production server.  The live server is not the place to be troubleshooting your deployment and there is no need with Docker.

### Deploying the Application

If you have yet to set up git, do so following [these instructions](SERVER.md#create-pat-and-share-it-with-github) first.

- Ensure you are in the apps directory:
    ```bash
    cd /opt/webapps/apps
    ```
- Use git clone to pull the repository contents to a new folder.  Ideally match the folder name to what it is in dev (although I'm not sure this matters):
    ```bash
    git clone git@github.com:<username>/<repo-name>.git <folder-name>
    ```
- Create .env file (using .env.example from the repo). Leave the database variables (if any) for the [next step](#create-your-database), but otherwise update everything else with production settings (see [Appendix A](APPENDIX-A.md) for individual app notes).  Keep in mind most apps have kept these changes minimal from dev settings.  
- Start the container using the docker-compose command:
    ```bash
        docker compose up --build -d
    ```
- For future deployments simply pull changes from github whilst in the application folder:
    ```bash
    cd /opt/webapps/apps/<folder-name>
    git pull
    ```
- You will then need to update the container. See [Container Actions](DOCKER.md#container-actions) for the correct commands for each use case.

## Setting Up Databases
([back to top](#deploying-applications-to-the-web))

### Setting up Database Containers in Docker

In order to serve database-based applications (including Wordpress) the first step is to set up database containers.  Three database types (mySQL, postgreSQL, and MongoDB) are set up in the shared-services folder, in folders named mysql, postgres and mongodb respectively.

If you are setting up the server from scrach and have [downloaded the templates](SERVER.md#import-config-templates) then first import the .env.example and docker-compose.yml files to the respective database folders.  You can either specify the database you're setting up or download the whole lot (all):
```
$WEBAPPS_ROOT/scripts
./restore-db-templates.sh <mysql|postgres|mongodb|all>
```

- Change the filename of .env.example to .env and populate with with a password (depending on the db type).  See [Utility Commands](SERVER.md#utility-commands) for the command to create a secure password:
    ```
    MYSQL_ROOT_PASSWORD=????????
    POSTGRES_PASSWORD=????????
    MONGO_ROOT_PASSWORD=????????
    ```
- Check the file also includes a READY_CMD and in the case of Mongo DB an Admin username.
- To start a database container navigate to the correct folder, ensure the appropriate docker-compose.yml is present and run:
    ```
    docker compose up -d
    ```

### Create Your Database

Before importing data (if necessary) you will first need to create the database. The .env file for your application should first contain all of the data the Bash scripts on the server need to do this, because this is also the data it will use to connect to the container.

Not that all usernames and database names cannot contain hyphens - this will not be parsed by SQL so use the syntax indicated here.

- It is best practice to create a new password for a database user in the terminal (seperate to the one used in dev):
    ```
    gpg --gen-random --armor 1 24 | base64
    ```
- Paste this into your app's .env file using the syntax demanded by the .env.example file (either a specific value or part of a database URL). Examples:
    ```
    DB_PASSWORD=<password>
    DATABASE_URL=postgresql://<database_user>:<database_password>@shared-postgres:5432/<database_name>
    ```
- Create a database user.  This should be a unique user so ideally it will relate to the project name or folder name.  Examples:
    ```
    MONGO_APP_USERNAME=<database_user>
    DATABASE_URL=postgresql://<database_user>:<database_password>@shared-postgres:5432/<database_name>
    ```
- Finally create a database name.  Again this needs to be unique and should ideally match the folder name of the project:
    ```
    DB_NAME=<database_name>
    DATABASE_URL=postgresql://<database_user>:<database_password>@shared-postgres:5432/<database_name>
    ```
- Navigate to the scripts folder:
    ```
    /opt/webapps/scripts
    ```
- Run the appropriate script for the database you need for your app substituting the values from the .env file:
    ```
    ./mysql-create.sh <database_name> <database_user> <database_password>
    ./postgres-create.sh <database_name> <database_user> <database_password>
    ./mongodb-create.sh <database_name> <database_user> <database_password>
    ```
- Add the database to crontab, ensuring that the number in xx (minutes, between 0 and 59) don't match any other backups for the hour.  NB this assumes a clean install where backups have not previously been set:
    ```
    crontab -e
    xx 3 * * * $WEBAPPS_ROOT/scripts/<DB_TYPE>-backup.sh <DB_NAME> >> $WEBAPPS_ROOT/logs/cron/db-backups.log 2>&1
    ctrl-o
    enter
    ctrl-x
    ```

### Importing a Database

This section assumes you already have the database you need to import in the correct format - either a .sql dump file for PostgreSQL or MySQL or a folder for MongoDB.  For details on exporting databases see [Appendix B](APPENDIX-B.md).

- All import scripts on the server use the following filepath:
    ``` 
    /opt/webapps/backups/<database_type>/<site_name folder>/<database_name>_backup.sql
    ```
- If importing an existing backup check that the file exists - otherwise you will need to create the folder first - the folder will have the same name as the database.  If you're not sure what that is, check the app's .env file.
- Rename the file/folder you wish to import as detailed and copy it to the backup folder, over-writing existing backups where necessary. The filename must match the name of the database created in the [Create Your Database](#create-your-database) step:
    ```
    PSQL/MySQL: <database_name>_backup.sql
    MongoDB: <database_name>_backup
    ```
- Navigate to the scripts folder and run the appropriate import script.
    ```
    ./mysql-import.sh <database_name>
    ./postgres-import.sh <database_name>
    ./mongodb-import.sh <database_name>
    ```

## Setting up Nameservers
([back to top](#deploying-applications-to-the-web))

In cases where you are deploying to a sub-domain, you can skip straight to the [Nginx Configuration Files](#nginx-configuration-files) section.

1) Establish the registrar of the domain (3rd party site owners only where necessary.  Of course YOU know where they are)
    - Go to the [Whois Domain Lookup](https://www.whois.com/whois/) and enter the domain
    - Note the registrar in the Registrar Information.
    - Inform the site owner.

2) Set up the new domain on Cloudflare

    - [Log in](https://dash.cloudflare.com/login) to Cloudflare.
    - In Account Home click the blue '+ Add' button then 'Connect a domain'
    - Select 'Import DNS records automatically'.  There is a delay when nameservers are changed and this way once the nameservers are updated there will be zero disruption, assuming the site owner still has their own host.
    - In the first instance block AI crawlers.  Enabling this is something to discuss with the site owner.
    - Select continute, then note the Cloudflare nameservers.  They will be something like: 
        ```
        <nameserver1>.ns.cloudflare.com
        <nameserver2>.ns.cloudflare.com
        ```
    - At any time these can be found at DNS/Records for the domain.

3) Point the name-servers at Proxy

    - Log into the website for the registrar of the domain.
    - Locate the domain in the list of owned domains
    - Update the nameservers to the Cloudflare servers from the previous step.
    - This process varies from host to host, but with Namecheap as an example this is located at Domain List/Manage/change drop-down to Custom DNS/ replace namecheap nameservers with the Cloudflare ones.

Once this stage has been completed it can take a while to propogate the DNS changes.  I recommend leaving it 15-30 minutes before checking Cloudflare.  The domain will change to a green tick in the 'Account Home' page once the changes have successfully propogated.

## Set up Nginx

If this is the first app to be deployed on the server, at this stage you need to ensure you have an nginx container running. If nginx is already set up, you can skip this step.

- Navigate to the scripts folder:
    ```
    cd $WEBAPPS_ROOT/scripts
    ```
- If you are in the process of restoring an existing server setup and you haven't done so already, first restore nginx files from the R2 cloud backup using the R2 restore script:
    ```
    r2-restore.sh nginx
    ```
- For a clean setup, restore nginx from the templates folder - for a previous setup the latest restored backup will be selected automatically.  Select 'n' when asked if you want to restart nginx, since it isn't running yet:
    ```
    ./restore-nginx.sh (latest)
    ./restore-nginx.sh templates (clean)
    ```
- Navigate to the nginx folder to build and launch the container
    ```
    cd $WEBAPPS_ROOT/infrastructure/nginx
    docker compose up -d
    ```

## SSL Certificates with Cloudflare
([back to top](#deploying-applications-to-the-web))

Once the nameservers are pointing at Cloudflare, you can set up SSL certificates for the Domain.

- Select the Domain in Cloudflare, navigate to SSL/TLS in the left hand menu.
- Click Origin Server / Create Certificate
- At this point keep the default options, then click 'Create'. By default a wildcard certificate will be created, covering the main domain and any sub-domains.
- The next page will display the Origin Certificate and Private Key for the domain.  Leave this window open for now.
- Navigate to the Nginx folder on the production server.
- In the 'certs' folder create a .key and a .crt file using the following syntax (use the full domain name here):
    ```
    <domain_name>.crt
    <domain_name>.key
    ```
- Copy the Origin Certificate in its entirety into the .crt file (Include -----BEGIN CERTIFICATE----- and -----END CERTIFICATE-----)
- Copy the Private Key into the .key file in the same way.
- Save the files, go back into Cloudflare and click 'OK'

## Nginx Configuration Files
([back to top](#deploying-applications-to-the-web))

- In the nginx/conf.d folder create a new .conf file.  You can call it what you like but it needs to be unique and clearly identifiable to the domain.  I recommend using the main part of the domain name (replacing hyphens with underscores), eg for 'example-site.com':
    ```
    <example_site>.conf
    ```
- Use [this template](templates/nginx_template.conf) as a base by copying it into the new file.
- Follow the instructions in the template to set up your new app on the network, then delete the comments.
- Test new settings in Nginx:
    ```
    docker exec <nginx_container_name> nginx -t
    ```
- If the test returns no errors restart the nginx service from inside the container - this avoids any downtime
    ```
    docker exec <nginx_container_name> nginx -s reload
    ```
NB: When any updates are made to the Nginx docker-compose.yml file (eg mounting folders for some reason or other) then the container WILL require a restart - see [Basic Docker Commands](DOCKER.md#basic-docker-commands).

## DNS Settings
([back to top](#deploying-applications-to-the-web))

Once all these steps have been completed and the app is running, it's time to point requests to the server.

- Log in to Cloudflare, select the parent domain, go to DNS/Records
- Add a new 'A' record with the following:
    ```
    Type: A
    Name: @ (or if sub-domain use sub-domain name)
    IPv4 address: <server_IP>
    Proxy status: Proxied
    ```
- Remove any existing DNS 'A' records pointing at the old server.  NB: When saved the main domain will actually be listed as the full domain, and subdomains are simply the sub-dom name, ie:
    ```
    Name: <full_domain_name>
    OR
    Name: <sub_domain>
    ```
- Test the site.  

The DNS changes should propoagte pretty much straight away with minimal to zero disruption.  If there are any problems check both the nginx logs and those for the app.

([back to top](#deploying-applications-to-the-web))