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

Sessions are the mechanism through which requests are authenticated as corresponding to accounts.  Sessions have a corresponding Client registration.  Client applications are meant to register as a client, then create/delete sessions using the same client registration each time.  Re-using the client registration allows bypassing two factor authentication, and better enables users to track them (they can be named).  

To create a new session (or both a client and a session), use the `accounts createsession` command.  The command takes an optional `authsource` parameter describing what authentication service to sign in to (see the admin section on external authentication).  The standard parameters are `username` and `auth_password`.  You can also sign into an account using any of its registered contact infos.  If you are reusing an existing client, use the `auth_clientid` and `auth_clientkey` parameters, else a new one will be created.  In that case, either an `auth_twofactor` code or a `recoverykey` will be required (if configured).  The command returns the Account and Client object that you logged into.  The `client` field will contain the client ID and key, while the `client.session` field will contain the session ID and key.

To be authenticated for subsequent requests, all requests must contain the `auth_sessionid` and `auth_sessionkey` fields.  Via HTTP, these must be in the POST body or cookies (or basic HTTP auth as username/password) and not the URL.  Although CLI is considered "privileged" for some operations, programming considerations dictate that a session must still be used for most privileged accesses.

#### Full Example

After installing the server and creating an admin account named admin, we can run the following command:

```./andromeda accounts createsession --username admin --auth_password password```

The example output is:

```
Array
(
    [ok] => 1
    [code] => 200
    [appdata] => Array
        (
            [client] => Array
                (
                    [id] => 7u8tig1j8f2k
                    [name] =>
                    [lastaddr] => CLI DEVELOPMENT
                    [useragent] => CLI Windows_NT
                    [dates] => Array
                        (
                            [created] => 1626041493.4074
                            [loggedon] => 1626041493.4074
                            [active] => 1626041493.4074
                        )

                    [session] => Array
                        (
                            [authkey] => dgkz5c9nsabm33qh6vytskh41jcqm531
                            [id] => 7coiiks8t2gk
                            [client] => 7u8tig1j8f2k
                            [dates] => Array
                                (
                                    [created] => 1626041493.4074
                                    [active] => 0
                                )

                        )

                    [authkey] => ii2h4h2zd_23k0w9u6gvfenm8xgt2ui0
                )

            [account] => Array
                (
                    [id] => 4j6p730_54sa
                    [username] => admin
                    [dispname] => admin
                    [contacts] => Array
                        (
                        )
                )
        )
)
```

To be authenticated from CLI we can then run `export andromeda_auth_sessoinid=7coiiks8t2gk` and `export andromeda_auth_sessionkey=dgkz5c9nsabm33qh6vytskh41jcqm531`.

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