# Deploying Applications to the Web

The server uses Cloudflare as a proxy and nginx to serve the various containers. This setup guide covers everything required to get a site up and running online.  Please note that Wordpress Applications have their own (similar but different) deployment/import process which you can find [HERE](WORDPRESS.md). Once deployed you can continue following this guide from the stage [Setting up Nameservers](#setting-up-nameservers).

## Contents:

[Deploying the Web Application](#deploying-your-web-application)\
[Setting Up Databases](#setting-up-databases)\
[Setting Up Nameservers](#setting-up-nameservers)\
[SSL Certificates with Cloudflare](#ssl-certificates-with-cloudflare)\
[Nginx Configuration Files](#nginx-configuration-files)\
[DNS Settings](#dns-settings)

## Deploying Your Web Application
([back to top](#contents))

All applications on the server (barring Wordpress) can now be pulled directly from Github and run without changes due to multi-stage Dockerfile builds.  The only updates are to the .env files (see [Appendix A](APPENDIX-A.md) for individual app notes).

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

### Deploying the Application

- Ensure you are in the apps directory:
    ```bash
    cd /opt/webapps/apps
    ```
- Use git clone to pull the repository contents to a new folder.  Ideally match the folder name to what it is in dev (although I'm not sure this matters):
    ```bash
    git clone git@github.com:<username>/<repo-name>.git <folder-name>
    ```
- Create .env file (using .env.example from the repo) and update with production settings (see [Appendix A](APPENDIX-A.md) for individual app notes).  Keep in mind most apps have kept these changes minimal from dev settings which means copy and paste will be effective.
- Start the container using the docker-compose command:
    ```bash
        docker-compose up --build -d
    ```
- For future deployments simply pull changes from github whilst in the application folder:
    ```bash
    cd /opt/webapps/apps/<folder-name>
    git pull
    ```
- You will then need to update the container. See 'Basic Docker Commands' in the [Docker section](Docker.md) for the correct commands for each use case.

## Setting Up Databases
([back to top](#contents))

### Setting up Database Containers in Docker

In order to serve database-based applications (including Wordpress) the first step is to set up database containers.  Three database types (mySQL, postgreSQL, and MongoDB) are set up in the shared-services folder, in folders named mysql, postgres and mongodb respectively.  

- populate the .env with a password (depending on the db type):
    ```
    MYSQL_ROOT_PASSWORD=????????
    POSTGRES_PASSWORD=????????
    MONGO_ROOT_PASSWORD=????????
    ```
- In MongoDB you also need to define an admin username:
    ```
    MONGO_ROOT_USERNAME=?????
    ```
- To start a database container navigate to the correct folder, ensure the appropriate docker-compose.yml is present and run:
    ```
    docker-compose up -d
    ```

### Create Your Database

Before importing data (if necessary) you will first need to create the database in the container.  The .env file for your application should first contain all of the data the Bash scripts on the server need to do this, because this is also the data it will use to connect to the container.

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
- Run the appropriate script for the database you need for your app:
    ```
    ./mysql-create.sh <database_name> <database_user> <database_password>
    ./postgres-create.sh <database_name> <database_user> <database_password>
    ./mongodb-create.sh <database_name> <database_user> <database_password>

### Importing a Database

This section assumes you already have the database you need to import in the correct format - either a .sql dump file for PostgreSQL or MySQL or a folder for MongoDB.  If you need help exporting the database you require then see [Appendix B](APPENDIX-B.md).

## Setting up Nameservers
([back to top](#contents))

I envisage this being the main pain point with new clients (along with access to files for migration).  In a lot of cases people will have no idea what that means, who has access to their domain nameservers, who their domain servers are registered with, or anything else for that matter.

For your own sites, of course, this is straightforward.

1) Establish the registrar of the domain (3rd party site owners only.  Of course YOU know where they are)

In the case of some site owners (assuming they have access to their own domain), they may not necessarily remember where their domain is registered.  A Whois lookup is an easy way of establishing this for them:

- Go to the [Whois Domain Lookup](https://www.whois.com/whois/) and enter the domain
- Note the registrar in the Registrar Information.
- Inform the site owner.

2) Set up the new domain on Cloudflare

- [Log in](https://dash.cloudflare.com/login) to Cloudflare.
- In Account Home click the blue '+ Add' button then 'Connect a domain'
- Select 'Import DNS records automatically'.  There is a delay when nameservers are changed and this way once the nameservers are updated there will be zero disruption, assuming the site owner still has their own host.
- In the first instance block AI crawlers.  Enabling this is something to discuss with the site owner.
- Select continute, then note the cloudflare nameservers.  They will be something like: 
    ```
    <nameserver1>.ns.cloudflare.com
    <nameserver2>.ns.cloudflare.com
    ```
- At any time these can be found at DNS/Records for the domain.

## SSL Certificates with Cloudflare
([back to top](#contents))

## Nginx Configuration Files
([back to top](#contents))

## DNS Settings
([back to top](#contents))