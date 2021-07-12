The accounts app handles user account and privilege management.  It provides an authentication service that other apps can use.  It also keeps track of user contact information, and provides two-factor authentication, account-based server-side cryptography, multi-client/session management, and granular per-account/per-group configuration.  Authentication can be done via external authentication services. Accounts can either be administrators or standard users.

## Configuration

Configuration is separated into global and granular (per-account or per-group) config.  Most config is granular.  The functions `accounts getconfig` and `accounts setconfig` handle global config.  Unauthenticated users may view a subset of the current global config (e.g. whether account creation is enabled).  The `accounts getaccount` command is used to show granular config, compiling all applicable account/group config together into a single set of "effective" config.  Granular config is set using `accounts setaccountprops` and `accounts setgroupprops` functions (admin only).  

## User Functions

The primary function `accounts getaccount` with no arguments returns the Account object you are being authenticated as.  If it returns null, you are unauthenticated to the server.  The account object contains information pertaining to the account itself, sessions, contacts, compiled granular config, etc.

### Account Creation

If public account creation is enabled (see global config `createaccount`), you can create an account with `accounts createaccount`. The command is always available via CLI (and offers the optional `[--admin]` flag). Otherwise only admin-created accounts can be used.  Depending on config, a user name or contact info (or both) may be required (see global config `requirecontact` and `usernameiscontact`).  The admin whitelist may enable only certain usernames to be registered (see global config `createaccount`).

If the `requirecontact` config is set to `valid` then the new account's contact info will have to be validated before the account can be used.  The server will send a validation code to the contact info, which you then use with the `accounts verifycontact` function to enable the account.

Accounts can be deleted permanently using the `accounts deleteaccount` function (if allowed by admin).  

### Contact Information

Depending on config, contact information may be stored for accounts.  This enables functions such as password recovery, admin messaging, file sharing etc.  The only supported contact info type is currently email.

Additional contacts can be created using `accounts createcontact`, and existing ones can be removed with `accounts deletecontact`.  The contact `usefrom` property determines whether it should be used as the 'from' address when sending a message from this account (e.g. file sharing).  The `public` property determines whether this contact info can be used by other users to search for this account.

Accounts also have an optional `fullname` property. This is the owner's full "real" name and can be used in place of usernames in GUIs if it is populated.  It can also be used to search for the account.

### Clients and Sessions

Sessions are the mechanism through which requests are authenticated as corresponding to accounts.  Sessions have a corresponding Client registration.  Client applications are meant to register as a client, then create/delete sessions using the same client registration each time.  Re-using the client registration allows bypassing two factor authentication, and better enables users to track them (they can be named).  

To create a new session (or both a client and a session), use the `accounts createsession` command.  The command takes an optional `authsource` parameter describing what authentication service to sign in to (see the admin section on external authentication).  The standard parameters are `username` and `auth_password`.  You can also sign into an account using any of its registered contact infos.  If you are reusing an existing client, use the `auth_clientid` and `auth_clientkey` parameters, else a new one will be created.  In that case, either an `auth_twofactor` code or a `recoverykey` will be required (if configured).  The command returns the Account and Client object that you logged into.  The `client` field will contain the client ID and key, while the `client.session` field will contain the session ID and key.

To be authenticated for subsequent requests, all requests must contain the `auth_sessionid` and `auth_sessionkey` fields.  Via HTTP, these must be in the POST body or cookies (or basic HTTP auth as username/password) and not the URL.  Although CLI is considered "privileged" for some operations, programming limitations dictate that a session must still be used for most others.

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

To sign out, use either the `accounts deletesession` function (if you're going to reuse the client ID), or `accounts deleteclient` (to delete both the session and the client).  The `accounts deleteallauth` function will remove all clients and sessions other than the current one.  The `accounts changepassword` function can be used to change your password when signed in.

### Two Factor Authentication

Accounts can be configured to require two factor authentication (TOTP) when creating clients (and some other tasks).  To register a new two factor device, use `accounts createtwofactor`.  This will also create a set of recovery keys.  To "activate" the two factor registration, use `accounts verifytwofactor`.  The two factor will not be required when signing in until it is verified.  Any number of two factor instances can be created.  The `accounts deletetwofactor` command will delete a registered two factor.  Use `accounts createrecoverykeys` to create additional recovery keys if required.  The recovery key can be used in place of `auth_twofactor` when signing in if the two factor device is lost.

### Account Cryptography

Account-based server-side cryptography can be enabled for individual accounts.  If enabled, all two factor TOTP secrets will be stored encrypted in the database.  It can also be used by other apps, e.g. for files app storage credential encryption.  Encryption is done server-side, so it still requires trust in the server, but it can prevent secrets from being stolen out of the database.  

The encryption scheme involves the account being assigned a "master key".  This master key can be used to encrypt values in the database, e.g. the two factor secret key.  The master key is stored in the database, wrapped by a number of "key sources".  These key sources can be the account's password, a recovery key, or a session key.  All of these are stored as hashes so the master key is not effectively not retrievable from the database.  When sessions or recovery keys are created, the master key is unlocked by the account's password and then re-wrapped with the new key.  Then when requests are made that provide the session key, crypto can be unlocked and accessed in memory for that request.

To enable crypto on an account, use `accounts enablecrypto`.  This will delete all existing recovery keys and sessions other than the current one. It will also return a new set of recovery keys and re-store all two factor secrets in encrypted form.  To disable crypto, use `accounts disablecrypto`.  This function will attempt to re-store in unencrypted form all encrypted secrets in the database.

### Password Recovery

Firstly, note that recovery keys are deleted after they are used (single-use).  Password recovery is done using the `accounts changepassword` function when not signed in.  This requires a recovery key.  If you don't have a recovery key, you can use the `accounts emailrecovery` function to receive a new recovery key via email.  This will NOT work if a) you don't have contact information configured or b) account crypto is enabled.  

### Account/Group Search

Authenticated users can search for other accounts or groups using the `accounts searchaccounts` or `accounts searchgroups` commands, e.g. to facilitate sharing content.  This can be enabled/disabled by the granular `accountsearch` and `groupsearch` config.  These configs also control the minimum number of characters required to be input before matches will start being returned.  Searches can match an account's username, full name, or public contact infos.  The `accounts getaccount` command also allows fetching basic info for other accounts from their ID.  

## Administration

Administrators can "masquerade" as other users using the `auth_sudouser` request parameter.  Set it to the ID of the account you wish to impersonate, and the request will appear as if it was made by that account.  This works with any function, though you will not be able to do anything that requires unlocking the account's crypto.  This can be used e.g. to delete another account.

### Global Config

### Account Groups

### Granular Config

### External Authentication

### Account Whitelist


TODO all config defaults
TODO make sure all config is mentioned