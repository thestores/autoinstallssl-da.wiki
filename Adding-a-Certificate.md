# Adding a Certificate

Your hosting panel installs the SSL certificate you bought and keeps it up to date. All you need is the **token** you got with your order.

## Steps

1. In DirectAdmin open **Extra Features → AutoInstall SSL** and click **+ Add certificate**.
2. Paste your token and click **Check token**, then **Continue**.

   ![Paste your token](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-add-token.jpg)

3. **Choose what to protect:**
   - **Domain:** one of your domains, subdomains or domain pointers. On a single-domain certificate the `www.` address is included automatically. On a multi-domain certificate keep **Also protect the www. address of the domain** ticked to cover it.
   - **Extra names** (multi-domain certificates only): tick the other websites the certificate should protect. You can also tick `mail.<your domain>`, so mail programs see a valid certificate.
   - **Contact:** who the certificate authority writes to, if it needs to.
   - **Organisation** (OV and EV certificates only): the legal name and address of your organisation.
   - **How to prove you own the domain:** **Automatic** is recommended. See [Domain Validation](Domain-Validation).
   - **More options:** the key type. RSA 2048 works everywhere; ECDSA P-256 is smaller and faster.
4. Click **Issue certificate**.

## The check before the order

Before anything is sent, the plugin looks at your domain the way the certificate authority will:

- Does the domain point to this server?
- Does a CAA record block the order?
- Is a proxy in front of the website?

If something would make the order get stuck, you see what to fix. You can still tick **Place the order anyway**.

## After the order

The certificate authority checks the proof, usually within minutes. When the certificate is issued, it is installed on your website by itself. You don't need to keep the page open.

![An order in progress](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-in-progress.jpg)
*The certificate page while the order is in progress.*

The list shows each certificate's state: see [Certificate Statuses](Certificate-Statuses).

## Wildcard certificates

A wildcard certificate protects every subdomain of a domain. It is always proven with a DNS record. See [Domain Validation](Domain-Validation).

## If you already have a certificate installed

Add the token of its order. If the certificate on your website belongs to that order, the plugin takes it over with the key that is already in DirectAdmin and looks after it from then on. Nothing is reissued.

## Moved from another server

After an account is moved or restored from another server, the list says so, and nothing is checked or installed until you confirm that this server looks after your certificates.
