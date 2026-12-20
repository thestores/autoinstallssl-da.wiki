# Removing the Plugin

Delete the plugin in DirectAdmin's **Plugin Manager**.

## What is removed

- The plugin's folder, with your settings, logo and saved TheSSLStore API credentials.
- The background job (`/etc/cron.d/autoinstallssl`) and the sudo rule (`/etc/sudoers.d/autoinstallssl`).
- The **AutoInstall SSL** menu entries.

## What stays

- **Certificates stay installed** on the websites and keep working until they expire. Nothing replaces them any more.
- Each customer's list, tokens and keys stay in their home folder (`~/.sslplugin`).

## Installing it again

Installing the plugin again picks everything up: customers see their certificates as before, and the background job continues them. Your settings and API credentials have to be entered again, because they were in the plugin's folder.

> Deleting the plugin deletes your settings. If you only want a newer version, use [Updates](Updates) instead.
