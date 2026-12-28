# Konfigurationsdatei

Es existiert nur ein Ort, an dem die Flarum-Konfiguration nicht über das Flarum-Admin-Dashboard (mit Ausnahme der Datenbank) geändert werden kann, und das ist die Datei `config.php`, die sich im Stammverzeichnis deiner Flarum-Installation befindet.

Diese Datei ist zwar klein, enthält aber Details, die für das Funktionieren deiner Flarum-Installation entscheidend sind.

Wenn die Datei existiert, teilt es Flarum mit, dass es bereits installiert wurde.
Es versorgt Flarum auch mit Datenbankinformationen und mehr.

The installer writes `debug`, `database`, `url`, `paths`, `headers` and `queue`. Flarum needs `url`, and `database` to reach its database. Everything else is optional: leaving a block out gives you the default shown here.

Here are the options core reads, with what each one does:

```php
<?php return array (
  'debug' => false, // enables or disables debug mode, used to troubleshoot issues
  'offline' => false, // none, high, low or safe. See "Maintenance modes" below
  'safe_mode_extensions' => null, // extensions to keep enabled in safe mode, e.g. array('flarum-tags')
  'database' =>
  array (
    'driver' => 'mysql', // the database driver, i.e. MySQL, MariaDB, PostgreSQL, SQLite
    'host' => 'localhost', // the host of the connection, localhost in most cases unless using an external service
    'database' => 'flarum', // the name of the database in the instance
    'username' => 'root', // database username
    'password' => '', // database password
    'charset' => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
    'prefix' => '', // the prefix for the tables, useful if you are sharing the same database with another service
    'port' => '3306', // the port of the connection, defaults to 3306 with MySQL
    'strict' => false,
  ),
  'url' => 'https://flarum.localhost', // the URL installation, you will want to change this if you change domains
  'paths' =>
  array (
    'api' => 'api', // /api goes to the API
    'admin' => 'admin', // /admin goes to the admin
  ),
  'queue' =>
  array (
    'driver' => 'sync', // the default; for local testing only. Production forums should use 'database' or better: see the Queue guide
  ),
  'session' =>
  array (
    'driver' => 'file', // where sessions are stored; extensions can add drivers
    'lifetime' => 120, // how long a session may sit idle, in minutes
    'cookie_expires_on_close' => false, // sign people out when they close their browser
    'tokens' =>
    array (
      'session' => 3600, // how long a normal sign-in lasts, in seconds
      'session_remember' => 157680000, // how long "remember me" lasts, in seconds
    ),
  ),
  'cookie' =>
  array (
    'name' => 'flarum', // the prefix for cookie names
    'path' => '/', // defaults to the path of your forum URL
    'domain' => null, // set this to share cookies across subdomains
    'secure' => true, // defaults to true when your forum URL is https
    'samesite' => null, // lax, strict or none
  ),
  'headers' =>
  array (
    'poweredByHeader' => true, // send the X-Powered-By: Flarum header
    'referrerPolicy' => 'same-origin', // the Referrer-Policy header sent with every response
    'frameAncestors' => true, // which other sites may show the forum in a frame. See "Framing the forum" below
  ),
  'fontawesome' =>
  array (
    'source' => 'local', // Use the bundled FontAwesome Free v7 icons. See below for other config options
  ),
  'intervention' =>
  array (
    'driver' => 'gd', // the image library: gd or imagick. See "Image processing" below
  ),
  'flarum_announcements.disabled' => false, // hide the announcements widget on the admin dashboard
  'streaming_warning.disabled' => false, // hide the "Responses held back" warning on the admin dashboard, from Flarum 2.1.1
);
```

:::tip

Extensions may read their own keys from this file. Those are documented by the extension rather than here.

:::

### Configuration via environment variables

Whilst the file based method described here is suitable for most Flarum installations, scaled Flarum instances or those deployed via CI/CD will probably benefit from being configured via the environment. Here's an example of how to do this:

```php
<?php return array (
  'debug' => env('DEBUG'),
  'url' => env('FLARUM_URL', 'https://flarum.localhost'),
  'database' =>
  array (
    'host' => env('DB_HOST', 'localhost'),
    'database' => env('DB_NAME', 'flarum'),
    'username' => env('DB_USER', 'root'),
    'password' => env('DB_PASSWORD', ''),
  ),
  'session' =>
  array (
    'lifetime' => env('SESSION_LIFETIME', 120),
  ),
);
```

This provides Flarum with the static configuration file it expects, but pulls variables from the environment at runtime.

`config.php` is an ordinary PHP file, so **every** option on this page can be set this way — there is no separate list of environment variables, and nothing needs to support it specially. The second argument to `env()` is the value used when the variable is not set.

#### Value types

Environment variables are always strings. `env()` converts a few of them for you:

| Variable value     | PHP value             |
| ------------------ | --------------------- |
| `true`, `(true)`   | `true`                |
| `false`, `(false)` | `false`               |
| `null`, `(null)`   | `null`                |
| `empty`, `(empty)` | `''`                  |
| anything else      | the string, unchanged |

Numbers therefore arrive as strings — `SESSION_LIFETIME=120` gives you `'120'`, not `120`. Flarum handles that for its own options, but if you write your own logic in `config.php`, cast it yourself:

```php
'lifetime' => (int) env('SESSION_LIFETIME', 120),
```

For switches, prefer the literal words:

```bash
DEBUG=true    # becomes true
DEBUG=1       # stays the string "1"
```

`1` works for Flarum's own options, which read any truthy value, but `true` is unambiguous and is what `env()` is designed for.

Options that expect an array, such as `safe_mode_extensions`, need building from the string yourself:

```php
'safe_mode_extensions' => array_filter(explode(',', env('SAFE_MODE_EXTENSIONS', ''))),
```

### Queues

Flarum ships with support for two queue drivers - `sync` and `database`. Many tasks, or 'jobs' can be offloaded to a separate process in order to improve response times and provide a better user experience. `sync` is meant for local development and testing: production forums should use at least `database`. See [Which queue should I use?](queue.md#which-queue-should-i-use).

The only configuration key read from `config.php` is `driver`. Omitting the `queue` block entirely is equivalent to setting `driver` to `sync`.

- `sync` - default behaviour; jobs run immediately inline during the request
- `database` - stores jobs in a dedicated `queue_jobs` database table, which are then processed via the [scheduler](scheduler.md) in a separate process. The scheduler must be configured to run _every minute_

When the `database` driver is active, additional tuning options (retries, memory limit, timeout, etc.) become available on the admin panel's [Advanced page](admin.md#queue).

##### Other queue drivers

Extensions such as [FoF Redis](https://github.com/FriendsOfFlarum/redis) provide additional queue drivers. These do not require any `queue` entry in `config.php` — they are configured through their own extension settings.

### Announcements widget

Flarum displays an announcements widget on the admin dashboard, showing the latest news from the official [Flarum community](https://discuss.flarum.org). This is enabled by default and refreshes weekly in the background.

To disable it, add the following to your `config.php`:

```php
'flarum_announcements.disabled' => true,
```

When disabled, the widget is hidden from the dashboard, no outbound requests are made to discuss.flarum.org, and the scheduled refresh task is not registered.

### Streaming warning

The admin dashboard warns when the server holds back responses that should reach the browser as they're written: see [Responses held back](troubleshoot.md#responses-held-back). The fix is in the server's configuration. If your host can't change it, you can hide the warning from Flarum 2.1.1 by adding the following to your `config.php`:

```php
'streaming_warning.disabled' => true,
```

This only hides the warning, and stops the dashboard checking for the problem. Responses are still held back until the server is set up to stream them.

### Framing the forum

Forum and admin pages tell browsers that only the forum itself may show them in a frame (an `iframe`), with the header `Content-Security-Policy: frame-ancestors 'self'`. This stops another site from loading the forum invisibly and tricking members into clicking its buttons.

If your own site shows the forum in a frame, list the sites that may do so. The forum itself is always allowed:

```php
'headers' => [
    'frameAncestors' => ['https://www.example.com', 'https://*.example.org'],
],
```

Each entry is an origin (`https://www.example.com`), an origin with a wildcard subdomain (`https://*.example.org`) or a port, or a scheme such as `https:`. Browsers only compare the framing page's origin, so entries with a path, query or fragment are ignored, as are any other entries that aren't one of these. The same list applies to the admin panel.

Set it to `false` to send no header at all, on any page, for example when your web server or proxy sends its own.

Pages that are made to be framed keep their own rule whatever this is set to: the [Embed](extensions/embed.md) extension's `/embed/…` pages send no header, so any site may frame them as before. API responses and error pages don't send the header.

:::info Before Flarum 2.1

Flarum 2.0 let any site frame the forum. If your forum is shown in a frame on another site, add that site to `frameAncestors` when you update to 2.1, or the frame will stay empty.

If your web server or proxy already sends `X-Frame-Options: DENY`, browsers now follow Flarum's `frame-ancestors 'self'` instead, which lets the forum frame its own pages. To keep `DENY`, set `frameAncestors` to `false` and have the server send `Content-Security-Policy: frame-ancestors 'none'` as well.

:::

### Sessions

How long people stay signed in is configurable, either from the admin panel under **Admin > Advanced**, or in `config.php`.

Everything here is optional. A forum that configures nothing keeps the lengths Flarum has always used.

```php
'session' => [
    // How long a session may sit idle before it is discarded, in minutes.
    'lifetime' => 120,

    // Sign people out when they close their browser.
    'cookie_expires_on_close' => false,

    // How long each type of sign-in lasts, in seconds.
    'tokens' => [
        'session' => 3600,           // 1 hour
        'session_remember' => 157680000, // 5 years
    ],
],
```

#### Token types

| Type               | Default | Applies to                                                                |
| ------------------ | ------- | ------------------------------------------------------------------------- |
| `session`          | 1 hour  | Signing in without choosing "remember me"                                 |
| `session_remember` | 5 years | Signing in with "remember me", **and all logins through another service** |

Social logins are always remembered — there is no "remember me" checkbox on a _Sign in with…_ button — so `session_remember` is what governs them. On a forum where most people sign in that way, it is the only value that matters.

A lifetime of `0` means tokens of that type never expire.

Extensions can add their own token types, which are configured the same way, keyed by the type they declare.

#### Sessions and cookies are separate

`lifetime` is how long the server keeps a session; `cookie_expires_on_close` is whether the browser keeps presenting it. Turning the latter on signs people out when they close the browser, which is useful on shared computers — the session itself is untouched.

It applies to "remember me" too: with it on, the remember cookie also ends when the browser closes, so people who chose to be remembered are signed out as well.

#### config.php takes precedence

Anything set in `config.php` overrides the equivalent admin setting, and the admin panel shows those values read-only rather than letting them be changed. This is deliberate: it lets whoever runs the server pin session lengths where an administrator cannot loosen them. Only `lifetime`, `cookie_expires_on_close` and `tokens` do this; setting `session.driver` alone leaves the session lengths with the admin panel.

### AI

The [AI](extensions/ai.md) extension reads an `ai` block. Connections set up here take precedence over the ones set up in the admin panel, which shows them read-only:

```php
'ai' => [
    // AI connections, by name: a provider and its settings.
    'connections' => [
        'claude' => [
            'driver' => 'anthropic',
            'key' => env('ANTHROPIC_API_KEY'),
        ],
    ],
    // The connection features use unless they choose another.
    'default_connection' => 'claude',
    // Let Amazon Bedrock connections set up in the admin panel use the server's own AWS credentials.
    'bedrock_server_credentials' => false,
],
```

See [Connections in config.php](extensions/ai.md#connections-in-configphp) for every setting.

### Image processing

Flarum resizes and converts uploaded images, such as avatars, tag and group icon images, the logo and the favicon, with one of two PHP image libraries:

- `imagick` (recommended) - ImageMagick, through the `imagick` PHP extension.
- `gd` - the default, included in most PHP installations. It's fully supported, but handles fewer images than ImageMagick.

We recommend ImageMagick if your host offers it. With GD:

- Animated WebP images can't be read. Uploading one as an avatar or icon image is refused with a message suggesting a GIF or a still image instead.
- Most animated GIFs work, but a few that ImageMagick accepts are refused as invalid.
- Color profiles are dropped, so photos in a wide-gamut format, such as those from recent phones, can look duller.
- Photos taken with the phone on its side are only turned upright if PHP's `exif` extension is installed.

ImageMagick can take longer and use more memory than GD to resize large animations.

To use ImageMagick, install the PHP extension, then add this to your `config.php`:

```php
'intervention' => [
    'driver' => 'imagick',
],
```

Whichever library you use must be built with WebP support, because Flarum stores avatars, logos and icon images as WebP. The formats that can be uploaded are the same with both: JPEG, PNG, GIF, WebP and BMP, plus ICO for the favicon.

If `imagick` is set but the PHP extension isn't loaded, Flarum uses GD instead, without an error. From Flarum 2.1, the **Image Driver** item on the dashboard's status widget shows the library actually in use, as does `php flarum info`. The command line can load different PHP extensions from your web server, so trust the dashboard if the two disagree.

An uploaded image may have at most 24 million pixels (width × height). From Flarum 2.1, an animation's frames are added up, each counting as at least 200 × 200 pixels, so a 500 × 500 GIF may have up to 96 frames. A larger animation is refused with a message asking for smaller dimensions or fewer frames.

### Maintenance modes

Flarum has a maintenance mode that can be enabled by setting the `offline` key in the `config.php` file to one of the following values:

- `none` - No maintenance mode.
- `high` - No one can access the forum, not even admins.
- `low` - Only admins can access the forum.
- `safe` - Only admins can access the forum, and no extensions are booted.

Low maintenance and safe mode can also be set on the admin panel's [Advanced page](admin.md#maintenance). While `config.php` sets a mode, it takes precedence over the one chosen there.

#### During an update

Between new Flarum files arriving and their database update finishing, Flarum can't serve the forum. Without maintenance mode, everyone gets the "Update Flarum" page, which asks for the database credentials to run the update.

From Flarum 2.1.1, any maintenance mode keeps the maintenance page up for that time instead. To finish the update, run `php flarum migrate`, or open your forum's address with `?update` at the end (for example `https://example.com/?update`) to get the "Update Flarum" page. The [extension manager](extensions.md#extension-manager) finishes its own updates as before.

Turn maintenance mode on before uploading the new files: once an update is waiting, the admin panel can't be reached to change it.

### FontAwesome

By default Flarum uses the bundled FontAwesome Free v7 icons. These can be switched out to use either a CDN hosted icon bundle, or a custom kit. See the [FontAwesome](fontawesome.md) page for full details on each source.

```php
<?php

return [
    'url' => 'https://example.com',
    // ... other config

    // FontAwesome Kit (Pro features + custom icons)
    'fontawesome' => [
        'source' => 'kit',
        'kit_url' => 'https://kit.fontawesome.com/YOUR_KIT_CODE.js',
    ],

    // OR use a CDN
    // 'fontawesome' => [
    //     'source' => 'cdn',
    //     'cdn_url' => 'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.0/css/all.min.css',
    // ],

    // OR keep local (default, no config needed)
    // 'fontawesome' => [
    //     'source' => 'local',
    // ],
];
```
