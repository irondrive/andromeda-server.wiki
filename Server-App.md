## Install/Upgrade

Use the `server dbconf` to generate database config and `server install` to install the database tables.  Use `server upgrade` to run upgrade scripts. See the main README for details.

## App Management

Functions are provided to enable and disable individual apps. The server app itself cannot be disabled, but its code folder can be removed entirely if desired.  To list all apps that exist on disk, use `server listapps`.  To enable/disable an app, use `server enableapp` and `server disableapp`.  

## Error Logging

## Access Logging

## Emailer Config

## Other Config

## Other Functions
* `server phpinfo` displays the `phpinfo()` page
* `server serverinfo` shows PHP `$_SERVER`, `uname()` and database info
