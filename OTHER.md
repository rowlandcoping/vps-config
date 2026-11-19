# Other Applications
[Return to Main Directory](README.md)

## Contents

[Let's Encrypt](#lets-encrypt)\
[Fail2Ban](#fail2ban)\
[LogRotate](#logrotate)\
[Docker Image Update](#docker-image-update)\

## Let's Encrypt
([back to top](#other-applications))

The server uses Let's Encrypt to set up public CA certificates for mailservers, because they cannot be proxied via Cloudflare - although in theory this process could be applied to any domain. Here is how to set it up.

###  Setting Up

We use the DNS-01 challenge with the Cloudflare API token to authenticate the certificates, which is handled automatically by the certbot Cloudflare plugin.  This is straigtforward to set up.

#### Create Cloudflare API Token

- To create the Cloudflare API token, first [Log in](https://dash.cloudflare.com/login) to Cloudflare.
- Click the profile icon (top right) then select 'Profile'
- From the left hand menu select API Tokens/Create Token.
- Find 'Edit zone DNS' then click the blue 'Use template' button next to it.
- In the 'Zone Resources' section, in the far right drop-down select the domain for which the token will be valid, then at the bottom click 'Continue to summary'
- Click 'Create Token' and leave the window open for when you need it.

#### Create the Certificate

- Install certbot on VPS:
    ```
    apt install certbot python3-certbot-dns-cloudflare
    ```
- Create secrets file and populate the API credentials giving it appropriate permissions; API_Token is where you paste the token created in the previous stage.
    ```
    mkdir -p /root/.secrets
    cat > /root/.secrets/cloudflare.ini <<EOF
    dns_cloudflare_api_token = <API_Token>
    EOF
    chmod 600 /root/.secrets/cloudflare.ini
    ```
- Create the certificate, where ```domain``` is the full domain or sub-domain.  Note CA certificates are not wildcard by default like origin certs and wildcard certs need additional security so it's best to create certs per sub-domain:
    ```
    certbot certonly \
        --dns-cloudflare \
        --dns-cloudflare-credentials /root/.secrets/cloudflare.ini \
        -d <domain> \
        --dns-cloudflare-propagation-seconds 60
    ```
- Enable read access so that apps can access the key:
    ```
    chmod 644 /etc/letsencrypt/live/<domain>/privkey.pem
    chmod 644 /etc/letsencrypt/archive/<domain>/privkey1.pem
    ```

#### Link the certificate to the app

The certificates need to be mounted in the config files for the apps they relate to.  In the case of a mail server for example, they need to be mounted in both the Postfix and Dovecot docker-compose.yml files.

- For mail servers mount links in the volumes section of the docker-compose.yml for each app requiring them:
    ```
    services:
        <service_name>
            volumes:
                - /etc/letsencrypt/live/<domain>/fullchain.pem:/etc/ssl/mail/mail.crt
                - /etc/letsencrypt/live/<domain>/privkey.pem:/etc/ssl/mail/mail.key
    ```
- If you wish to use Let's Encrypt for websites served by nginx, just update the locations pointed at in their nginx .conf file:
    ```
    ssl_certificate  /etc/letsencrypt/live/<domain>/fullchain.pem
    ssl_certificate_key /etc/letsencrypt/live/<domain>/privkey.pem
    ```
- Restart the apps to pick up the new certificates - navigate to each app container in turn and then:
    ```
    docker compose down && docker compose up -d
    ```

#### Container Autorenewal

There is a certbot-renew.sh script which autorenews expiring certificates and restarts affected containers to pick up the new ones.  This is how to set it up.

- In crontab, for any new install the renewal task is commented out in the default template.  First up ensure the renewal task isn't commented out:
    ```
    crontab -e
    15 3 * * * $WEBAPPS_ROOT/scripts/certbot-renew.sh
    ```
- Navigate to the scripts folder, and ensure the names of any containers using certbot certificates are added to CERTBOT_RESTART_CONTAINERS value in the .env file.  Automatically restarting containers ensures no loss of service when certificates are renewed.
    ```
    CERTBOT_RESTART_CONTAINERS="<domain_1> <domain_2>"
    ```
## Fail2Ban
([back to top](#other-applications))

Fail2Ban monitors multiple failed attempts to login and blocks IPs if they make too many attempts within a certain timeframe.  It is applied on wordpress site logins and on the mail server.

#### Fail2Ban Setup

- To install fail2ban on the server:
    ```
    apt install fail2ban -y
    ```
- Either restore an existing backup if recovering a previous server, or use the template configuration for a clean install
    ```
    cd $WEBAPPS_ROOT/scripts
    ./restore-config.sh fail2ban (latest backup)
    ./restore-config.sh fail2ban templates (clean install)
    ```
- Start fail2ban:
    ```
    systemctl enable fail2ban
    systemctl start fail2ban
    ```
- If config is updated on a running system, fail2ban needs to be restarted:
    ```
    systemctl restart fail2ban
    ```

#### Fail2Ban Status Check

The following are commands you can use to check the status of the various fail2ban jails set up by default on the server.

- ```fail2ban-client status sshd```: Monitors failed SSH login attempts.
- ```fail2ban-client status dovecot```: Monitors failed dovecot login attempts (IMAP, user password attempts).
- ```fail2ban-client status postfix```: Monitors failed postfix login attempts (SMTP, spam relay attempts).
- ```fail2ban-client status nginx-botsearch```: Monitors bots searching for vulnerabilities (suspicious paths, http 404s on known bad paths).
- ```fail2ban-client status nginx-http-auth```: Monitors failed wordpress login attempts.

#### Fail2Ban Settings Guide

The jail.local file contains the main settings for fail2ban, here is what they do:

- ```ignore ip = 127.0.0.1/8 ::1 <ip_address_1> <ip_address_2>```: Add ips to be whitelisted here.
- ```bantime = <number>h```: time for initial ban to last where x is numerical.
- ```bantime.increment = <boolean>```: If true bans repeat offenders for increasing amounts of time.
- ```bantime.multiplier = <initial> <then> ...```: Set the steps for each incremental ban, in hours.\
- ```bantime.maxtime = <number>d```: Sets the maximum bantime, in days.
- ```findtime = 300``: Window for failed attempts before a ban, in seconds.
- ```maxretry = 5```: Number of attempts allowed witin the window before a ban.
- ```banaction =nftables-multiport```: In this case specifies to use nftables to enforce the ban (via Ubuntu firewall).

## Logrotate

([back to top](#other-applications))

Logrotate is used to avoid logs getting out of hand, which is particularly likely with things like Nginx access logs.  It should run by default on any Ubuntu server - this setup is designed to be easy to manage by setting logs in the same folder.  The normal setup is to delete nginx logs after 14 days, and everythign else every 30 days.

There is no backup for logrotate so this needs to be set up manually.

- using VS-Code, open the folder etc/logrotate.d (file/open folder then navigate to the folder)
- create a new file in this folder called webapps, and then paste in the configuration.  Note the ```<path_to_webapps>``` is the path you set previously for $WEBAPPS_ROOT, ie the location of the webapps folder:
    ```
    <path_to_webapps>/logs/nginx/*.log {
        weekly
        rotate 24
        compress
        delaycompress
        missingok
        notifempty
        postrotate
            docker exec nginx nginx -s reopen
        endscript
    }

    <path_to_webapps>/logs/*/*.log {
        monthly
        rotate 6
        compress
        delaycompress
        missingok
        notifempty
    }
    ```

A note on the settings - it's possible to be a lot more granular using this pattern but the layout as it stands should be perfectly adequete for most servers.

## Docker Image Update
([back to top](#other-applications))

There is now a script which updates Docker Images weekly to the version specified in their docker compose or Dockerfile.  Whilst this is largely self-sufficient and has a rollback feature in case an update fails, it is recommended to complete this process manually if updating to major versions, especially for critical applications like the database. 

You can update an individual application manually as follows:

```
$WEBAPPS_ROOT/scripts
./update-docker-images.sh <main_folder>/<app_folder>
```

For example if you want to update mysql to a new version you would enter the following:

```
./update-docker-images.sh shared-services/mysql
```

Of course you can manually run the script at any time, for example if there are critical security updates that can't wait until the scheduled run.