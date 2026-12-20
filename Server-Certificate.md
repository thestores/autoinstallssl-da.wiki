# Server Certificate

The server's host name can have a certificate from a token too. It is used by the DirectAdmin panel on port 2222 and by the mail and FTP servers.

## Order it

1. On the administrator page, click **Order it from my account** in the **Server certificate** card.
2. Switch to your user level and open **AutoInstall SSL**. The host name now shows up among your websites.
3. Click **+ Add certificate**, paste the token and pick the host name.

The plugin proves the host name with a file in the server's default website (`/var/www/html`), installs the certificate, and replaces and renews it like any website.

## DirectAdmin's own automatic certificate

- When the plugin installs the certificate, DirectAdmin's own automatic certificate for the host name is switched off, so it doesn't replace the plugin's.
- When the order ends, DirectAdmin's automatic certificate is switched back on, but only if it had been set up before.

## Stop ordering it

**Stop ordering it from an account** takes the host name away from that account.

- The certificate in place stays.
- DirectAdmin's automatic certificate is switched back on if it had been set up before. It then replaces the certificate when that is due.
- If it never was set up, the page says so with the date the certificate ends. Set it up under **Server Manager → SSL Certificates**, or order the certificate here again.

## Good to know

- Only an administrator account can hold the host name.
- If the host name changes or the account is removed, the plugin notices and updates the setting.
