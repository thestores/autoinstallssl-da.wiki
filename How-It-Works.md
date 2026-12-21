# How It Works

AutoInstall SSL connects three parties: the customer who owns a website, you as the hosting provider, and the certificate service of TheSSLStore or GoGetSSL.

## The token

Every certificate order has a **token**: a code the buyer receives after the purchase. The token names one order and nothing else. Whoever holds it can set that one certificate up.

- A **TheSSLStore** token has 54 characters.
- A **GoGetSSL** token has 64 characters.

The customer pastes the token into AutoInstall SSL once. The plugin saves it in the customer's home folder and never asks for it again.

## What happens after the token is pasted

1. **Check.** The plugin reads the order behind the token: which product it is, how many names it covers and how it may be validated.
2. **Choose.** The customer picks the website, any extra names, a contact and how to prove the domain.
3. **Pre-flight.** Before anything is sent, the plugin looks at the domain the way the certificate authority will: does it point to this server, does a CAA record block the order, is a proxy in front of the website.
4. **Order.** The plugin creates a private key on the server and sends the certificate request.
5. **Validation.** The plugin places the proof (a file on the website or a DNS record) and the certificate authority checks it, usually within minutes.
6. **Install.** When the certificate is issued, the plugin installs it on the website through DirectAdmin's own TLS settings.
7. **Keep.** The plugin replaces the certificate before it expires for as long as the order runs, and tells the customer when the order itself ends.

![An order in progress](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-in-progress.jpg)
*An order in progress: the page says which step it is at and what, if anything, the customer has to do.*

## The background job

The install adds a job that runs **every five minutes**. For each customer with certificates it checks waiting orders, installs issued certificates, replaces and renews them, and sends alerts. The customer does not need to keep a page open, and a closed browser never stops an order.

Issued certificates are quiet: their order is read once a day. Orders in progress are read at every run.

## Who sees what

| Level | Page | What it shows |
|---|---|---|
| User | Extra Features → AutoInstall SSL | The customer's own certificates: add a token, follow the order, download, replace, renew. |
| Reseller | Extra Features → AutoInstall SSL | The certificates of the reseller's customers and of the reseller's own account. Read only. |
| Administrator | Extra Features → AutoInstall SSL | Every customer's certificates, the server certificate, settings, updates and the log. |

## What stays where

- The customer's token, certificate list and private keys stay in the customer's home folder (`~/.sslplugin`), readable only by that customer.
- Your settings and, if you use TheSSLStore tokens, your reseller API credentials stay with root in the plugin's data folder.

See [Security](Security) and [How It Works with DirectAdmin](How-It-Works-with-DirectAdmin) for the details.
