# TheSSLStore API Credentials

TheSSLStore certificate tokens (54 characters) do not work on their own. Every call for such a token is made by your server with your TheSSLStore reseller **Partner Code** and **API key**.

GoGetSSL tokens (64 characters) need nothing here.

## Entering them

1. Find the Partner Code and API key in the API settings of your TheSSLStore reseller account.
2. In **Settings → TheSSLStore API credentials**, enter the pair for **Live**. If you use [Test Mode](Test-Mode), enter the test pair under **Test** as well.
3. Click **Save and try the credentials**. Each pair is tried at once, and the page says whether it works.

Leave the API key field empty to keep the saved key. The key is never shown again.

## Without credentials

- Customers with a TheSSLStore token are told that the hosting provider has not finished the setup yet.
- Nothing is lost. Everything is tried again once the credentials are saved.
- The administrator overview shows a notice while the credentials for the current mode are missing.

## How the key is kept away from customers

- The key is stored for root only (`data/credentials.json`, mode 0600) and never reaches a user.
- A customer's page and background run never call the certificate service with your credentials themselves. They hand each call to the plugin's **root relay** through `sudo`.
- The install adds `/etc/sudoers.d/autoinstallssl`. It lets every user run exactly one command as root, the relay, and nothing else. The rule is checked with `visudo` before it is put in place and removed with the plugin.
- The relay:
  - checks first that the customer's token belongs to the order;
  - allows only the plugin's own calls, on that one order;
  - takes your cost out of every answer;
  - blocks a user for the rest of the hour after 30 wrong tokens.

## What else the credentials are used for

- **Product rules.** The server reads your TheSSLStore product list once a day, so the order form knows each product's rules (validation type, wildcard, validation methods). Prices are not kept and never reach a user.
- **Moving orders from 2.0.** See [Moving Orders from 2.0](Moving-Orders-from-2.0).

## Without sudo

Without `sudo` on the server the install says so. TheSSLStore tokens then wait until sudo is installed and the plugin is installed again.
