All API calls and their parameters are documented via the `server usage` command and [published here](https://lightray22.github.io/andromeda-server-docs/USAGE.txt).  The exact output format of each call is documented in the header of its corresponding app function and not in this wiki.  

For example the `accounts getaccount` function is listed [here](https://lightray22.github.io/andromeda-server-docs/doctum_build/Andromeda/Apps/Accounts/AccountsApp.html#method_GetAccount). It mentions that it returns an `Account` object and links to `Account::GetClientObject` [here](https://lightray22.github.io/andromeda-server-docs/doctum_build/Andromeda/Apps/Accounts/Account.html#method_GetClientObject), where the actual JSON output format is listed.

The wiki details usage of the backend as an administrator, not internal programming details.

## App Details
* [[Core and Server App|Core and Server App]] - server management
* [[Accounts App|Accounts App]] - authentication
* [[Files App|Files App]] - cloud filesystem

## Development
[[Development|Development]]