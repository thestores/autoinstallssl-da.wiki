# Quick Start

From nothing to a first installed certificate. Plan about 15 minutes.

## 1. Check the server

DirectAdmin 1.712 or later, outgoing HTTPS, and `sudo` if your customers use TheSSLStore tokens. See [Requirements](Requirements).

## 2. Install the plugin

1. Download [autoinstallssl.tar.gz](https://github.com/thestores/autoinstallssl-da/releases/latest/download/autoinstallssl.tar.gz). Keep the file name exactly as it is.
2. In DirectAdmin at administrator level open **Plugin Manager → Add plugin** and upload the file.
3. Make sure the plugin is **active**.

A server that has AutoInstall SSL 2.0 needs another way in: see [Updating from 2.0](Updating-from-2.0).

## 3. Set it up

Open **Extra Features → AutoInstall SSL** at administrator level, then **Settings**:

- **TheSSLStore tokens:** enter your reseller Partner Code and API key and click **Save and try the credentials**. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials). GoGetSSL tokens need nothing here.
- **Your brand:** name, logo, accent colour, support page and renewal page. See [Branding](Branding).
- **Alert e-mails:** on by default. Add your own address under **Send a copy to** if you want to see what customers are told.

## 4. Issue a first certificate

1. Log in as a customer (or switch to your own user level).
2. Open **Extra Features → AutoInstall SSL** and click **+ Add certificate**.
3. Paste a token, click **Check token**, pick the domain and click **Issue certificate**.

   ![Paste your token](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-add-token.jpg)
   *The token is pasted once; the plugin keeps it for the life of the order.*

The certificate is usually installed within a few minutes. The list shows **In progress**, then **Active**. See [Adding a Certificate](Adding-a-Certificate).

## 5. Look at the overview

![Administrator overview](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/admin-overview.jpg)
*The administrator overview: every account's certificates in one place.*

Back at administrator level, the overview lists the certificate with its customer, status and expiry date. See [Administrator Page](Administrator-Page).

## Want to try without real certificates?

Switch **Test mode** on in Settings and use a token from the test environment. Test certificates are not trusted by browsers, so keep it off on a server with real customers. See [Test Mode](Test-Mode).
