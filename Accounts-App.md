The accounts app handles user account and privilege management.  It provides an authentication service that other apps can use.  It also keeps track of user contact information, and provides two-factor authentication, account-based server-side cryptography, multi-client/session management, and granular per-account/per-group configuration.  Authentication can be done via external authentication services. 

## User Functions

The primary function `accounts getaccount` with no arguments returns the Account object you were authenticated as.  If it returns null, you are unauthenticated to the server.

### Account Creation

### Contact Information

TODO setfullname also

### Account Search

### Clients and Sessions

This section handles the user-facing API for signing in/out.

TODO mention basic-auth

### Password Recovery

### Account Cryptography

### Two Factor Authentication

TODO other users of GetAccount

## Administration

TODO sudo-user

### Account Groups

### Account/Group Config

### External Authentication

### Account Whitelist

### Other Config

