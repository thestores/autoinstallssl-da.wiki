# Security

## Who runs what

- **All certificate work runs as the customer, never as root.** That covers the customer pages and the background run for that customer.
- **Root runs only the schedule.** It starts each customer's run and keeps the overview for the administrator page. Root opens nothing in a home folder.
- **The one exception** is the TheSSLStore relay: a single root command every user may run through sudo. It keeps your API credentials away from the users and checks every request. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).

## Private keys and tokens

- Private keys, tokens and the certificate list stay in the customer's home folder (`~/.sslplugin`), readable only by that customer.
- A file with a private key is only ever sent as the answer to a form tied to the customer's own DirectAdmin session.
- Tokens are never shown or logged. Secrets are masked before anything reaches a log.

## Sessions and forms

- Every form, for users and administrators, is tied to the DirectAdmin session.
- For the background run, root asks DirectAdmin for a short-lived login key for that customer. It is passed to the run only and never written to disk. Calls go to the local DirectAdmin only.
- All output is escaped.

## Your settings

- The plugin's data folder belongs to root. Only what the customer pages need (the settings, the logo) is readable by others; everything else is root only.
- The TheSSLStore API key is stored for root only and is never shown again.
- A reseller's page reads only that reseller's own list.

## Updates

- Installed only with a valid publisher signature.
- Never the same or an older version.
- Every file of the package is checked against the signed list.
- The previous version is kept to go back to.

See [Updates](Updates).

## What changed since 2.0

AutoInstall SSL 2.0 left its folders writable by every user of the server. Installing version 4 closes them, removes every file of 2.0 and trusts nothing found there. See [Updating from 2.0](Updating-from-2.0).

## Moving orders from 2.0

An order number found in a customer's home folder could name someone else's order. The plugin checks, as root, that the order's names are that customer's domains before the token is given to the customer. See [Moving Orders from 2.0](Moving-Orders-from-2.0).

## Reporting a problem

Please report a security problem to apisupport@thesslstore.com (TheSSLStore and GoGetSSL partners alike), not in a public issue.
