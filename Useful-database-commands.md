# Useful database commands

This page a summary of different commands regarding the database, which are probably useful to keep collected.

***

## Accessing the database

On localhost (while Meteor is running)

    meteor mongo

On a site deployed to app-name.meteor.com

    meteor mongo app-name.meteor.com

On the server

    mongo shoppinglab


***

## Create dump from app-name.meteor.com site (password, client and server are always changing)
Run this command to get the a client:password@link url (Note that it only works for 1 minute.)

    meteor mongo --url app-name.meteor.com

On VM/localhost, run (you might need a proper mongodb install)

    mongodump -u client-c923cr3b -h production-db-a1.meteor.io:27017 -d app-name_meteor_com -p f23hk234h2-911e-b6bc-e604-e057a8456e2a

## Restore a dump into the database
1) On VM, drop 'shoppinglab' database

    db.dropDatabase()

2) On VM, run 

    mongorestore /home/username/dump/shoppinglab_meteor_com/ --db shoppinglab

There is a daily cron job to make a database dump, they can be found under /var/backups/mongodb/.

***

### Adding new tags in mongo shell

    db.tags.insert({"tagName":"nomadianretail"})

