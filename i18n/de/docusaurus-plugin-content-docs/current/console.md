# Konsole

Zusätzlich zum Admin-Dashboard bietet Flarum mehrere Konsolenbefehle, mit denen du dein Forum über das Terminal verwalten kannst.

Using the console:

1. `ssh` in den Server, auf dem deine Flarum-Installation gehostet wird
2. `cd` to the folder that contains the file `flarum`
3. Befehl über `php flarum [command]` ausführen

## Standardbefehle

### list

Listet alle verfügbaren Verwaltungsbefehle sowie Anweisungen zur Verwendung von Verwaltungsbefehlen auf

### help

`php flarum help [command_name]`

Zeigt die Hilfeausgabe für einen bestimmten Befehl an.

Du kannst die Hilfe auch in anderen Formaten ausgeben, indem du die Option --format verwendest:

`php flarum help --format=xml list`

Um die Liste der verfügbaren Befehle anzuzeigen, verwende bitte den list-Befehl.

### info

`php flarum info`

Get information about Flarum's core and installed extensions. Dies ist sehr nützlich zum Debuggen von Problemen und sollte bei Supportanfragen mitgeteilt werden.

From Flarum 2.1, an extension installed from a development branch (such as `dev-main`) is listed with the commit it was installed at, as it is on its page in the admin dashboard.

### tinker

`php flarum tinker`

Opens an interactive PHP shell (a REPL) with your Flarum application fully booted. This lets you inspect and manipulate your forum's data and services directly, without writing a throwaway script or clicking through the admin UI. It is powered by [PsySH](https://psysh.org/).

This is primarily a tool for maintainers and extension developers when debugging, inspecting data, or performing one-off data fix-ups.

:::info Coming from Laravel?

Flarum's `tinker` uses the same underlying REPL ([PsySH](https://psysh.org/)) as Laravel's, but it is **not** the `laravel/tinker` package — Flarum does not build on Laravel's full framework. In practice this means:

- There is no `tinker.php` config file, and Laravel's facades are not registered. If you reach for one out of habit (e.g. `DB::table(...)`), the shell will point you to the Flarum equivalent — resolve services through the container instead (`resolve(...)` or the variables listed below). The `$db` variable is the equivalent of the `DB` facade.
- Short-name model aliasing only applies to Eloquent models (e.g. `User`), and resolves to Flarum's classes such as `Flarum\User\User`, not `App\Models\User`.

:::

:::danger This runs real code against your live forum

`tinker` gives you unrestricted access to your database and application. There is no undo. A single line can permanently delete data, and because writes go through Eloquent they fire the same events, observers, and cascades as the running application — a `->delete()` here behaves exactly as it would in production.

- **Take a database backup before making any changes.**
- Prefer running read-only inspection first; only run writes when you are certain what they will do.
- Treat it with the same care as running SQL directly against your production database.

:::

Once inside the shell, the following variables and helpers are available to save you typing out fully-qualified class names:

| Available      | What it is                                                                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `$container`   | The Flarum application (service container).                                                                   |
| `$settings`    | The settings repository (`SettingsRepositoryInterface`).                                                      |
| `$db`          | The database connection.                                                                                                         |
| `$events`      | The event dispatcher.                                                                                                            |
| `$extensions`  | The extension manager.                                                                                                           |
| `resolve(...)` | Resolve any other binding from the container, e.g. `resolve(Flarum\Http\UrlGenerator::class)`. |

In addition, Eloquent models can be referenced by their short name — `User` instead of `Flarum\User\User`. This works for models provided by core **and** by installed extensions.

Run `flarum` inside the shell at any time to reprint this list of available variables and helpers, or `help` for PsySH's own commands.

#### Examples

Inspect your forum's data:

```php
>>> User::count();
=> 350

>>> User::find(1)->username;
=> "admin"

>>> Discussion::count();
=> 467
```

Read and change settings:

```php
>>> $settings->get('forum_title');
=> "My Forum"

>>> $settings->set('forum_title', 'My Renamed Forum');
=> null
```

Check which extensions are enabled:

```php
>>> count($extensions->getEnabledExtensions());
=> 12

>>> $extensions->isEnabled('flarum-tags');
=> true
```

Run a raw query against the database:

```php
>>> $db->table('users')->where('is_email_confirmed', false)->count();
=> 6
```

Resolve any service from the container:

```php
>>> resolve(Flarum\Http\UrlGenerator::class)->to('forum')->base();
=> "https://my-forum.example.com"
```

Type `exit` (or press `Ctrl+D`) to leave the shell.

#### Running a single expression

To run one snippet without entering the interactive shell — useful for scripts or quick one-liners — pass it with the `--execute` (`-e`) option. The result is printed and the command exits:

```
$ php flarum tinker --execute "User::count()"
=> 350

$ php flarum tinker -e "\$settings->get('forum_title')"
=> "My Forum"
```

When run this way, collections are printed in a compact form (e.g. `Collection {#123}`). Append `->all()` or `->toArray()` to see their contents:

```
$ php flarum tinker -e "Group::pluck('name_singular', 'id')->all()"
```

If the code throws, the error is printed and the command exits with a non-zero status, so it can be used safely in scripts.

### cache:clear

`php flarum cache:clear`

Löscht den Flarum-Cache des Backends, einschließlich generierter js/css, Textformatierer-Cache und zwischengespeicherter Übersetzungen. Dies sollte nach dem Installieren oder Entfernen von Erweiterungen ausgeführt werden, und das Ausführen sollte der erste Schritt sein, wenn Probleme auftreten.

### assets:publish

`php flarum assets:publish`

Assets aus Kern und Erweiterungen veröffentlichen (z. B. kompiliertes JS/CSS, Bootstrap-Symbole, Logos usw.). Dies ist nützlich, wenn deine Assets beschädigt wurden oder wenn du [filesystem drivers](extend/filesystem.md) für die `flarum-assets`-Festplatte ausgetauscht hast.

### migrate

`php flarum migrate`

Führt alle ausstehenden Migrationen aus. Dies sollte verwendet werden, wenn eine Erweiterung hinzugefügt oder aktualisiert wird, die die Datenbank ändert.

If you run Flarum on multiple servers or containers that share one database, several instances may try to run migrations at the same time during a deployment, causing all but one of them to fail. To prevent this, pass the `--isolated` option: the command will then only run if no other instance of it is currently running, and will exit successfully otherwise. This requires all instances to communicate with the same central cache server.

```
php flarum migrate --isolated
```

### migrate:reset

`php flarum migrate:reset --extension [extension_id]`

Alle Migrationen für eine Erweiterung zurücksetzen. Dies wird hauptsächlich von Erweiterungsentwicklern verwendet, doch gelegentlich musst du dies möglicherweise ausführen, wenn du eine Erweiterung entfernst und alle deine Daten aus der Datenbank löschen möchtest. Bitte beachte, dass die betreffende Erweiterung derzeit installiert (jedoch nicht unbedingt aktiviert) sein muss, damit dies funktioniert.

### schedule:run

`php flarum schedule:run`

Viele Erweiterungen verwenden geplante Jobs, um Aufgaben in regelmäßigen Abständen auszuführen. Dies kann Datenbankbereinigungen, das Posten geplanter Entwürfe, das Erstellen von Sitemaps usw. umfassen. Wenn eine deiner Erweiterungen geplante Jobs verwendet, solltest du einen [Cron-Job](https://ostechnix.com/a-beginners-guide-to-cron-jobs/) hinzufügen, um diesen Befehl in regelmäßigen Abständen auszuführen:

```
* * * * * cd /path-to-your-flarum-install && php flarum schedule:run >> /dev/null 2>&1
```

Dieser Befehl sollte im Allgemeinen nicht manuell ausgeführt werden.

Beachte, dass einige Hosts es dir nicht erlauben, die Cron-Konfiguration direkt zu bearbeiten. In diesem Fall solltest du dich an deinen Host wenden, um weitere Informationen zum Planen von Cron-Jobs zu erhalten.

### schedule:list

`php flarum schedule:list`

Dieser Befehl gibt eine Liste geplanter Befehle zurück (weitere Informationen findest du unter `schedule:run`). Dies ist nützlich, um zu bestätigen, dass die von deinen Erweiterungen bereitgestellten Befehle ordnungsgemäß registriert sind. Dies **kann nicht** überprüfen, ob Cron-Jobs erfolgreich geplant wurden oder ausgeführt werden.

## Extension Manager Commands

These commands are added by the [extension manager](extensions.md#extension-manager), so they are only available while it is enabled.

### extension-manager:check {#extension-manager-check}

`php flarum extension-manager:check [--force]`

Checks whether newer versions of your installed packages exist, and prints them. It asks Packagist, then any Composer repositories your forum has configured, and lists separately the packages it could not check and those installed from a development branch. It doesn't run Composer, and doesn't install anything. The result is what the extension manager's **Installed** tab and the dashboard banner show.

If the last check is less than six hours old, the command says so and stops. Pass `--force` to check anyway.

It is scheduled to run once a day through the [scheduler](scheduler.md).

### extension-manager:update {#extension-manager-update}

`php flarum extension-manager:update [packages...] [--all] [--repin] [--nightly] [--resume] [--timeout=3600]`

Updates the named packages (as `vendor/name`), as the same run the extension manager's admin page starts: journalled, with rollback copies of what it replaces, and finished the same way (migrations, assets, caches, formatter, and a check that the site still answers). It prints the run's log as it goes, and exits with a non-zero status if the update fails, or finishes without changing any package. With `--all` and nothing newer to install, it starts no run and exits with status 0. It only updates: install and remove extensions from the admin page or with Composer.

- `--all`: update every package the last check found a newer version for, instead of naming them. If that check is no longer fresh, run `extension-manager:check --force` first.
- `--repin`: allow changing a requirement your `composer.json` pins to an exact version, to the version the check found. Without it, a pinned package is refused.
- `--nightly`: move Flarum and its bundled extensions to the nightly development build. Undoing it returns them to the release they were on.
- `--resume`: carry on with the run already in progress, for example one left behind by a closed browser tab, instead of starting a new one.
- `--timeout`: stop waiting after this many seconds (default `3600`).

Only one update can run at a time: if one is already in progress, the command refuses to start another. This command is never scheduled.

### extension-manager:prune {#extension-manager-prune}

`php flarum extension-manager:prune [--dry-run]`

Removes the rollback copies and run records that no rollback can use any more. Copies from the last 30 days or the last 5 updates are kept, whichever keeps more (both can be changed on the extension manager's **This host** tab), and so are the copies the latest update needs. Pass `--dry-run` to list what would be removed and how much space it would free, without removing anything.

The same tidy runs at the end of every update, and this command is scheduled to run daily at 04:20 through the [scheduler](scheduler.md).

### extension-manager:rebuild-assets {#extension-manager-rebuild-assets}

`php flarum extension-manager:rebuild-assets [--mark-dirty]`

Rebuilds the compiled JavaScript, CSS and translations of every frontend from the code now installed. The extension manager runs it after an update. With `--mark-dirty`, it only flags the assets to be rebuilt on the next request.

### extension-manager:repair-formatter {#extension-manager-repair-formatter}

`php flarum extension-manager:repair-formatter [--flush-only]`

Rebuilds the post formatter, so that its cached renderer and its generated class in `storage/formatter` match again. If posts stop rendering after `php flarum cache:clear` (which can happen on forums whose cache isn't stored in files, such as those using Redis), this puts them back. The extension manager runs it after an update. With `--flush-only`, it only forgets the cached formatter, and the next request builds a new one.

## AI Commands

These commands are added by the [AI](extensions/ai.md) extension, so they are only available while it is enabled.

### ai:prune-usage

`php flarum ai:prune-usage`

Deletes the [AI](extensions/ai.md) extension's usage records older than 90 days. It runs daily through the [scheduler](scheduler.md), so it should generally not be run manually.

### ai:check-models

`php flarum ai:check-models`

Checks that the AI models features use are still offered by their providers, and records the ones that are deprecated or gone for the admin to see. It runs daily through the [scheduler](scheduler.md). See [Models](extensions/ai.md#models).

It exits with an error when a connection's provider could not be asked for its models.

## OAuth Provider Commands

These commands are added by the [OAuth Provider](extensions/oauth-provider.md) extension, so they are only available while it is enabled. The `oauth:keys` commands manage the keys that sign and encrypt its tokens: see [Keys and backups](extensions/oauth-provider.md#keys-and-backups).

### oauth:keys

`php flarum oauth:keys`

Shows where the keys come from, `config.php` or the database, and which are in use. It also warns about stored keys that `config.php` overrides, and about keys left in `storage/oauth-provider/` by an earlier beta.

### oauth:keys:generate

`php flarum oauth:keys:generate`

Prints new keys for `config.php`. It doesn't use or store them. The output is secret.

### oauth:keys:export

`php flarum oauth:keys:export`

Prints the keys in use, and the replaced ones that still verify or decrypt, for `config.php`. Use it to move the keys into `config.php` without invalidating any token. The output is secret.

### oauth:keys:rotate

`php flarum oauth:keys:rotate [--revoke-replaced]`

Replaces the keys stored in the database. What the replaced keys issued keeps working until it expires, unless you pass `--revoke-replaced`, for keys that may have leaked. Keys set in `config.php` are replaced there: see [Rotating the keys](extensions/oauth-provider.md#rotating-the-keys).

### oauth:keys:delete-stored

`php flarum oauth:keys:delete-stored`

Deletes the keys stored in the database that `config.php` overrides. Run it only once every server has the keys in `config.php`.

### oauth:prune-clients

`php flarum oauth:prune-clients`

Deletes self-registered applications older than 30 days that no member ever authorized. It runs daily through the [scheduler](scheduler.md), so it should generally not be run manually.
