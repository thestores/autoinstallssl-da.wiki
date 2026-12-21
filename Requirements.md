# Requirements

| What | Needed |
|---|---|
| **DirectAdmin** | 1.712 or later. Tested on 1.716 and 1.717. |
| **Skin** | Evolution (light and dark mode). The pages also open in the Enhanced skin. |
| **Operating system** | Tested on AlmaLinux 9. |
| **Web server** | Any that CustomBuild sets up: Apache, nginx + Apache, nginx or OpenLiteSpeed. All four are tested. LiteSpeed Enterprise is not tested. |
| **PHP** | DirectAdmin's own PHP at `/usr/local/bin/php` (CustomBuild). No extensions beyond the defaults. |
| **Network** | Outgoing HTTPS from the server, so the plugin reaches the certificate service and the update server. |
| **Mail** | A working mail system on the server, if customers should get alert e-mails. |
| **sudo** | `/usr/bin/sudo`, only for TheSSLStore tokens. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials). |

## DirectAdmin older than 1.712

The plugin installs on an older DirectAdmin, prints a warning, and shows a notice on the administrator overview. Two things need the newer versions:

- **ACME subscriptions** use ACME settings with EAB keys per domain, which came with 1.711.
- **Noticing a replaced certificate at once** uses a DirectAdmin event that came with 1.712.

Please update DirectAdmin before you rely on the plugin on such a server.

## What the customer needs

- A domain, subdomain or domain pointer in the DirectAdmin account.
- A certificate token.
- For automatic validation: the domain's website or its DNS on this server. With DNS hosted elsewhere, the customer adds one DNS record by hand. See [Domain Validation](Domain-Validation).

![The customer page in dark mode](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-dark.jpg)
*The pages follow DirectAdmin's Evolution skin, in light and in dark mode.*
