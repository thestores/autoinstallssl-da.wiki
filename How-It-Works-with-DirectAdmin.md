# How It Works with DirectAdmin

The plugin uses DirectAdmin's own settings and tools wherever they exist, so the two do not work against each other.

## Websites

Every website is one certificate slot in DirectAdmin's TLS settings:

| Website | Covered |
|---|---|
| **Domains** (main and addon) | The domain and its `www.` address. |
| **Subdomains** | The subdomain. |
| **Domain pointers (alias)** | The pointer and its `www.` address; it uses the domain's folder. |
| **Domain pointers (redirect)** | The pointer. It has no folder, so it is proven with a DNS record. |

Subdomains of pointers are not offered.

## Installing

Certificates go in through DirectAdmin's own TLS settings, one entry per website. The plugin puts the website on DirectAdmin's Let's Encrypt skip list, so DirectAdmin's automatic certificates leave it alone.

DirectAdmin keeps no private keys of its own for these entries. The plugin keeps them in the customer's home folder.

## Mail

On multi-name orders customers can add `mail.<domain>`. DirectAdmin's mail server picks its certificate by name, so it then uses the certificate for that name by itself. Nothing extra is installed.

## Proof

The plugin places a validation file on the website. If the website can't serve one, or the customer asks for DNS, it adds a DNS record in the domain's DirectAdmin zone instead. When the DNS is hosted elsewhere, the customer adds the record by hand. See [Domain Validation](Domain-Validation).

## Handing a website back

When a certificate is no longer needed (the order ended, the certificate was removed, or a renewal went to other websites), the plugin takes the website off the skip list and asks DirectAdmin for its own certificate again. It does this only while the plugin's certificate is still the one in place, and never while DirectAdmin did not list all of the user's websites at that moment.

## When someone else installs a certificate

DirectAdmin reports every saved certificate (from 1.712). The plugin queues the event and compares the certificate with its own a minute later. Many events at once (DirectAdmin renewing many certificates at night) give one run per user, never one run per event, and DirectAdmin's own action never waits for the plugin. A certificate that replaced the plugin's while the order is live is put back within minutes. The customer can choose to keep the other one instead.

## Removed users, domains and pointers

The plugin notices them through DirectAdmin's events and takes them out of the overview. A restored user is picked up again.

## The server's host name

See [Server Certificate](Server-Certificate).

## ACME subscriptions

They are written into DirectAdmin's own ACME settings per domain, and DirectAdmin does the rest. See [ACME Subscriptions](ACME-Subscriptions).

## Web servers

Apache, nginx + Apache, nginx and OpenLiteSpeed are tested. After a domain is added, DirectAdmin reloads the web server about a minute later (nginx and OpenLiteSpeed take longer), so an order placed in that minute may be told to wait.
