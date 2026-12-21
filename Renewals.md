# Renewals

An order runs for a period, for example one year. Two different things happen in that time, and only one of them needs you.

## Replaced automatically: the certificate

A certificate lives for a shorter time than the order. The plugin replaces it before it expires, by itself, for as long as the order runs. You do nothing.

The certificate page shows the date under **Replaced automatically**.

## Needs you: the order

When the order's period ends, there is nothing left to replace the certificate with. You buy the next period and add the new token.

1. The list shows **Renew soon**, and you get an e-mail before the order ends.
2. Buy the renewal from your hosting provider. The **Renew** button on the certificate page opens the provider's renewal page, if the provider set one.
3. On the certificate page click **I have a new token** and paste the new token.

   ![A certificate's page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificate.jpg)
   *The certificate page shows when the certificate is replaced automatically and when the order ends.*

The plugin sets the new certificate up with the same settings: the same website, names and validation method. The current certificate stays in place meanwhile, and the new one takes over when it is issued. The old entry then shows **Replaced** and can be removed.

## If the order has already ended

The certificate keeps working until its own expiry date. After that, visitors see a security warning. Add a new token as soon as you can.

## If the new order is for something else

If the new token is for another product or fewer names than the current certificate has, the page tells you before anything is sent, so you can choose which names to keep.
