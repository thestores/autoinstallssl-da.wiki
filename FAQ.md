# FAQ

![The customer's certificate list](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificates.jpg)
*The customer's page: what needs attention first, then every certificate with its state.*

## General

**What does the customer need?**
A domain in DirectAdmin and the token of a certificate order. See [Adding a Certificate](Adding-a-Certificate).

**Where does the customer get a token?**
From the seller of the certificate: you, if you sell certificates, or TheSSLStore or GoGetSSL.

**Which tokens work?**
Tokens of TheSSLStore (54 characters) and of GoGetSSL (64 characters).

**Does the customer have to keep the page open?**
No. A background job carries every order on. See [How It Works](How-It-Works).

**How long does it take?**
For a domain-validated certificate, usually a few minutes from **Issue certificate** to **Active**. OV and EV certificates take longer, because the organisation is checked too.

**Does it cost anything?**
The plugin is free. The certificates are bought from the seller.

## Version 2.0

**I run AutoInstall SSL 2.0. Is version 4 an update?**
Yes: the same name and plugin ID. The first update is done once by hand. See [Updating from 2.0](Updating-from-2.0).

**Do certificates installed by 2.0 keep working?**
Yes, they stay on the websites. For the plugin to replace and renew them, the customer adds the order's token once.

**Why does the server need my API credentials now?**
TheSSLStore tokens no longer work on their own. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).

## Certificates

**Is the certificate replaced automatically?**
Yes, before it expires, for as long as the order runs. When the order itself ends, the customer buys the next period and adds the new token. See [Renewals](Renewals).

**Can I use the certificate on another server too?**
Yes. Download it with the private key from the certificate's page. See [The Certificate Page](The-Certificate-Page).

**Does it work with wildcard certificates?**
Yes. They are proven with a DNS record. See [Domain Validation](Domain-Validation).

**My DNS is at another provider. Does it still work?**
Yes. For a file proof nothing changes. For a DNS proof the page shows the record to add at your DNS provider.

**Does the mail server get the certificate?**
On a multi-domain certificate, tick `mail.<your domain>`. DirectAdmin's mail server then uses the certificate for that name.

**What about Let's Encrypt on the same domain?**
The plugin tells DirectAdmin to leave a website alone while its certificate is there, and hands it back when the certificate is no longer needed. See [How It Works with DirectAdmin](How-It-Works-with-DirectAdmin).

**What happens when the plugin is removed?**
Certificates stay installed until they expire, and each customer's list and keys stay in their home folder. See [Removing the Plugin](Removing-the-Plugin).

## For the hosting provider

**Can customers see my prices or API key?**
No. The key stays with root, and your cost is taken out of every answer. See [Security](Security).

**Can I put my own name on it?**
Yes: name, logo, colour, support and renewal links. See [Branding](Branding).

**Can resellers use it?**
Resellers see the certificates of their own customers, read only. See [Reseller Page](Reseller-Page).

**Does it work in dark mode?**
Yes, the pages follow the Evolution skin's dark mode.

**Which DirectAdmin versions work?**
1.712 or later. See [Requirements](Requirements).
