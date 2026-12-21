# Updating from 2.0

Version 4 is the next version of AutoInstall SSL 2.0 for DirectAdmin. It has the same name and the same plugin ID (`autoinstallssl`), so it takes the place of 2.0 on the server. Version 2.0 is not continued.

DirectAdmin's Plugin Manager does not accept an upload over an installed plugin, and 2.0 has no update address. So the first update is done once by hand, in one of two ways. Every later version arrives by itself: see [Updates](Updates).

## Way 1: put the new files on the server (recommended)

As root:

    cd /root
    wget https://github.com/thestores/autoinstallssl-da/releases/latest/download/autoinstallssl.tar.gz
    tar -xzf autoinstallssl.tar.gz -C /usr/local/directadmin/plugins/autoinstallssl
    sh /usr/local/directadmin/plugins/autoinstallssl/scripts/update.sh

The last command:

- removes every file of 2.0;
- closes the plugin's folders (2.0 left them writable by every user of the server);
- keeps 2.0's mode: if 2.0 was set to **TEST**, version 4 starts in test mode too;
- sets up the background job and the sudo rule.

It ends with `Plugin Installed!`. Nothing on any website changes.

## Way 2: delete and add in the Plugin Manager

Without shell access:

1. In **Plugin Manager**, delete AutoInstall SSL 2.0.
2. **Add plugin** and upload `autoinstallssl.tar.gz` as in [Installation](Installation).

The keys 2.0 left in the customers' home folders stay, so its unfinished orders can still be moved. Only 2.0's mode setting is lost: if 2.0 was in test mode, switch **Test mode** on in [Settings](Settings).

## After the update

1. Open **Extra Features → AutoInstall SSL** at administrator level.
2. Enter your TheSSLStore Partner Code and API key in Settings. Version 2.0 worked with the token alone; TheSSLStore tokens now need the reseller's API credentials on the server. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
3. Move the orders 2.0 had not finished: [Moving Orders from 2.0](Moving-Orders-from-2.0).

   ![Orders of AutoInstall SSL 2.0](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-move.jpg)
   *The orders AutoInstall SSL 2.0 left, ready to be moved from the administrator page.*
4. Tell your customers that certificates 2.0 already installed need their token added once (see below).

## What happens to existing certificates

| Certificate | What happens |
|---|---|
| **Installed by 2.0** | It stays on the website and keeps working. Version 2.0 kept no list and no tokens, so the plugin does not know it yet. The customer adds the order's token once on the AutoInstall SSL page; the plugin takes the installed certificate's key from DirectAdmin and looks after it from then on. |
| **Ordered through 2.0, not installed yet** | You move it with one click on the administrator page. The plugin finishes it with the key 2.0 created. Nothing is reissued. |

## What is new since 2.0

- The token is saved once. Every customer has a list of certificates with their state.
- A background job carries orders on by itself: validation, issue, install, reissue and renewal.
- Tokens of TheSSLStore and of GoGetSSL are both accepted.
- Validation by file, DNS record or approval e-mail; wildcard certificates are validated by DNS.
- The plugin notices changes in DirectAdmin: domains and users removed or restored, a certificate replaced by hand.
- E-mail alerts before a certificate ends and when an order needs attention.
- ACME subscriptions per domain.
- Administrator pages: overview of all customers, settings (name, logo, colour, support and renewal links), logs. Resellers see their own customers.
- Signed updates from the administrator page.
