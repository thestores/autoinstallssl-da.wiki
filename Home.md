# AutoInstall SSL for DirectAdmin

Your customers install and keep their SSL certificates on their websites by themselves, inside DirectAdmin.

A customer buys a certificate, gets a **token**, and pastes it into **AutoInstall SSL** in DirectAdmin. The plugin does the rest: it proves that the domain belongs to the customer, installs the certificate, replaces it when it is reissued or renewed, and sends an e-mail when something needs attention.

The plugin works with certificate tokens of **TheSSLStore** and **GoGetSSL**.

**Latest version:** 4.1.0 (21 December 2026). Download `autoinstallssl.tar.gz` from the [releases on GitHub](https://github.com/thestores/autoinstallssl-da/releases) ([direct link to the newest package](https://github.com/thestores/autoinstallssl-da/releases/latest/download/autoinstallssl.tar.gz)).
**Requires:** DirectAdmin 1.712 or later ([Requirements](Requirements)).

![The customer's certificate list](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificates.jpg)
*The customer's page: every certificate with its state, and what needs attention at the top.*

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **New to the plugin** | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install and issue a first certificate)<br>3. [Settings](Settings) |
| **Running AutoInstall SSL 2.0** on your server | 1. [Updating from 2.0](Updating-from-2.0)<br>2. [Moving Orders from 2.0](Moving-Orders-from-2.0) |
| **A customer** with a token in hand | [Adding a Certificate](Adding-a-Certificate) |
| **Looking for an answer** | [Troubleshooting](Troubleshooting), [FAQ](FAQ), or the topic in the sidebar |
| **Not sure what a word means** (token, order, validation, reissue) | [Glossary](Glossary) |

## What the plugin takes care of

- **The whole certificate journey.** The token is saved once. The plugin creates the key, sends the request, proves the domain (file, DNS record or approval e-mail), installs the certificate and replaces it before it expires. See [Adding a Certificate](Adding-a-Certificate).
- **No open browser needed.** A background job runs every ten minutes and carries every order on. See [How It Works](How-It-Works).
- **Less support work.** Customers follow the order, download the certificate, replace it and renew it on their own. They get an e-mail before an order ends and when something is stuck. See [E-mail Alerts](E-mail-Alerts).
- **Your brand.** Your name, logo, colour, support link and renewal link on the customer pages. See [Branding](Branding).
- **The server's own certificate.** The host name (panel on port 2222, mail, FTP) can get a certificate from a token too. See [Server Certificate](Server-Certificate).
- **ACME subscriptions.** Customers connect an ACME subscription once, and DirectAdmin gets and renews the certificates. See [ACME Subscriptions](ACME-Subscriptions).
- **Signed updates.** New versions install from the administrator page, by hand or automatically, only with a valid publisher signature. See [Updates](Updates).
- **Safe testing.** [Test Mode](Test-Mode) checks tokens against the test environment.

## Version 4 and version 2.0

Version 4 is the next version of AutoInstall SSL 2.0 for DirectAdmin: the same name and the same plugin ID, with new code. It takes the place of 2.0 on the server, and 2.0 is not continued. See [Updating from 2.0](Updating-from-2.0).

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- Customers use the support link at the bottom of their page (you set it in [Settings](Settings)).
- Hosting providers contact the seller of their reseller account: TheSSLStore or GoGetSSL support.
