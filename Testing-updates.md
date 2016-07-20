# Testing updates

For testing updates you'll need to deploy a version of the update server https://github.com/owncloud/administration/tree/master/update-server and adjust its configuration to match the one from the update to test.

Make sure the ownCloud directory is writable by the web server.

Then check the section below about configuring the update server in ownCloud based on your version.

## Forcing ownCloud to recheck the update server immediately

Run this on the database: `delete from oc_appconfig where configkey='lastupdatedat';`

## Configuring the update server to use

### ownCloud >= 9.0.3

Edit "config.php" in ownCloud and set the value of "update.server.url" to the location of the deployed update server.

### ownCloud < 9.0.3

In the command below, replace "http://localhost/update-server" with the URL of the update server to test.

```
% sed -r -i -e "s#https://updates\\.owncloud\\.com/server/#http://localhost/update-server/#g" updater/src/Utils/Fetcher.php lib/private/updater.php apps/updater/lib/channel.php apps/updater/lib/app.php
```
