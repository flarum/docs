# Installation

:::tip Schneller Test?

Fühle Dich frei, Flarum in einem unserer [Demonstrationsforen](https://discuss.flarum.org/d/21101) auszuprobieren. Or set up your own forum in seconds at [Free Flarum](https://www.freeflarum.com), a free community service not affiliated with the Flarum team.

:::

## Server-Anforderungen

Before you install Flarum, it's important to check that your server meets the requirements. Um Flarum ausführen zu können, brauchst du:

- **Apache** (with mod\_rewrite enabled) or **Nginx**
- **PHP 8.3+** with the following extensions: curl, dom, fileinfo, gd, iconv, json, mbstring, openssl, session, sodium (from Flarum 2.1), tokenizer, zip
  - **We recommend the imagick extension too**, for processing uploaded images. Flarum works with gd alone, but with some [limits](config.md#image-processing): it can't read animated WebP images, for example. Flarum only uses imagick once you [turn it on in `config.php`](config.md#image-processing), and still needs gd to install.
- **One of the following databases**, with the PHP extension for it:

  - MySQL 5.7+ / 8.0.30+ (pdo\_mysql)
  - MariaDB 10.3+ (pdo\_mysql)
  - SQLite 3.35.0+ (pdo\_sqlite)
  - PostgreSQL 10.0+ (pdo\_pgsql)

  Before Flarum 2.0.2, the installer also asks for pdo\_mysql whichever database you use.

  On PostgreSQL, create the database with a UTF-8 locale (an `LC_CTYPE` such as `en_US.UTF-8` or `C.UTF-8`). With the `C` or `POSIX` locale, search ignores upper and lower case for ASCII letters only, so `über` doesn't find `Über`.
- **SSH (command-line) access** to run potentially necessary software maintenance commands, and Composer if you intend on using the command-line to install and manage Flarum extensions.

:::tip Recommended database versions

The versions above are the minimums Flarum supports, but older releases such as **MySQL 5.7** and **MariaDB 10.x** are approaching (or past) their upstream end-of-life and are **not recommended** for new installs. For the best performance and longest support window, we recommend running a current LTS-grade release:

- **MySQL 8.4 LTS**
- **MariaDB 11.8 LTS**
- **PostgreSQL 15, 16, 17, or 18**

These are the versions Flarum is actively developed and tested against. Note that Flarum treats **MySQL and MariaDB as distinct database drivers** — make sure your `config.php` `driver` matches the server you're actually connecting to.

:::

## Installieren

### Installing by unpacking an archive

If you don't have SSH access to your server, or you prefer not to use the command line, you can install Flarum by unpacking an archive. Below is a list of the available archives, make sure you choose the one that matches your PHP version and public path or lack thereof preference.

Archives are only available for the latest Flarum 2.x release. Older archives are removed, because their dependencies go out of date.

| Flarum Version                        | PHP Version         | Public Path | Type                   | Archive                                                                                                                                                                                                                                         |
| ------------------------------------- | ------------------- | ----------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2.1.3 | 8.6 | No          | TAR.GZ | [flarum-v2.1.3-no-public-dir-php8.6.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.6.tar.gz) |
| 2.1.3 | 8.6 | No          | ZIP                    | [flarum-v2.1.3-no-public-dir-php8.6.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.6.zip)                       |
| 2.1.3 | 8.6 | Yes         | TAR.GZ | [flarum-v2.1.3-php8.6.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.6.tar.gz)                             |
| 2.1.3 | 8.6 | Yes         | ZIP                    | [flarum-v2.1.3-php8.6.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.6.zip)                                                   |
| 2.1.3 | 8.5 | No          | TAR.GZ | [flarum-v2.1.3-no-public-dir-php8.5.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.5.tar.gz) |
| 2.1.3 | 8.5 | No          | ZIP                    | [flarum-v2.1.3-no-public-dir-php8.5.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.5.zip)                       |
| 2.1.3 | 8.5 | Yes         | TAR.GZ | [flarum-v2.1.3-php8.5.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.5.tar.gz)                             |
| 2.1.3 | 8.5 | Yes         | ZIP                    | [flarum-v2.1.3-php8.5.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.5.zip)                                                   |
| 2.1.3 | 8.4 | No          | TAR.GZ | [flarum-v2.1.3-no-public-dir-php8.4.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.4.tar.gz) |
| 2.1.3 | 8.4 | No          | ZIP                    | [flarum-v2.1.3-no-public-dir-php8.4.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.4.zip)                       |
| 2.1.3 | 8.4 | Yes         | TAR.GZ | [flarum-v2.1.3-php8.4.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.4.tar.gz)                             |
| 2.1.3 | 8.4 | Yes         | ZIP                    | [flarum-v2.1.3-php8.4.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.4.zip)                                                   |
| 2.1.3 | 8.3 | No          | TAR.GZ | [flarum-v2.1.3-no-public-dir-php8.3.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.3.tar.gz) |
| 2.1.3 | 8.3 | No          | ZIP                    | [flarum-v2.1.3-no-public-dir-php8.3.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-no-public-dir-php8.3.zip)                       |
| 2.1.3 | 8.3 | Yes         | TAR.GZ | [flarum-v2.1.3-php8.3.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.3.tar.gz)                             |
| 2.1.3 | 8.3 | Yes         | ZIP                    | [flarum-v2.1.3-php8.3.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.3/flarum-v2.1.3-php8.3.zip)                                                   |

### Installing using the Command Line Interface

Flarum uses [Composer](https://getcomposer.org) to manage its dependencies and extensions. If you're not familiar with it, read [our guide](composer.md) for information on what it is and how to set it up. Afterwards, run this command in an empty location that you want Flarum to be installed in:

```bash
composer create-project flarum/flarum:^2.0.0 .
```

While this command is running, you can configure your web server. You will need to make sure your webroot is set to `/path/to/your/forum/public`, and set up [URL Rewriting](#url-rewriting) as per the instructions below.

When everything is ready, navigate to your forum in a web browser and follow the instructions to complete the installation.

If you wish to install and update extensions from the admin dashboard, you need to also install the [Extension Manager](extensions.md) extension.

```bash
composer require flarum/extension-manager:"*"
```

:::warning

The extension manager allows an admin user to install any composer package. Only install the extension manager if you trust all of your forum admins with such permissions.

:::

## URL Rewriting

### Apache

Flarum includes a `.htaccess` file in the `public` directory – make sure it has been uploaded correctly. **Flarum will not function properly if `mod_rewrite` is not enabled or `.htaccess` is not allowed.** Be sure to check with your hosting provider (or your VPS) that these features are enabled. If you're managing your own server, you may need to add the following to your site configuration to enable `.htaccess` files:

```
<Directory "/path/to/flarum/public">
    AllowOverride All
</Directory>
```

This ensures that htaccess overrides are allowed so Flarum can rewrite URLs properly.

Methods for enabling `mod_rewrite` vary depending on your OS. You can enable it by running `sudo a2enmod rewrite` on Ubuntu. `mod_rewrite` is enabled by default on CentOS. Don't forget to restart Apache after making modifications!

### Nginx

Flarum includes a `.nginx.conf` file – make sure it has been uploaded correctly. Then, assuming you have a PHP site set up within Nginx, add the following to your server's configuration block:

```nginx
include /path/to/flarum/.nginx.conf;
```

### Caddy

Caddy requires a very simple configuration in order for Flarum to work properly. Note that you should replace the URL with your own and the path with the path to your own `public` folder. If you are using a different version of PHP, you wil also need to change the `fastcgi` path to point to your correct PHP install socket or URL.

```
www.example.com {
    root * /var/www/flarum/public
    php_fastcgi unix//var/run/php/php7.4-fpm.sock
    header /assets/* {
        +Cache-Control "public, must-revalidate, proxy-revalidate"
        +Cache-Control "max-age=25000"
        Pragma "public"
    }
    file_server
}
```

## Folder Ownership

During installation, Flarum may request that you make certain directories writable.
The user that Flarum is running as MUST have read + write access to:
Modern operating systems are generally multi-user, meaning that the user you log in as is not the same as the user Flarum is running as.

- The root install directory, so Flarum can edit `config.php`.
- The `storage` subdirectory, so Flarum can edit logs and store cached data.
- The `assets` subdirectory, so that logos and avatars can be uploaded to the filesystem.

Extensions might require other directories, so you might want to recursively grant write access to the entire Flarum root install directory.

There are several commands you'll need to run in order to set up file permissions. Please note that if your install doesn't show warnings after executing just some of these, you don't need to run the rest.

First, you'll need to allow write access to the directory. On Linux:

```bash
chmod 775 -R /path/to/directory
```

If that isn't enough, you may need to check that your files are owned by the correct group and user. If that isn't enough, you may need to check that your files are owned by the correct group and user. You'll need to look into the specifics of your distro and web server setup to make sure. You can change the folder ownership in most Linux operating systems by running:

```bash
chown -R www-data:www-data /path/to/directory
```

With `www-data` changed to something else if a different user/group is used for your web server.

Additionally, you'll need to ensure that your CLI user (the one you're logged into the terminal as) has ownership, so that you can install extensions and manage the Flarum installation via CLI. Additionally, you'll need to ensure that your CLI user (the one you're logged into the terminal as) has ownership, so that you can install extensions and manage the Flarum installation via CLI. You will likely need to log out and back in for this change to take effect.

Finally, if that doesn't work, you might need to configure [SELinux](https://www.redhat.com/en/topics/linux/what-is-selinux) to allow the web server to write to the directory. To do so, run:

```bash
chcon -R -t httpd_sys_rw_content_t /path/to/directory
```

To find out more about these commands as well as file permissions and ownership on Linux, read [this tutorial](https://www.thegeekdiary.com/understanding-basic-file-permissions-and-ownership-in-linux/). If you are setting up Flarum on Windows, you may find the answers to [this Super User question](https://superuser.com/questions/106181/equivalent-of-chmod-to-change-file-permissions-in-windows) useful.

:::caution Umgebungen können variieren

Your environment may vary from the documentation provided, please consult your web server configuration or web hosting provider for the proper user and group that PHP and the web server operate under.

:::

:::danger Niemals die Berechtigung 777 verwenden

You should never set any folder or file to permission level `777`, as this permission level allows anyone to access the content of the folder and file regardless of user or group.

:::

## Customizing Paths

By default Flarum's directory structure includes a `public` directory which contains only publicly-accessible files. This is a security best-practice, ensuring that all sensitive source code files are completely inaccessible from the web root.

However, if you wish to host Flarum in a subdirectory (like `yoursite.com/forum`), or if your host doesn't give you control over your webroot (you're stuck with something like `public_html` or `htdocs`), you can set up Flarum without the `public` directory.

If you intend to install Flarum using one of the archives, you can simply use the `no-public-dir` (Public Path = No) [archives](#installing-by-unpacking-an-archive) and skip the rest of this section. If you're installing via Composer, you'll need to follow the instructions below.

Simply move all the files inside the `public` directory (including `.htaccess`) into the directory you want to serve Flarum from. Then edit `.htaccess` and uncomment lines 9-15 in order to protect sensitive resources. For Nginx, uncomment lines 8-11 of `.nginx.conf`.

You will also need to edit the `index.php` file and change the following line:

```php
$site = require './site.php';
```

Edit the `site.php` and update the paths in the following lines to reflect your new directory structure:

```php
'base' => __DIR__,
'public' => __DIR__,
'storage' => __DIR__.'/storage',
```

Finally, check `config.php` and make sure the `url` value is correct.

## Importing Data

If you have an existing community and don't want to start from scratch, you may be able to import your existing data into Flarum. While there are no official importers yet, the community has made several unofficial importers:

- [FluxBB](https://discuss.flarum.org/d/3867-fluxbb-to-flarum-migration-tool)
- [MyBB](https://discuss.flarum.org/d/5506-mybb-migrate-script)
- [phpBB](https://discuss.flarum.org/d/1117-phpbb-migrate-script-updated-for-beta-5)
- [SMF2](https://github.com/ItalianSpaceAstronauticsAssociation/smf2_to_flarum)

These can be used for other forum software as well by migrating to phpBB first, then to Flarum. Be aware that we can't guarantee that these will work nor can we offer support for them.
