# Updating to Flarum 2

![Flarum 2.0: rebuilt from the foundation. PHP 8.3+, Laravel 13, Symfony 7.4, Flysystem 3, PostgreSQL and SQLite.](/img/docs/flarum-2.0-header.png)

:::warning

Back up your database and files, and test the upgrade on a staging copy before upgrading a live forum.

:::

This guide walks you through upgrading from Flarum v1 to v2, which takes you straight to the newest 2.x release, and from Flarum 2.0 to 2.1. You'll need [Composer](https://getcomposer.org) — if you're not familiar with it, read [our guide](composer.md) first.

Already on Flarum 2.0? Go to [Updating from 2.0 to 2.1](#updating-from-20-to-21).

:::danger Run this upgrade with Composer, not the extension manager

The [extension manager](./extensions.md#extension-manager) cannot move a forum from 1.x to 2.0. Its update check skips `flarum/core`, so it never sees that a new major version exists and refuses the upgrade; and the step meant to relax your extension version constraints beforehand does not relax them. Use the command line for this upgrade.

The extension manager is the right tool for routine updates once you are on 2.1. Before that, use the command line: the update from 2.0 to 2.1 replaces the extension manager itself (see [Updating from 2.0 to 2.1](#updating-from-20-to-21)).

:::

## Before You Begin

Work through this checklist before making any changes:

**1. Update your v1 install first.**
Make sure your current Flarum 1.x installation and all extensions are on their latest available 1.x versions. This minimises the gap you're jumping across and makes it easier to isolate any issues. If you're not on the latest v1 release, run:

```
composer update --prefer-dist --no-plugins --no-dev -a --with-all-dependencies
php flarum migrate
php flarum cache:clear
```

:::warning Composer may refuse to run this

Flarum 1.x requires `league/flysystem` 1.x and `nesbot/carbon` 2.x, which have security advisories and no fixed release in those lines, so current Composer versions block them and the update fails before it starts:

```
flarum/core[...] require league/flysystem ^1.0.11 -> found league/flysystem[1.0.11, ..., 1.1.10]
but these were not loaded, because they are affected by security advisories
```

Flarum 1.x does not use the affected code in an exploitable way, so ignoring these advisories is the recommended approach for Flarum 1.8. Add the `audit` block from [Blocked by security advisories](/1.x/update#blocked-by-security-advisories) to your `composer.json`, then run the command again. If you added the older block with only the `league/flysystem` entry, replace it: it no longer covers everything.

This only affects the 1.x line, and only this step. It does not help with the upgrade to 2.0: if that fails, the cause is something else, so see [Troubleshooting](#troubleshooting). Flarum 2.0 uses Flysystem 3.x and Carbon 3.x and needs no such entry, so you can remove it once you have upgraded.

:::

**2. Check your PHP version.**
Flarum 2.0 requires **PHP 8.3 or higher**. Check your current version with `php --version`. If you're below 8.3, upgrade PHP before proceeding.

Also confirm you're on Composer 2: `composer --version`.

:::tip Check your database version too

Flarum 2.0 still supports older databases, but releases such as **MySQL 5.7** and **MariaDB 10.x** are at or near upstream end-of-life and are **not recommended**. If you're planning maintenance anyway, this is a good moment to move to a current LTS-grade release: **MySQL 8.4 LTS**, **MariaDB 11.8 LTS**, or **PostgreSQL 15/16/17** — the versions Flarum is actively tested against.

:::

**3. Check for incompatible or superseded extensions.**
Some extensions are no longer compatible with v2, and some have been superseded:

- **Remove** `blomstra/database-queue` and `blomstra/fontawesome` — this functionality is now built into `flarum/core`.
- **Replace** `blomstra/flarum-redis` with `fof/redis`, and `blomstra/horizon` with `fof/horizon`.
- **Replace** `flarum/package-manager` with `flarum/extension-manager`. The package was renamed for v2; the old name still resolves, but Composer will warn on every run that it is abandoned.
- For all other extensions, check their [Discuss thread](https://discuss.flarum.org/t/extensions) or [Packagist](http://packagist.org/) page to confirm a v2-compatible release is available. You'll need to remove any that don't have one yet. You'll need to remove (not just disable) any incompatible extensions before updating.

**4. Update your `composer.json`.**
Set the version string of all extensions (including bundled ones like `flarum/tags`, `flarum/mentions`, `flarum/likes`, etc) to `*`. Then set `flarum/core` to `^2.0`:

```json
"flarum/core": "^2.0",
"flarum/tags": "*",
"flarum/mentions": "*",
```

If you use FoF PWA, set `fof/pwa` to `^2.1` in `require` before running the upgrade. Older versions conflict with Flarum 2.1. Wait for a compatible FoF PWA release to be available to Composer before updating.

Then, at the top level of `composer.json` (not inside `require`), allow beta releases while preferring stable ones:

```json
"minimum-stability": "beta",
"prefer-stable": true
```

Flarum 2.0 itself is stable, but many extensions have so far only tagged beta releases for 2.0. If `minimum-stability` is `stable`, Composer can't install those, and the upgrade fails. `prefer-stable` keeps everything else on stable releases: Composer only chooses a beta when a package has no stable release that fits. As extensions tag stable releases, Composer moves to them on your next update. Once all of yours have, you can set `minimum-stability` back to `stable`.

Finally, check the rest of `require` for packages that aren't Flarum extensions. These are usually libraries you added yourself to make an extension work, and a version picked for Flarum 1 blocks the upgrade. The most common one is the Amazon S3 adapter for file uploads: Flarum 2.0 uses Flysystem 3, so it needs version 3 of the adapter.

```json
// remove-next-line
"league/flysystem-aws-s3-v3": "1.*",
// insert-next-line
"league/flysystem-aws-s3-v3": "^3.0",
```

For other libraries, check the extension's documentation for the version to use with Flarum 2.0.

Put together, the `require` section and the lines after it look something like this. Every entry but the last in a section ends with a comma:

```json
"require": {
    "flarum/core": "^2.0",
    "flarum/extension-manager": "*",
    "flarum/lang-english": "*",
    "flarum/mentions": "*",
    "flarum/tags": "*",
    "league/flysystem-aws-s3-v3": "^3.0"
},
"config": {
    "preferred-install": "dist",
    "sort-packages": true
},
"minimum-stability": "beta",
"prefer-stable": true
```

:::tip Not comfortable editing JSON?

Composer can make these changes for you and keeps the file valid. Run the `require` line once for each package you need to change:

```
composer require flarum/core:"^2.0" --no-update
composer require league/flysystem-aws-s3-v3:"^3.0" --no-update
composer config minimum-stability beta
composer config prefer-stable true
```

If you edit the file by hand, run `composer validate` afterwards. It points out a missing or extra comma before you start the upgrade.

:::

**5. Update your `config.php` if using MariaDB.**
Flarum 2.0 distinguishes between MySQL and MariaDB. If your forum runs on MariaDB, you must change the `driver` value in `config.php` to `mariadb`. Leaving it as `mysql` will cause compatibility errors once you are on 2.0.

:::tip Not sure which one you have?

On Flarum 1.x, `php flarum info` labels the line `MySQL version` whichever server you run, so read the version string rather than the label:

```
MySQL version: 11.8.9-MariaDB-ubu2404
```

That forum is on MariaDB and does need this change, despite what the label says. After upgrading, 2.0 reports it as `MariaDB version` correctly.

:::

```php
<?php return array (
  'debug' => true,
  'offline' => false,
  'database' =>
  array (
    // remove-next-line
    'driver' => 'mysql',
    // insert-next-line
    'driver' => 'mariadb',
    'host' => 'localhost',
    'port' => 3306,
```

**6. Check any local extenders.**
If your install uses [local extenders](extenders.md), review them for compatibility with Flarum 2.0's API changes before upgrading.

**7. Disable third-party extensions.**
We recommend disabling third-party extensions in the admin dashboard before running the upgrade. This isn't strictly required, but makes debugging easier if something goes wrong. Re-enable them once the upgrade has finished and the forum loads.

## Running the Upgrade

Once you've completed the checklist above, run:

```
composer update --prefer-dist --no-plugins --no-dev -a --with-all-dependencies
php flarum migrate
php flarum cache:clear
```

Then restart your PHP process and opcache if applicable.

`^2.0` installs the newest 2.x release, so this takes you straight past 2.0. Then go through [After updating to 2.1](#after-updating-to-21).

## Updating from 2.0 to 2.1

Flarum 2.1 is a minor release, and most extensions built for 2.0 keep working. Back up your database and files first.

Run this update from the command line, not with the extension manager or the "Update" page your forum shows in the browser. It replaces the extension manager with the [new one](extensions.md#extension-manager), keeping your repositories and credentials; later updates can go through it.

If you tested a 2.1 beta, first run `composer config prefer-stable true`, so Composer picks stable releases wherever one exists. Once every extension you use has a stable release, you can also set `composer config minimum-stability stable`.

**Using FoF PWA?** Flarum 2.1 includes [opening the forum as an app](admin.md#open-as-an-app), and older versions of FoF PWA conflict with it. Once a compatible FoF PWA 2.1 release is available, run `composer require fof/pwa:"^2.1" --no-update` from your forum's root folder before the commands below. Composer can then update both packages together.

From your forum's root folder, run:

```
composer require flarum/core:"^2.1" --no-update
composer update --prefer-dist --no-plugins --no-dev -a --with-all-dependencies
php flarum migrate
php flarum cache:clear
php flarum assets:publish
```

On MySQL and MariaDB, `php flarum migrate` rebuilds the private messages table, so that long messages are stored whole. On a forum with millions of messages this can take a few minutes (about 40 seconds per million messages on MariaDB 11.8), and on MySQL nothing can be written to private messages while it runs.

Then restart your PHP process and opcache if applicable. If you run [Realtime](extensions/realtime.md#restarting-the-daemon), restart its daemon, and restart any [queue](queue.md) workers: both keep running the old code until they restart.

### After updating to 2.1

- **Is your forum shown in a frame on another site?** From 2.1, only the forum itself may show its pages in a frame. Add the sites that frame it to `frameAncestors` in `config.php`, or the frame stays empty. See [Framing the forum](config.md#framing-the-forum).
- **New bundled extensions.** [MCP](extensions/mcp.md), [OAuth Provider](extensions/oauth-provider.md) and [AI](extensions/ai.md) aren't installed by the update. Add the ones you want with `composer require flarum/mcp flarum/oauth-provider flarum/ai`, then enable them in the admin dashboard. MCP needs OAuth Provider, so installing MCP brings it along.
- **PHP.** Flarum 2.1 supports PHP 8.3 to 8.6. Flarum 2.2 will need PHP 8.4 or newer.
- **Custom CSS.** Flarum and its bundled extensions now lay pages out with logical properties, such as `margin-inline-start`, so that right-to-left languages work. A rule in your custom CSS or theme that sets a left or right property, such as `margin-left: 0`, no longer overrides their spacing. Use the logical property instead, such as `margin-inline-start: 0`.

## Risoluzione dei problemi

### The extension manager reports that no new major version is available

This is expected: the extension manager cannot perform the 1.x to 2.0 upgrade, for the reasons given at the top of this page. Run the upgrade with Composer as described above.

### The update command doesn't upgrade Flarum

If the output contains:

```
Nothing to modify in lock file
```

Or `flarum/core` is not listed as an updated package:

- Make sure all third-party extensions have `*` as their version string in `composer.json`.
- Make sure `flarum/core` is set to `^2.0`, not a specific version like `v1.8`.

### Composer reports dependency conflicts

Run `composer why-not flarum/core 2.0.0` to identify what's blocking the upgrade. The output will look something like this (version numbers are illustrative):

```
flarum/flarum                     -               requires          flarum/core (^1.0)
fof/moderator-notes               0.4.4           requires          flarum/core (^1.0)
some/extension                    1.2.3           requires          flarum/core (^1.0)
```

This means one or more extensions don't yet have a v2-compatible release that Composer is allowed to install. If an extension has tagged a 2.0 beta, check that `minimum-stability` is `beta` and `prefer-stable` is `true` (step 4). If it has no 2.0 release at all, remove it and try again.

- Lines starting with `flarum/flarum`, or `Root composer.json requires` in Composer's error, point to your own `composer.json`. If they name a package that isn't an extension, change its version there (step 4).
- Make sure you're running `composer update` with all the flags shown above.

### Only one version of `league/flysystem` can be installed

If Composer's error contains lines like these:

```
- Root composer.json requires league/flysystem-aws-s3-v3 1.* -> satisfiable by league/flysystem-aws-s3-v3[1.0.0, ..., 1.0.30].
...
- You can only install one version of a package, so only one of these can be installed: league/flysystem[1.0.0, ..., 1.1.10, 3.0.0, ..., 3.36.0].
```

your `composer.json` still requires version 1 of the S3 adapter, which needs Flysystem 1, while Flarum 2.0 needs Flysystem 3. Change `league/flysystem-aws-s3-v3` to `^3.0` (step 4) and run the upgrade again.

Ignoring security advisories, or setting `block-insecure` to `false`, does not help with this error: it is a version conflict, not an advisory.

If you're still stuck, reach out on our [Support forum](https://discuss.flarum.org/t/support) and include the output of `php flarum info` and `composer why-not flarum/core 2.0.0`.

### Errors after updating

If your forum is inaccessible after upgrading (blank page, 500 error, etc.), follow our [troubleshooting instructions](troubleshoot.md).
