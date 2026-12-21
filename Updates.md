# Updates

The plugin updates itself. It looks for a new version once a day, at a time of its own on each server.

## Installing a new version

- A new version is shown on the administrator overview and on the **Updates** page, with what is new.
- **Install** starts the update in the background. It takes a few seconds, and the customer pages keep working.
- With **Install new versions automatically** (Settings, off by default), the daily look installs a new version by itself.

## What is checked before anything changes

- The **publisher's signature** on the release description. The plugin carries the public keys.
- That the release is for the DirectAdmin plugin and **newer** than the installed version. The same or an older version is never installed.
- The **size and checksum** of the downloaded package, and **every file in it** against the signed list. A file too many, a missing or changed file, or a link stops the update.

## If an update goes wrong

The installed version is kept as a copy (`/var/lib/autoinstallssl-update/`, root only) before the new files are put in place (without the plugin's settings and API credentials, which stay where they are). An update waits until a running background run has ended. The new version must start and report its version. If it does not, the kept copy is put back by itself, and that version is not installed automatically again.

**Go back to version X** on the Updates page does the same by hand, one step back only.

Your settings, the overview and every customer's certificates and keys are not touched by an update or by going back.

## On the command line

As root:

    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php status
    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php check
    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php install
    /usr/local/bin/php -n /usr/local/directadmin/plugins/autoinstallssl/bin/update.php rollback

## Good to know

- The check reaches `https://ggssl.com/cdn/releases/directadmin-unified/` and sends nothing about the server.
- DirectAdmin's own "update URL" for the plugin stays empty on purpose: it would install a package without any check.
- A package can also be put in place by hand, as in [Updating from 2.0](Updating-from-2.0) (unpack over the folder, run `scripts/update.sh`). Settings and customer data are kept.
- From AutoInstall SSL 2.0, the first update is done by hand: see [Updating from 2.0](Updating-from-2.0).
