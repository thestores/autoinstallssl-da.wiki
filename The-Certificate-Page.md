# The Certificate Page

Click a certificate on the list to open its page.

![A certificate's page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificate.jpg)

## What it shows

- **Covered names:** every name on the certificate.
- **Details:** issue and expiry dates, when it is replaced automatically, the website it is installed on, the order's period and end date, and the order reference.
- A notice at the top when something needs you, with what to do.
- **Not in this certificate:** shown when a name that was ordered is missing from the installed certificate, with what to do (since 4.1.0).

## Download

For using the certificate somewhere else as well, for example on another server or a load balancer. Your website here needs none of these files.

- **Certificate (.crt)**
- **Intermediate certificates**
- **Certificate with intermediates**
- **With the private key...**: a PFX file protected with a password you choose.

## Replace certificate

The certificate is replaced automatically before it expires. Use **Replace certificate...** only when you need a new one right away, for example with a new key or other names. The new certificate replaces the old one by itself.

## Renew

**I have a new token** adds the token of your renewal order. The new certificate takes over when it is issued. See [Renewals](Renewals).

## Check again

Asks the certificate authority now instead of waiting for the next check. Shown while the order waits for validation.

## Activity

Opens the list of what was done for this certificate. See [Activity](Activity).

## Remove from this list

Stops the plugin looking after this certificate. The certificate stays on the website until it ends.

## If another certificate shows up

If someone installs a different certificate on your website while your order is live, the plugin puts yours back within minutes. If you want to keep the other one, choose **Keep it** on the certificate's page.

## If the certificate was replaced somewhere else

If a new certificate is issued for your order somewhere else (for example in your provider's client area, with a private key made there), the page shows **Needs your decision**. Your website keeps its current certificate. Choose:

- **Take over here:** a new certificate is requested with a key of this server. From then on this server replaces it before it ends.
- **I uploaded the key:** install the new certificate in DirectAdmin yourself (SSL Certificates, paste the certificate together with its private key), then press the button. The plugin picks it up and adds the intermediate certificates.
- **Leave it to the other system:** this server stops replacing the certificate and only installs a new version once its key is here.
