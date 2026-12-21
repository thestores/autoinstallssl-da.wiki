# Test Mode

![Settings](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-settings.jpg)
*Test mode is switched on in the administrator's Settings.*

With **Test mode** on (Settings), tokens are checked against the test environment of the certificate service instead of the live one.

## When to use it

- To try the plugin on a new server before real customers use it.
- To rehearse an order, a reissue or a renewal with a test token.

## What to know

- **Test certificates are not trusted by browsers.** Keep test mode off on a server with real customers.
- A live token does not work in test mode, and a test token does not work in live mode.
- TheSSLStore tokens need the **Test** pair of API credentials while test mode is on. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
- DirectAdmin refuses to install some test certificates, because their root is not a trusted one. The order is still issued; the certificate page says that it could not be installed. Live certificates are not affected.
- The administrator overview shows a notice while test mode is on.

## Coming from AutoInstall SSL 2.0

If 2.0 was set to **TEST** when version 4 was put in its place, version 4 starts in test mode too, so 2.0's test orders can be moved right away. Switch it off in Settings when you go live.
