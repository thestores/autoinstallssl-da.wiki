# Files and Commands

For administrators who want to know what is where.

## On the server

| Path | What |
|---|---|
| `/usr/local/directadmin/plugins/autoinstallssl/` | The plugin. |
| `.../autoinstallssl/data/` | Root's data: settings, logo, overview, log, API credentials, and the queue of DirectAdmin's events (`queue.json`). |
| `/etc/cron.d/autoinstallssl` | The background job: every five minutes, a daily look at the websites, a daily look for a new version. |
| `/etc/sudoers.d/autoinstallssl` | The rule for the TheSSLStore relay. |
| `/var/lib/autoinstallssl-update/` | The previous version, kept to go back to. Root only. |

## In each customer's home folder

| Path | What |
|---|---|
| `~/.sslplugin/` | The customer's certificate list, tokens and activity list. Readable only by the customer. |
| `~/.sslplugin/keys/` | The private keys. |
| `~/.keys/` | Keys left by AutoInstall SSL 2.0, if any. See [Moving Orders from 2.0](Moving-Orders-from-2.0). |

DirectAdmin user backups include the home folder, so the certificate list and keys travel with a backup.

## Addresses in DirectAdmin

| Level | Address |
|---|---|
| User | `/CMD_PLUGINS/autoinstallssl/index.html` |
| Reseller | `/CMD_PLUGINS_RESELLER/autoinstallssl/index.html` |
| Administrator | `/CMD_PLUGINS_ADMIN/autoinstallssl/index.html` |

## Commands (as root)

Start a background run now (the same as **Check all customers now**):

    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/scheduler.php

Queue a run for one user, the way DirectAdmin's events do (runs within seconds; a run already working is not disturbed):

    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/event.php run USERNAME

Updates:

    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php status
    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php check
    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php install
    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php rollback

Put a downloaded package in place by hand:

    tar -xzf autoinstallssl.tar.gz -C /usr/local/directadmin/plugins/autoinstallssl
    sh /usr/local/directadmin/plugins/autoinstallssl/scripts/update.sh

## What the server talks to

- The certificate service of TheSSLStore and GoGetSSL, over HTTPS.
- `https://ggssl.com/cdn/releases/directadmin-unified/` for the daily look for a new version. Nothing about the server is sent.
