# ACME Subscriptions

An ACME subscription is another way to buy certificates: instead of one token per certificate, you get an ACME server address and an account key (EAB), and certificates are issued and renewed automatically for your domains.

![ACME subscription](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-acme.jpg)

## Connect a subscription

1. Open **AutoInstall SSL → ACME subscription**.
2. Paste what your certificate seller shows for the subscription: the **ACME server address**, the **EAB key ID** and the **EAB HMAC key**.
3. The first time, the certificate authority's terms are shown. Tick that you accept them and connect again.

## What happens then

- The plugin puts the subscription into DirectAdmin's own ACME settings of each of your domains, and DirectAdmin gets the certificates (domain and www) and renews them, the way it does for Let's Encrypt.
- A domain without a valid certificate gets one within a few minutes.
- A domain that has a valid certificate switches at DirectAdmin's next renewal of it. The page shows the date.

## Good to know

- Subdomains and domain pointers follow their domain.
- mail, ftp, pop and smtp names are left out while the subscription is used, so a name the subscription lacks does not fail the whole order.
- A domain that a certificate order of yours already looks after is left alone.
- Switch single domains off on the same page. They go back to what they had before.
- **Remove** takes the subscription away. Your domains get their earlier settings back, and the certificates already on them stay until DirectAdmin renews them.
- The HMAC key is kept in your home folder (readable only by you) and in DirectAdmin's settings of the domain.

## Which ACME servers work

DirectAdmin works with the ACME servers of Sectigo (DV, OV, EV), DigiCert, GlobalSign, Google, SSL.com, Actalis and ZeroSSL. Subscriptions of TheSSLStore and GoGetSSL use Sectigo and DigiCert.

## Requirements

DirectAdmin 1.711 or later (ACME settings with EAB keys per domain). See [Requirements](Requirements).

## For the hosting provider

Nothing is needed from you. These domains show in the overview with the others.

The plugin uses DirectAdmin's own ACME client on purpose. DirectAdmin answers the ACME challenge address of every website from one root folder, so a customer cannot place the proof there, and a customer who could would be able to prove other customers' domains.
