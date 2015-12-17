# Deployment guide

Generally suggested to deploy the new features to the free hosting of '*.meteor.com' to make sure everything works perfectly. This is a small guide through the steps.

### 0) Commit the changes to git
It's just a reminder to commit the changes :)

### 1) Deploy to a "staging" server

    meteor deploy app-name.meteor.com

On staging the new features can be tested with the staging database.

### 2) Deploy to production server

    mup deploy

Run this command in the folder of 'mup.json' (e.g. /shoppinglab/deploy), if configured correctly it will push the new app into production. 

### 3) Everything should work
That should be all! If something got broken, checkout an earlier commit on Git and deploy it with 'mup deploy'.