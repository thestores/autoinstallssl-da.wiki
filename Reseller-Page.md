# Reseller Page

**Extra Features → AutoInstall SSL** at reseller level.

![Reseller overview in dark mode](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/reseller-dark.jpg)

The page shows the certificates of the reseller's own customers and of the reseller's own account: customer, domain, status, expiry date and the time the order was last read, with the same counters as the [Administrator Page](Administrator-Page).

## Read only

A reseller sees, but does not change:

- no settings, no API credentials, no updates;
- no button to start a run.

To work on a customer's certificate, the reseller logs in as that customer and opens AutoInstall SSL there.

## What a reseller cannot see

Customers of other resellers and of the administrator. The list is prepared for each reseller separately by the background job, and the page reads only that reseller's own list.
