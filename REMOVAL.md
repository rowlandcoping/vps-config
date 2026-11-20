# Removals

## Contents

[Application Removal Process](#application-removal-process)
[Mail Domain Removal](#mail-domain-removal)
[Mailbox Removal](#mailbox-removal)

## Application Removal Process
([back to top](#removal))

When removing applications from the server the first step is you have to be absolutely sure about it. It is recommended to first back up the application and database to your local machine from the backup folders (use Filezilla or similar), especially if it is not a throwaway site.

### Removing the application

If you really REALLY want to remove the application, then it is relatively simple:

- Look in the application's .env file and note the database name if it has one.
- Open crobtab and remove any references to the application folder or the database itself.
- Remove database and any associated users.   Note the drop database scripts autonatically remove users that ONLY have permissions on the database to be dropped.  IMPORTANT: the database is dropped by database name rather than folder, and you must specify the correct type of database as each drop script is different.
```
$WEBAPPS_ROOT/scripts
./<mysql/mongodb/postgres>-drop <database_name>
```
- If it is a live site, go to the `nginx/conf` folder and remove the conf.d file associated with the apolication.  It should mirror the folder name.
- Go to the application folder and stop the docker container, removing associated files.
```
$WEBAPPS_ROOT/apps/<application_folder>
docker compose down --volumes --rmi local
```
- Delete the application folder.

### Removing a Domain from Cloudflare

- Go to Cloudflare and remove any DNS records associated with the application's domain or sub-domain.
- If it is a top-level domain, remove the domain from the Dashboard.  Keep in mind this will also remove any sub-domains and their DNS records, so none of them will work after this step.

## Mail Domain Removal
([back to top](#removal))

If you are removing a domain with e-mail set up, you'll also need to clean up the mailserver. Keep in mind this will remove all mailboxes associated with the mail domain.  If you want to keep mail after domain removal either use a local mail client to save them (eg Outlook/Thunderbird) or move the backup files from the server to your local machine using FileZilla or similar.

Also keep in mind removing the top level mail domain also removes references to any associated sub-domains, so any mail relays will no longer function as intended (most likely will get swept as spam)

- Go to the scrips folder and run the domain removal script  - this removes rederences to domains, sub-domains and also any mailboxes.
```
$WEBAPPS_ROOT/scripts
./postfix-remove-domain.sh <domain>
```
- Log into Postfixadmin and delete the domain from the database.  NB there may be a horizontal scroll in the janky UI to find the trashcan icon.

## Mailbox Removal
([back to top](#removal))

It is possible to remove mailboxes for individual users on a domain using a shell script.  As with removing a domain if the mailbox needs backing first up use either a local mail client or the backup files on the server.

- Go into Postfixadmin and delete the mail user.
- Go to the scripts folder and run the remove mailbox script to clean up Dovecot.  NB As well as removing the maildir this removes a user from any sessions and purges mail queues.
```
$WEBAPPS_ROOT/scripts
./remove-mailbox.sh <email_address>
```

