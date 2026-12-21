# Release Notes

Version 4 continues AutoInstall SSL 2.0 for DirectAdmin. Packages: [releases on GitHub](https://github.com/thestores/autoinstallssl-da/releases).

## 4.1.2 (2026-12-21)

- DirectAdmin's events (a certificate saved, a domain, subdomain or pointer removed, a user restored) are now
  queued: many events at once give one background run for that user, never one run per event, and DirectAdmin's own
  action is never held up by the plugin. A run that was stopped keeps what it was asked to look at.
- A background run that takes too long is stopped together with everything it started.
- Certificates are never given back to DirectAdmin's own certificates while DirectAdmin did not list every website
  of the account (a website it left out once is no longer taken for removed), and never while the page installs
  one at the same moment.
- The page and the background run no longer overwrite each other's changes to the plugin's own records (skip
  list, ACME subscription settings, moved 2.0 orders, update state).
- ACME subscription: the background run compares the settings with DirectAdmin only when something changed or once
  an hour, and reads each domain's certificate at most hourly (the page shows them fresh).
- Validation: a validation file is always a short .txt file; DNS validation never writes a CNAME on a website's own
  name nor a TXT record that reads as a mail policy (SPF, DMARC, DKIM).
- Server certificate: DirectAdmin's own ACME is switched off before the certificate is installed and switched back
  on when the install fails.
- Updating: waits for a running background run, and the copy kept for going back no longer includes the settings
  and API credentials. Installing never removes or hands over the plugin's settings folder.
- Moving orders from 2.0: "Move" for one user also moves at most a batch at a time.
- Shared core 4.1.1-dev, unchanged (349 tests); 37 new tests of the DirectAdmin part.

## 4.1.1 (2026-12-21)

- The background job now runs every 5 minutes instead of every 10, so an order waiting for its certificate is
  looked at every 5 minutes and a new certificate is installed sooner. A certificate that is installed is still
  read once a day. The update changes the schedule by itself.
- Shared core 4.1.1-dev (349 tests).

## 4.1.0 (2026-12-21)

- GoGetSSL tokens: the plugin now reads the product's rules of the order (validation type, whether a wildcard is
  allowed, the ways to prove the domain) with the token alone, as it already did for TheSSLStore tokens. The order
  form offers only what the product allows. Certificates already on the list get the rules at their next check.
- Certificate page: says when a name that was ordered is not in the installed certificate (the certificate
  authority left it out), with what to do.
- E-mail alert, once, when an order is cancelled before its certificate was installed.
- A proof the customer chose on the page while the background job was running is no longer undone by that run.
- Shared core 4.1.0-dev (349 tests).

## 4.0.1 (2026-12-20)

- Dark skin: the plugin's pages take dark colours when DirectAdmin's Evolution skin is in dark mode (all three
  levels). A hosting provider's own logo gets a light plate there.
- Activity: the same warning or error is written once in six hours instead of at every background run (for example
  "No API credentials are saved for this server" every ten minutes).
- Coming from 2.0 that was set to test mode: this version starts in test mode too, so 2.0's test orders can be moved
  right away.
- The package can be downloaded from the releases of https://github.com/thestores/autoinstallssl-da; the
  administrator guide gives the commands for updating a server that has 2.0.
- Administrator and reseller overview: the column "Last checked" is now "Order last read", with a note on how often
  orders are read (it is not the time of the last background run).
- After an install through DirectAdmin's plugin manager API the plugin is marked as installed.

## 4.0.0 (2026-12-20)

AutoInstall SSL for DirectAdmin 4.0.0 is the version after 2.0: the same name and plugin ID, written anew. It takes
the place of 2.0 on the server; 2.0 is not continued.

Since 2.0:
- The token is saved once. Every customer has a list of certificates with their state; nothing has to be pasted again.
- A background job (every ten minutes; every five since 4.1.1) carries orders on by itself: validation, issue, install, reissue and renewal.
- Tokens of TheSSLStore and of GoGetSSL are both accepted.
- Validation by file, DNS record or approval e-mail; wildcard certificates are validated by DNS.
- The plugin notices changes in DirectAdmin (domains and users removed or restored, a certificate replaced by hand).
- E-mail alerts before a certificate ends and when an order needs attention.
- ACME subscriptions per domain.
- Administrator pages: overview of all customers, settings (name, logo, colour, support and renewal links), logs.
  Resellers see their own customers.
- Signed updates from the administrator page, by hand or automatically.
- Security: 2.0 left its folders writable by every user of the server; the install closes them and removes every
  file of 2.0. Reseller API credentials stay with root.

Coming from 2.0:
- DirectAdmin's Plugin Manager refuses an upload over an installed plugin with the same ID. Either delete 2.0 there
  and add autoinstallssl.tar.gz, or (as root) unpack the package over 2.0's folder and run scripts/update.sh, which
  also keeps 2.0's mode (live or test).
- 2.0 kept no tokens. Orders it sent but did not install yet are moved on "Orders of AutoInstall SSL 2.0" once the
  reseller API credentials are saved in Settings. For a certificate 2.0 already installed, the customer adds the
  token once on the page; the plugin takes the key from the installed certificate and nothing is reissued.
- Needs DirectAdmin 1.712 or later.

Also in this version: the shared code is the one of AutoInstall SSL for cPanel 0.44.1.

## 2.0 (2023)

The earlier AutoInstall SSL for DirectAdmin by TheSSLStore. Not continued; version 4 takes its place. See [Updating from 2.0](Updating-from-2.0).
