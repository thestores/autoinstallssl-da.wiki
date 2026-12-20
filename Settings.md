# Settings

**Extra Features → AutoInstall SSL → Settings** at administrator level. The settings apply to every customer on the server.

![Settings](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-settings.jpg)

## TheSSLStore API credentials

Your reseller Partner Code and API key, one pair for live certificates and one for test mode. Needed for TheSSLStore tokens only. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).

## Look and links

| Setting | What it does |
|---|---|
| **Name shown above the pages** | Your company name above the customer pages. Also used in the names of the certificate entries the plugin creates. |
| **Logo** | PNG, JPG or WebP (no SVG), shown instead of the name. It is made logo-sized for you. |
| **Accent colour** | The colour of buttons and links. |
| **Support page** | Where a customer goes when something needs your help. Shown as **Contact support** at the bottom of the customer pages. |
| **Renewal page** | Where a customer buys the next period of a certificate, for example your client area. Shown on the certificate page and in the "order ends" e-mails. |

See [Branding](Branding) for how these look.

## E-mails

| Setting | What it does |
|---|---|
| **Alert e-mails** | Mails to the customer when an order ends soon, validation waits for more than a day, an install or replacement keeps failing, or a certificate is about to expire. Each one is sent once. |
| **Send a copy to** | Your own address, so you see what your customers are told. |

See [E-mail Alerts](E-mail-Alerts).

## Updates and test mode

| Setting | What it does |
|---|---|
| **Install new versions automatically** | Off by default: a new version is only shown, and you install it on the Updates page. See [Updates](Updates). |
| **Test mode** | Tokens are checked against the test environment. Keep it off on a server with real customers. See [Test Mode](Test-Mode). |
