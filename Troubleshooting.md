# Troubleshooting

## Install and update

| What you see | What to do |
|---|---|
| "Please upload the package as autoinstallssl.tar.gz" | The file had another name. Remove the entry and upload the file again under exactly that name. |
| The Plugin Manager refuses the upload: the plugin already exists | The server has AutoInstall SSL 2.0 or an installed version. See [Updating from 2.0](Updating-from-2.0), or use [Updates](Updates). |
| "DirectAdmin X is older than 1.712" | The plugin is installed, but update DirectAdmin. See [Requirements](Requirements). |
| "sudo is not installed" | Install sudo, then install the plugin again. Until then TheSSLStore tokens do not work. |
| An update was not installed | Open **Updates**: it says why (signature, checksum, the new version did not start). The previous version stays in place. |
| The menu entry is missing | Check that the plugin is **active** in the Plugin Manager. |

## Background job

| What you see | What to do |
|---|---|
| "The scheduled task is missing" | Install the same version again; it puts `/etc/cron.d/autoinstallssl` back. |
| "The background job has not finished a run for over an hour" | Check the **Log** page and that cron runs on the server (`/etc/cron.d/autoinstallssl`). |
| Nothing moves for one customer | Open **Activity** on that customer's page (log in as the customer). |

## Tokens

| What you see | What to do |
|---|---|
| The token is not accepted | Check that it is complete (54 or 64 characters) and that [Test Mode](Test-Mode) matches the token: a live token needs live mode. |
| "The hosting provider has not finished the setup yet" / "No API credentials are saved for this server" | Save your TheSSLStore Partner Code and API key in Settings. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials). |
| The token is already used on another server | The order is looked after elsewhere. The customer decides on the certificate page which server keeps it. |

## Orders and validation

| What you see | What to do |
|---|---|
| "A test file ... could not be seen from outside" | The domain points to another server, or a redirect, firewall or proxy hides the file. For a domain added a moment ago, wait a few minutes. Or switch to a DNS record. See [Domain Validation](Domain-Validation). |
| Validation waits | If the DNS is hosted elsewhere, add the record the page shows. Then **Check again**. |
| A CAA record blocks the order | Change the domain's CAA record to allow the certificate authority, or remove it. |
| **Check your e-mail** | The certificate authority sent an approval e-mail. Open it and confirm. |
| **The organisation is being checked** | OV and EV orders wait for the certificate authority's own checks. |

## Installed certificates

| What you see | What to do |
|---|---|
| "The certificate could not be installed ... does not chain to a trusted root" | A test certificate: DirectAdmin refuses some of them. Live certificates are not affected. See [Test Mode](Test-Mode). |
| "None of the names on this certificate is a website of this account" | The domain was removed or moved to another account. Add it back, or remove the entry. |
| **Needs your decision** | A new certificate for the order was issued elsewhere. See [The Certificate Page](The-Certificate-Page). |
| Another certificate keeps coming back | Someone installs one by hand, and the plugin puts its own back. Choose **Keep it** to keep the other one. |
| **Renew soon** / **Order ended** | Buy the next period and add the new token. See [Renewals](Renewals). |

## E-mails

| What you see | What to do |
|---|---|
| Customers get no alerts | Check **Alert e-mails** in Settings, the customer's own **E-mail alerts** choice, and the server's mail system. Add your address under **Send a copy to** to see what goes out. |

## Asking for help

Have these ready:

- the plugin version (administrator page, bottom) and the DirectAdmin version;
- the **Code** from the customer's Activity list, if there is one;
- what the page said, word for word.

Customers use the support link at the bottom of their page. Hosting providers write to apisupport@thesslstore.com, for TheSSLStore and GoGetSSL partners alike.
