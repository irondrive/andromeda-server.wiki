The accounts app handles user account and privilege management.  It provides an authentication service that other apps can use.  It also keeps track of user contact information, and provides two-factor authentication, account-based server-side cryptography, multi-client/session management, and granular per-account/per-group configuration.  Authentication can be done via external authentication services. Accounts can either be administrators or standard users.

## Configuration

Configuration is separated into global and granular (per-account or per-group) config.  Most config is granular.  The functions `accounts getconfig` and `accounts setconfig` handle global config.  Unauthenticated users may view a subset of the current global config (e.g. whether account creation is enabled).  The `accounts getaccount` command is used to show granular config, compiling all applicable account/group config together into a single set of "effective" config.  Granular config is set using `accounts setaccountprops` and `accounts setgroupprops` functions (admin only).  

## User Functions

The primary function `accounts getaccount` with no arguments returns the Account object you are being authenticated as.  If it returns null, you are unauthenticated to the server.  The account object contains information pertaining to the account itself, sessions, contacts, compiled granular config, etc.

### Account Creation

If public account creation is enabled (see global config `createaccount`), you can create an account with `accounts createaccount`. The command is always available via CLI (and offers the optional `[--admin]` flag). Otherwise only admin-created accounts can be used.  Depending on config, a user name or contact info (or both) may be required (see global config `requirecontact` and `usernameiscontact`).  The admin whitelist may enable only certain usernames to be registered (see global config `createaccount`).

If the `requirecontact` config is set to `valid` then the new account's contact info will have to be validated before the account can be used.  The server will send a validation code to the contact info, which you then use with the `accounts verifycontact` function to enable the account.

### Contact Information

Depending on config, contact information may be stored for accounts.  This enables functions such as password recovery, admin messaging, file sharing etc.  The only supported contact info type is currently email.

Additional contacts can be created using `accounts createcontact`, and existing ones can be removed with `accounts deletecontact`.  The contact `usefrom` property determines whether it should be used as the 'from' address when sending a message from this account (e.g. file sharing).  The `public` property determines whether this contact info can be used by other users to search for this account.

Accounts also have an optional `fullname` property. This is the owner's full "real" name and can be used in place of usernames in GUIs if it is populated.  It can also be used to search for the account.

### Clients and Sessions

This section handles the user-facing API for signing in/out.

TODO mention basic-auth

### Password Recovery

### Account Cryptography

### Two Factor Authentication

### Account/Group Search

Authenticated users can search for other accounts or groups using the `accounts searchaccounts` or `accounts searchgroups` commands, e.g. to facilitate sharing content.  This can be enabled/disabled by the granular `accountsearch` and `groupsearch` config.  These configs also control the minimum number of characters required to be input before matches will start being returned.  Searches can match an account's username, full name, or public contact infos.  The `accounts getaccount` command also allows fetching basic info for other accounts from their ID.  

## Administration

TODO sudo-user
TODO other users of GetAccount

### Global Config

### Account Groups

### Granular Config

### External Authentication

### Account Whitelist


TODO all config defaults