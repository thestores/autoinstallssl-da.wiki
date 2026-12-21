# Administrator Page

**Extra Features → AutoInstall SSL** at administrator level.

![Administrator overview](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-overview.jpg)
*The overview: notices at the top, the server certificate, the counters and every certificate on the server.*

## Overview

Every certificate on the server, with its customer, domain, status, expiry date and the time its order was last read.

The numbers at the top count:

| Counter | What it counts |
|---|---|
| Certificates of N customers | All certificates the plugin looks after. |
| Active | Installed and working. |
| In progress | Waiting for validation or issue. |
| Need attention | Something needs the customer or you. |
| End within 30 days | The order behind the certificate ends soon. |
| Orders to renew | Orders that ended or are about to: the customer needs a new token. |

**Order last read** is the last time the order was read from the certificate service. Issued certificates are read once a day; the background job itself runs every five minutes.

## Buttons

- **Add or manage certificates** opens the customer pages of your own account. To work on a customer's certificate, log in as that customer.
- **Log** shows what the background runs did lately.
- **Settings**: see [Settings](Settings).
- **Updates**: see [Updates](Updates).
- **Check all customers now** starts a background run at once instead of waiting up to five minutes.

## Notices

The top of the page tells you when something needs you:

- **Orders of AutoInstall SSL 2.0 found**: see [Moving Orders from 2.0](Moving-Orders-from-2.0).
- **TheSSLStore tokens need your API credentials**: see [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
- **Test mode is on**: see [Test Mode](Test-Mode).
- **A new version is available**: see [Updates](Updates).
- **The scheduled task is missing** or **has not finished a run for over an hour**: see [Troubleshooting](Troubleshooting).
- **DirectAdmin is older than 1.712**: see [Requirements](Requirements).

## Server certificate

The card under the notices is about the certificate of the server's own host name. See [Server Certificate](Server-Certificate).
