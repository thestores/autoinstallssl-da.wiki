# Domain Validation

Before a certificate is issued, the certificate authority must confirm that the domain is yours. This is called validation. The plugin places the proof for you wherever it can.

## The ways to prove a domain

| Choice | What happens | When it works |
|---|---|---|
| **Automatic** (recommended) | The plugin picks the way that works and places the proof. | The domain's website or its DNS is on this server. |
| **File on the website** | A small text file is placed on your website. | The website answers from this server and nothing hides the file. |
| **DNS record** | A record is added to your domain's DNS. | Always. If your DNS is hosted elsewhere, you add the record yourself; the page shows exactly what to add. |

Some orders are confirmed with an approval e-mail from the certificate authority instead. The certificate page then shows **Check your e-mail**.

## Which way is used when

- **Wildcard** names are always proven with a DNS record.
- **`mail.<domain>`** is always proven with a DNS record, because no website answers there.
- A **domain pointer that redirects** has no website of its own, so it is proven with a DNS record.
- The **server's host name** is proven with a file in the server's default website.

The certificate authorities differ: one asks for a CNAME record, another for a TXT record. The plugin adds whichever record the order needs. It never writes a CNAME record on a website's own name, nor a TXT record that reads as a mail policy (SPF, DMARC, DKIM); a validation file is always a short `.txt` file. Anything else the order asks for is shown on the certificate page to place by hand.

## DNS hosted elsewhere

If your domain's DNS is not on this server, the plugin cannot add the record. The certificate page shows the record to add: its name, type and value. Add it at your DNS provider, then click **Check again**.

## When validation waits

![Validation in progress](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-in-progress.jpg)
*While validation waits, the certificate page shows the proof in use.*

- The certificate authority usually checks within minutes.
- The plugin does not ask it again right after placing a proof. It asks once after a few minutes and then at most once an hour, because asking too often gets an order blocked for a while.
- **Check again** on the certificate page asks now.
- If validation waits for more than a day, you get an e-mail.

## If the file cannot be seen from outside

The message "A test file ... could not be seen from outside" means the certificate authority would not see it either:

- the domain points to another server;
- a redirect, firewall or proxy in front of the website hides the file;
- the domain was added a moment ago. Wait a few minutes: DirectAdmin reloads the web server for a new domain about a minute later (nginx and OpenLiteSpeed take longer).

Switch to **DNS record** if the website cannot serve the file.

## OV and EV certificates

Besides the domain, the certificate authority checks the organisation. The certificate page says **The organisation is being checked** and, when known, **The organisation is confirmed**. This part takes longer than domain validation and happens between you and the certificate authority.
