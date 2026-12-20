# Moving Orders from 2.0

AutoInstall SSL 2.0 kept no list of orders and no tokens. What it leaves behind is the private key of each order it sent but did not install yet, as `~/.keys/<order number>.key` in the customer's home folder. Version 4 finds these keys and can finish the orders without asking the customer for anything.

While such keys exist, the administrator overview shows **Orders of AutoInstall SSL 2.0 found** with a **Move them** button.

![Orders of AutoInstall SSL 2.0](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-move.jpg)
*The move page lists each order found, with its customer and state.*

## Before you start

- Save your TheSSLStore API credentials in [Settings](Settings). The plugin reads each order with them.
- Check the mode. Orders are read in the plugin's current mode (live or test). If 2.0 was in the other mode, the page says so.

## Move

- **Move** takes the orders of one customer.
- **Move all** takes up to 15 orders at a time; each takes a few seconds. Press it again for the next ones.

For each order the plugin reads the token from the order itself and puts it on that customer's list, with the same checks as a token the customer adds. The background job then finishes the order: validation and install. When the certificate is issued, the plugin finds 2.0's key in `~/.keys` and keeps a copy in its own key folder.

**Nothing is reissued, and the customer is not asked for anything.**

## What the table can say

| State | Meaning |
|---|---|
| Not moved yet | The order waits for **Move**. |
| Moved. Added to the customer's list. | Done. The customer sees it under AutoInstall SSL. |
| Already on the customer's list | The customer added the token before you moved it. |
| Not moved: the order is for ..., which is not a domain of this customer | The order belongs to other domains. It is not given to this customer. |
| Could not be read | The order belongs to another reseller account, or to the other mode (live or test). The customer can still add the token on the AutoInstall SSL page. |

## Certificates 2.0 already installed

They leave no file behind, so they are not on this page. The customer adds the order's token once on the AutoInstall SSL page. The plugin takes the installed certificate's key from DirectAdmin and goes on from there.

## How the move is protected

- The order number comes from a file in the customer's home folder, so it could name someone else's order. The plugin checks, as root, that every name of the order is one of this customer's domains before the token leaves root.
- Root only lists the file names. The keys are read by the customer's own background run.
- Tokens are never shown or logged.
