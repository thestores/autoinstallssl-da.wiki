<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/autoinstall-ssl-directadmin.png" alt="AutoInstall SSL for DirectAdmin" width="460">
</p>

<p align="center"><b>Paid SSL certificates in DirectAdmin, set up by pasting one token.</b></p>

<p align="center">Works with certificates from</p>
<p align="center">
  <a href="https://www.thesslstore.com/"><img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/thesslstore.png" alt="The SSL Store" height="56"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.gogetssl.com/"><img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/gogetssl.png" alt="GoGetSSL" height="56"></a>
</p>

AutoInstall SSL is a DirectAdmin plugin for hosting providers who sell SSL certificates. One plugin serves both **TheSSLStore** and **GoGetSSL** partners: it recognises each provider's tokens by itself, and you can sell from either one or both on the same server.

You sell a certificate, and your customer gets a **token**. In DirectAdmin the customer pastes the token and picks the website. The plugin does the rest: it creates the private key on your server, places the order, proves the domain to the certificate authority, installs the certificate and replaces it before it ends. Nobody copies a CSR, a key or a certificate by hand.

**Version:** 4.2.1 (22 December 2026), the next version after AutoInstall SSL 2.0 ([Updating from 2.0](Updating-from-2.0)).<br>
**Requires:** DirectAdmin 1.712 or later ([Requirements](Requirements)).<br>
**Download:** [latest release](https://github.com/thestores/autoinstallssl-da/releases/latest) ([direct link to the package](https://github.com/thestores/autoinstallssl-da/releases/latest/download/autoinstallssl.tar.gz)) · [Installation](Installation)

![The customer's certificate list](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificates.jpg)
*The customer's page in DirectAdmin: every certificate with its state and expiry date.*

## Key benefits

**For you, the hosting provider**

- **Sell SSL without support work.** No CSR tickets, no files sent by e-mail, no "how do I install it" questions. The customer pastes a token; the plugin does everything else.
- **Certificates that do not run out unnoticed.** Each certificate is replaced before it expires for as long as the order runs, and the customer gets an e-mail in time when the order itself needs a renewal. See [Renewals](Renewals) and [E-mail Alerts](E-mail-Alerts).
- **Your brand.** Your name, logo, colour, support link and renewal link on the customer pages. See [Branding](Branding).
- **Both providers in one plugin.** TheSSLStore and GoGetSSL tokens work side by side.
- **Everything in view.** One overview of every account's certificates for the administrator, and one for each reseller. See [Administrator Page](Administrator-Page) and [Reseller Page](Reseller-Page).
- **Signed updates.** New versions install from the administrator page, by hand or automatically, only with a valid publisher signature. See [Updates](Updates).
- **The server's own certificate.** The host name (panel on port 2222, mail, FTP) can get a certificate from a token too. See [Server Certificate](Server-Certificate).
- **Safe testing.** [Test Mode](Test-Mode) checks tokens against the test environment.

![Administrator overview](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-overview.jpg)
*The administrator overview.*

**For your customers, the website owners**

- **One token, no technical steps.** The token is saved once; nothing has to be pasted again. See [Adding a Certificate](Adding-a-Certificate).
- **Validation done for them.** A validation file or DNS record is put in place by itself; an approval e-mail is the other way. See [Domain Validation](Domain-Validation).
- **No open browser needed.** A background job runs every five minutes and carries every order on. See [How It Works](How-It-Works).
- **Clear status.** Every certificate shows what it covers, when it ends and what, if anything, needs attention. See [The Certificate Page](The-Certificate-Page).
- **ACME subscriptions.** A customer connects an ACME subscription once, and DirectAdmin gets and renews the certificates. See [ACME Subscriptions](ACME-Subscriptions).

![A certificate's page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificate.jpg)
*A certificate's page: covered names, dates, downloads.*

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **New to the plugin** | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install and issue a first certificate)<br>3. [Settings](Settings) |
| **Running AutoInstall SSL 2.0** on your server | 1. [Updating from 2.0](Updating-from-2.0)<br>2. [Moving Orders from 2.0](Moving-Orders-from-2.0) |
| **A customer** with a token in hand | [Adding a Certificate](Adding-a-Certificate) |
| **Looking for an answer** | [Troubleshooting](Troubleshooting), [FAQ](FAQ), or the topic in the sidebar |
| **Not sure what a word means** (token, order, validation, reissue) | [Glossary](Glossary) |

## Version 4 and version 2.0

Version 4 is the next version of AutoInstall SSL 2.0 for DirectAdmin: the same name and the same plugin ID, with new code. It takes the place of 2.0 on the server, and 2.0 is not continued. See [Updating from 2.0](Updating-from-2.0).

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- Customers use the support link at the bottom of their page (you set it in [Settings](Settings)).
- Hosting providers write to apisupport@thesslstore.com, for TheSSLStore and GoGetSSL partners alike.
