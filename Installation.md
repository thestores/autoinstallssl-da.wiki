# Installation

This page is for a server that does not have the plugin yet. A server with AutoInstall SSL 2.0 follows [Updating from 2.0](Updating-from-2.0) instead.

## Install

1. Download the package from the [releases](https://github.com/thestores/autoinstallssl-da/releases). The newest one is always at
   `https://github.com/thestores/autoinstallssl-da/releases/latest/download/autoinstallssl.tar.gz`.
2. In DirectAdmin at administrator level open **Plugin Manager → Add plugin** and upload the file.
3. Make sure the plugin is **active**.

> **The file must be named `autoinstallssl.tar.gz`.** DirectAdmin names the plugin's folder after the uploaded file, and the plugin refuses to install under any other name. If your browser saved it as `autoinstallssl (1).tar.gz`, rename it first.

## What the install does

- Puts the plugin in `/usr/local/directadmin/plugins/autoinstallssl`.
- Adds the background job `/etc/cron.d/autoinstallssl`: a run every five minutes, a daily look at whether the websites still exist, and a daily look for a new version.
- Adds the sudo rule `/etc/sudoers.d/autoinstallssl` for TheSSLStore tokens (checked with `visudo` first). See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
- Creates the plugin's data folder for your settings, owned by root.
- Adds **AutoInstall SSL** under **Extra Features** at user, reseller and administrator level.

Nothing on any website changes until a customer adds a token.

## After the install

1. Open **Extra Features → AutoInstall SSL** at administrator level.
2. Go through [Settings](Settings).
3. Issue a first certificate as a customer: [Adding a Certificate](Adding-a-Certificate).

## Messages you may see

| Message | Meaning |
|---|---|
| "Please upload the package as autoinstallssl.tar.gz" | The file had another name. Remove the entry and upload it again under exactly that name. |
| "DirectAdmin X is older than 1.712" | The plugin is installed, but see [Requirements](Requirements). |
| "sudo is not installed" | TheSSLStore tokens will not work until sudo is installed and the plugin is installed again. GoGetSSL tokens work. |
| "AutoInstall SSL 2.0 was replaced by this version" | The server had 2.0. Continue with [Moving Orders from 2.0](Moving-Orders-from-2.0). |
