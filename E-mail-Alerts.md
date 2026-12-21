# E-mail Alerts

The plugin writes to the customer when something needs attention. Each alert is sent once.

![E-mail alerts](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-email-alerts.jpg)

## When an e-mail is sent

| Alert | When |
|---|---|
| **The order ends soon** | Before the order's period ends, so there is time to renew. |
| **Validation is waiting** | The certificate authority has not confirmed the domain for more than a day. |
| **Install or replacement keeps failing** | The certificate is issued but could not be put on the website. |
| **The certificate is about to expire** | The certificate ends soon and no replacement is in place. |

The same points show in the **Needs your attention** box on the certificate list.

Since 4.1.0 one more e-mail is sent, once, when an order is cancelled before its certificate was installed: no certificate will come from that order, and nothing was changed on the website.

## For the customer

- Alerts go to your DirectAdmin contact address.
- Under **E-mail alerts** on the certificate list you can send them to another address or switch them off.
- The e-mails follow the language you chose in DirectAdmin. See [Languages](Languages).

## For the hosting provider

- **Alert e-mails** in [Settings](Settings) switches them on or off for the whole server.
- **Send a copy to** sends you a copy of every alert.
- The e-mails carry your name from the settings and no seller name. The renewal link is the **Renewal page** you set.
- They are sent through the server's own mail system, from the address of the customer's reseller (or of the administrator who created the account).
- The server needs a working mail system. See [Requirements](Requirements).
