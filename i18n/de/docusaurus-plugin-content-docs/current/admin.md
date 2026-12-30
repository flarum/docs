# Admin-Dashboard

Das Flarum Admin Dashboard ist eine benutzerfreundliche Oberfläche zur Verwaltung deines Forums.
Es ist nur für Benutzer in der Gruppe „Admin“ verfügbar.
Um auf das Admin-Dashboard zuzugreifen, klicke oben rechts auf dem Bildschirm auf deinen **Namen** und wähle **Administration** aus.

Das Admin-Dashboard hat die folgenden Abschnitte:

- **Dashboard** - Shows the main Admin Dashboard, containing [statistics](extensions/statistics.md) and other relevant information.
- **Basics** - Zeigt die Optionen zum Festlegen grundlegender Forumsdetails wie Name, Beschreibung und Willkommensbanner.
- **E-Mail** - Ermöglicht die Konfiguration von E-Mail-Einstellungen. Siehe [hier](https://docs.flarum.org/mail) für weitere Informationen.
- **Berechtigungen** - Zeigt die Berechtigungen für jede Benutzergruppe an und ermöglicht dir, globale und spezifische Bereiche zu konfigurieren.
- **Erscheinungsbild** - Ermöglicht es, die Farben und das Branding des Forums anzupassen und zusätzliches CSS zur Anpassung hinzuzufügen.
- **Benutzer** – Stellt dir eine paginierte Liste aller Benutzer im Forum zur Verfügung und gibt die Möglichkeit, den Benutzer zu bearbeiten oder administrative Aktionen durchzuführen.
- **Advanced** - Allows you to configure advanced settings such as Maintenance Mode, Search drivers, Queue driver, and more. It is hidden until you turn it on: see [The Advanced page](#the-advanced-page).

Apart from the above-mentioned sections, the Admin Dashboard also allows you to manage your Extensions (including the flarum core extensions such as Tags) under the _Features_ section. Erweiterungen, die das Forum-Thema ändern oder Ihnen erlauben, mehrere Sprachen zu verwenden, werden unter den Abschnitten _Themes_ bzw. _Sprachen_ kategorisiert.

## The Dashboard

Its status widget lists the Flarum, PHP and database versions, the scheduler's status, and the queue and session drivers. From Flarum 2.1 it also shows the image driver: see [Image processing](config.md#image-processing).

Besides [statistics](extensions/statistics.md), the Dashboard warns about problems with the forum's setup, such as debug mode being on. From Flarum 2.1, it also warns when the server holds back responses that should reach the browser as they're written: see [Responses held back](troubleshoot.md#responses-held-back). From Flarum 2.1.1, it warns when the queue is not suitable for production or is not keeping up: see [Dashboard warnings](queue.md#dashboard-warnings).

## The Basics page

The Basics page sets how the forum is named and described, its language, its home page, how members are named and pictured, and how links are written.

**Short Name**, from Flarum 2.1, is used where the **Forum Title** doesn't fit: under the forum's icon on a phone's home screen, and when someone adds the forum as a search engine in their browser. It is up to 16 characters. Without one, the forum title is used, cut short at a whole word if it is too long.

### Search from the browser

From Flarum 2.1, browsers can add the forum as a search engine. A search from the browser's address bar or search box opens the forum's discussion list with the results, and while someone types, the browser can suggest discussions whose titles match. Only discussions that person can see are suggested. There is nothing to set up: the browser lists the forum under its **Short Name** and icon.

## Groups

Groups are managed at the top of the **Permissions** page. Select a group to edit it, or **New Group** to create one. A group has:

- **Name**, in the singular and the plural, for example "Mod" and "Mods".
- **Color**, used for its badge.
- **Icon**, a [Font Awesome](fontawesome.md) icon shown in its badge.
- **Icon image**, from Flarum 2.1, an image to show instead of the icon: PNG, JPEG, GIF, WebP or BMP. Animated images keep their first frame. The icon is still used where an image can't be shown. The image is uploaded when you save the group.
- **Hide on forum**, which hides the group and its badge from everyone without the **View hidden group badges** permission.

Deleting a group doesn't delete its members.

## Seeing how posts were made

From Flarum 2.1, posts that weren't written in the forum itself can show a small "via …" byline next to their author: "via API" for posts made through the [REST API](rest-api.md) with an API key or access token, or "via MCP" for posts made through the MCP extension. For a [confidential client](extensions/oauth-provider.md#adding-an-application) an admin added, MCP shows the application's name instead.

The **View how posts were made** permission, in the **Read** section of the **Permissions** page, decides who sees it. Only admins do until you give it to other groups, to members or to everyone. It applies to the whole forum, not to single tags.

Those who have it can also filter post searches with `source:`, for example `source:api`, `source:api,mcp`, or `-source:mcp` for every post except those.

Posts record how they were made whoever can see it, so the byline also shows on posts made before you gave the permission, back to the upgrade to Flarum 2.1.

:::info

Flarum 2.1.0 had a **Show how posts were made** setting on the Basics page instead, which showed the byline to everyone. If it was on, updating gives the permission to everyone.

:::

## The Appearance page

Besides the forum's colors and custom CSS, the Appearance page sets its logos and icons:

- **Logo** and **Dark mode logo**, shown in the header.
- **Email logo**, shown at the top of emails. Without one, emails use a copy of the logo. From Flarum 2.1.1, **Email logo height** sets how tall it is in emails, from 20 to 100 pixels (60 by default). To show an email logo you uploaded before 2.1.1 taller than 60 pixels, upload it again so it stays sharp.
- **Favicon**, shown in browser tabs and bookmarks. A square image at least 48 pixels across stays sharp, and an `.ico` file works too. Flarum also stores it as an `.ico` for older browsers and other software.
- **App Icon**, which phones show when someone adds the forum to their home screen. Upload a square image at least 512 pixels across. The page previews it as iPhones and Android show it, and **App Icon Background** fills its transparent parts on iPhones and iPads, and the space around it on Android. Without a favicon, the app icon is used as the favicon too.

If a theme sets one of these images, the page shows it, marked as set by that theme, but it can't be changed there.

Flarum answers requests for `/favicon.ico` itself. On nginx, Flarum's suggested configuration serves `.ico` files straight from the disk, so to have Flarum answer that request too, add this before its other `location` blocks:

```nginx
location = /favicon.ico {
  try_files $uri /index.php?$query_string;
}
```

### The Logo on Phones

On a phone, the header shows the page's navigation, such as **All Discussions**, and the logo is in the menu. From Flarum 2.1.2, **Show the logo in the header on phones** puts the logo in the header instead. The navigation, or the scrubber in a discussion, moves to a row below it, which hides while you scroll down and comes back when you scroll up.

It is off by default. It is also new, so how it looks and works may still change.

A phone held sideways has no height to spare for the row, so it keeps the navigation in the header and the logo in the menu. Tablets and computers look the same whether it is on or off.

If a theme turns this on or off itself, the page shows its choice, marked as set by that theme, but it can't be changed there.

### Open as an App

From Flarum 2.1, **Open as an app from the home screen** makes phones open the forum from their home screen in a window of its own, without the browser's toolbar. While it loads, they show a splash screen: the app icon on the splash screen background, the same on iPhones, iPads and Android. Opened this way, the forum also gets pull-to-refresh, since home-screen apps have no reload button.

It needs an app icon: without one, the forum keeps opening in the browser. It is on for new forums, and off for forums upgraded from 2.0 until you turn it on.

While it is on, forums served over HTTPS also show an offline page when they can't be reached, which loads the forum again as soon as the connection is back. The admin dashboard and the API always load from the network.

- **App Start Page** is the page the app opens to: **Same as the home page** (the default), or one of the pages that can be chosen as the **Home Page** on [the Basics page](#the-basics-page). Android picks up a change the next time the browser updates the app. iPhones and iPads don't check again once the app is on the home screen, so there the change only applies to apps added after it.
- **Splash Screen Background** fills the screen around the app icon. It takes a solid colour, such as `#f5f5f5`. Leave it empty to use the **App Icon Background**.

The page previews the splash screen as iPhones and Android show it. A theme can set full-screen splash images for iPhones and iPads instead; Android always shows the app icon.

## The Users page

The Users page lists the forum's members, with a search above the list. Below the search, **Filter by:** shows every filter you can search with, such as `group:` or `email:`, including those added by extensions. Select one to add it to the search: a complete filter searches at once, and a key such as `group:` waits for you to type its value.

From Flarum 2.1, the search is kept in the page's address, so you can bookmark or share a filtered list, for example `https://example.com/admin#/users?q=group:Mods`.

## The Advanced page

The Advanced page holds settings that most forums never need to change, so it is hidden from the admin menu until you turn it on.

To show it, go to the **Dashboard**, open the **Tools** menu and select **Toggle Advanced Page**. **Advanced** then appears in the admin menu. Select **Toggle Advanced Page** again to hide it. Hiding the page doesn't change any of its settings.

You can also open the page directly, even while it is hidden, by adding `/admin#/advanced` to your forum's address, for example `https://example.com/admin#/advanced`.

### Search Drivers

Extensions can add other search drivers, for example one that uses Elasticsearch. Once one is installed, choose here which driver each kind of content, such as discussions or users, is searched with. Until then, this section says that no other drivers are available.

On MySQL and MariaDB, **Optimise search for CJK languages** makes search work for Chinese, Japanese and Korean text. The database's word-based search can't match part of a CJK sentence, so this switches to matching any part of the text instead. It is slower on very large forums. A single CJK character is often a whole word, so you will usually want to lower the minimum search length as well.

Search ignores upper and lower case on every database. From Flarum 2.1, that includes letters beyond ASCII, such as `é`, `Ü` or `Σ`, on SQLite too, and CJK search on PostgreSQL. On PostgreSQL it needs a database with a UTF-8 locale: see [Server requirements](install.md#server-requirements). Where search matches any part of the text (on SQLite, with CJK search, and for users and tags), what is typed is matched as it is: from Flarum 2.1, `%` and `_` are no longer wildcards.

**Minimum Search Length** is how many characters someone has to type before search results start loading. It is 3 by default. Lower it for languages with short words, such as Chinese, Japanese or Korean, where 1 or 2 is common; shorter searches match more loosely and send more requests to the database. With MySQL and MariaDB's default word-based search, discussion and post searches don't find words shorter than the database's minimum word length (3 by default) unless CJK search is turned on, so lowering the setting alone won't help there. The admin panel's own search doesn't use the database, so it isn't affected by a higher minimum, and searches from one character when CJK search is on.

### Searching for an exact phrase

Members can put a phrase in quotes to find it exactly as written, in discussions, posts and private messages. For example, `"red apple pie"` only finds text with those words next to each other, in that order. Capital letters make no difference, but punctuation has to match. Words outside the quotes are searched for as usual, and the phrase has to be there too.

- A phrase isn't found when part of it is formatted differently, such as one word in bold, or when it runs over a line break.
- On MySQL and MariaDB, a phrase made up only of very short or very common words, such as `"to be"`, finds nothing. One that starts or ends with such a word may also find it at the end or start of a longer word: `"he said"` can find _she said_.
- On PostgreSQL, one or two very common words on their own, such as `"to be"`, find nothing.
- Only the first eight quoted phrases in a search are matched exactly.

This is how Flarum's own search works. Another search driver may treat quotes differently.

### Maintenance

Puts the forum into one of the [maintenance modes](config.md#maintenance-modes):

| Mode             | Who can use the forum                                                         |
| ---------------- | ----------------------------------------------------------------------------- |
| No maintenance   | Everyone.                                                     |
| Low maintenance  | Admins only.                                                  |
| Safe mode        | Admins only, and no extensions are booted.                    |
| High maintenance | No one. This can only be set in `config.php`. |

In safe mode, you can choose extensions that are still allowed to boot. If the `safe_mode_extensions` key in `config.php` lists them, that list is used instead.

If `config.php` sets a maintenance mode with the `offline` key, it takes precedence. The page shows the mode it sets, and changes you make here only take effect once `config.php` no longer sets one.

From Flarum 2.1.1, maintenance mode also covers the time between uploading new Flarum files and their database update: see [During an update](config.md#during-an-update).

#### Extension Bisect

If something is broken and you think an extension is to blame, **Begin Bisect** finds out which one:

1. The forum goes into low maintenance mode, so only admins can use it.
2. At each step, some of your extensions are disabled. Try to reproduce the problem in another browser tab, then answer whether it still happens. While this runs, features from the disabled extensions are missing, and the forum may look different.
3. After a few steps (the dialog tells you roughly how many), it names the extension that causes the problem.

When it finishes, or you select **Stop bisect**, the extensions that were enabled before are enabled again and the forum leaves maintenance mode. If you close the dialog part-way, **Continue Bisect** picks up where you left off.

Bisect can't start while the forum is in a maintenance mode other than low.

### FontAwesome Icons

Where icons are loaded from (the bundled icons, a CDN or a FontAwesome Kit), a style to force on every icon, and a preview to check your setup. See [FontAwesome](fontawesome.md) for details. If `config.php` sets these, the page shows its values and they can't be changed here.

### PostgreSQL

Only shown on forums that use PostgreSQL. Choose the text search configuration used for searching, from those available in your database.

### Queue

Shows which [queue driver](queue.md) the forum uses.

- With the default `sync` driver, jobs run during the request, and there is nothing to set. The page warns that production forums should use a real queue, and says whether the scheduler is ready for the `database` queue. See [Which queue should I use?](queue.md#which-queue-should-i-use).
- With the `database` driver, the page shows the same warnings as the Dashboard when jobs aren't being processed or are falling behind. See [Dashboard warnings](queue.md#dashboard-warnings).
- With any other driver, you can pause job processing for all queues or for each queue. See [Pausing a queue](queue.md#pausing-a-queue).
- With the `database` driver, you can also tune the worker:

| Setting                                      | Default | Description                                                                                                                                                                                                             |
| -------------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Job Retries**                              | `1`     | How many times a job is attempted before it is marked as failed.                                                                                                                                        |
| **Memory Limit (MB)**     | `128`   | How much memory the worker can use before it restarts.                                                                                                                                                  |
| **Job Timeout (seconds)** | `60`    | How long a single job can run before it times out. A job a worker has started is handed to another worker only 30 seconds after this, or after 15 minutes 30 seconds if that is longer. |
| **Rest Time (seconds)**   | `0`     | How long to wait between jobs.                                                                                                                                                                          |
| **Backoff (seconds)**     | `0`     | How long to wait before retrying a failed job.                                                                                                                                                          |

### Sessions

From Flarum 2.1, sets how long people stay signed in:

| Setting                                         | Default | Description                                                                                                                                                                          |
| ----------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Session Length (minutes)** | `120`   | How long a session may sit idle before it is discarded.                                                                                                              |
| **Sign-in Length**                              | 1 hour  | How long someone stays signed in after signing in without choosing to be remembered.                                                                                 |
| **"Remember me" Length**                        | 5 years | How long someone stays signed in when they choose to be remembered. This also covers signing in through another service, which is always remembered. |
| **End sessions when the browser closes**        | Off     | Signs people out when they close their browser, rather than keeping them signed in until their session expires. Useful on shared computers.          |

Each sign-in length is set as a number and a unit, from seconds to years. A length of `0` never expires. Extensions can add their own kinds of sign-in, which are listed here too.

If `config.php` sets these, the page shows its values and they can't be changed here. See [Sessions](config.md#sessions) for the details.
