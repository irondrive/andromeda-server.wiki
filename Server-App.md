## Install/Upgrade

Use the `server dbconf` to generate database config and `server install` to install the database tables.  Use `server upgrade` to run upgrade scripts. See the main README for details.

## App Management

Functions are provided to enable and disable individual apps. The server app itself cannot be disabled, but its code folder can be removed entirely if desired.  To list all apps that exist on disk, use `server listapps`.  To enable/disable an app, use `server enableapp` and `server disableapp`.  

## Error Logging

Andromeda provides comprehensive debugging and error logging.  Use `server setconfig --debug type` to change the debug level permanently.  The CLI `--debug int` flag also allows changing it for just that request.  The default `errors`(1) shows a basic backtrace when an error occurs.  `development`(2) additionally shows a fuller backtrace, queries, and loaded object IDs. `sensitive`(3) shows input parameters, queries with their actual values, and function arguments.  Debug output is placed in the `debug` field of the response object.  

For 500-code server errors only, debug can also be logged to the database or to a file.  To enable/disable the database log, use `server setconfig --debug_dblog bool`.  To enable/disable the file log (`errors.log`), use `server setconfig --debug_filelog bool`.  A data directory must be configured for the file log.  

Use the `server geterrors` and `server counterrors` commands to view error log entries. The various flags enable filtering output. Debug output over HTTP must be explicitly enabled no matter the configured debug level.  Use `server setconfig --debug_http bool` to change it.  The defaults are debug level 1 (basic errors only), log to DB enabled, file log disabled, HTTP output disabled.

## Access Logging

## Emailer Config

## Other Config

## Other Functions
* `server phpinfo` displays the `phpinfo()` page
* `server serverinfo` shows PHP `$_SERVER`, `uname()` and database info
* `server random` returns a randstr and is used as a minimal sanity check (requires CLI or debug >= 2)
