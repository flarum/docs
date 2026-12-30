---
image: img/extensions/realtime-share.png
---

# Realtime

![Realtime: new posts, notifications and typing indicators appear live. Now part of Flarum 2.0.](/img/docs/extensions/realtime.png)

The Realtime extension (`flarum/realtime`) pushes activity to the forum as it happens, over a websocket, so people do not have to reload to see it. It is a [bundled extension](../extensions.md), and it is disabled by default.

Once it is running:

- The discussion list updates itself as discussions are started and replied to, respecting each viewer's permissions and subscriptions.
- Permanently deleted discussions disappear for people who could see them. From Flarum 2.1.2, this includes deleting the only post in a discussion, even if that post was awaiting approval.
- Notifications arrive without a refresh, including likes, replies and flags.
- New posts appear in a discussion people are already reading.
- A typing indicator shows how many people are currently writing a reply.
- From Flarum 2.1, members see their own replies, new discussions and notification changes in their other open tabs and devices, including actions through the API or [MCP](mcp.md). This also syncs when they read a single discussion or mark the whole forum read. If they use **Mark all as read** on a filtered list, such as a tag page, the other tabs show those discussions as read once the list reloads.

Guests get these updates as well as members.

:::warning This one is not just an enable switch

Realtime needs a **long-running process** of its own, in the same way your forum needs a database server and a web server, plus a **queue worker**. That means a machine where you can keep processes running and supervise them. On shared hosting you almost certainly cannot, and this extension will not work there.

Enabling it without setting up the daemon leaves the forum working normally but with none of the above happening, and no error to tell you why.

:::

## Requirements

- Somewhere you can run a persistent process and keep it running: your own server, a VM, a droplet, or a container platform.
- A working [queue](../queue.md) with a running worker. The default `sync` driver is not suitable, because every push would then run inside the web request that triggered it. Redis is the usual choice.
- A port the daemon can listen on, `6001` by default.

## Installazione

The extension ships with Flarum. Enable it from the **Extensions** page of the admin panel, then set up the daemon below.

If it is not present in your install, require it like any other package:

```bash
composer require flarum/realtime
php flarum migrate
php flarum cache:clear
```

## Running the Websocket Server

To check that it works at all, run the daemon in the foreground:

```bash
php flarum realtime:serve -vvv --debug
```

It keeps running until you stop it or close the terminal, printing what it is doing. That is for testing only: the moment that terminal goes away, so does realtime.

For anything real you need the process supervised, so that it starts on boot and comes back if it exits.

### With supervisor

```bash
# Debian / Ubuntu
apt install supervisor

# Red Hat / CentOS
yum install supervisor
systemctl enable supervisord
```

Create `/etc/supervisor/conf.d/realtime.conf`, replacing `/var/www/flarum` with your Flarum directory and `www-data` with the user your web server runs as:

```ini
[program:realtime]
command=/usr/bin/php flarum realtime:serve
directory=/var/www/flarum/
numprocs=1
autostart=true
autorestart=true
user=www-data
stdout_logfile=/var/www/flarum/storage/logs/realtime.log
stderr_logfile=/var/www/flarum/storage/logs/realtime-error.log
```

Then load it and check it came up:

```bash
sudo supervisorctl update
sudo supervisorctl status
```

### With systemd

Create `/etc/systemd/system/flarum-realtime.service`:

```ini
[Unit]
Description=flarum-realtime
StartLimitIntervalSec=0

[Service]
Type=simple
User=www-data
WorkingDirectory=/var/www/flarum
ExecStart=/usr/bin/php flarum realtime:serve
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Adjust `WorkingDirectory` to your Flarum directory, `User` to the user your site runs as, and the PHP path in `ExecStart` if yours differs (`whereis php` will tell you). Then:

```bash
sudo systemctl daemon-reload
sudo systemctl start flarum-realtime.service
sudo systemctl status flarum-realtime.service
sudo systemctl enable flarum-realtime.service
```

The last line is what makes it survive a reboot.

## Configurazione

Realtime works with no configuration at all: it derives its settings from your forum's own URL, and generates its own secret. Override any of them by adding a `websocket` block to [`config.php`](../config.md):

```php
return [
    // ..
    'websocket' => [
        'server-port' => 6001,
    ],
];
```

| Option                         | Default                                                                  | What it does                                                                                                                                                                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server-host`                  | `0.0.0.0`                                                                | Host the daemon listens on.                                                                                                                                                                                                                 |
| `server-port`                  | `6001`                                                                   | Port the daemon listens on.                                                                                                                                                                                                                 |
| `js-client-host`               | your forum's host                                                        | Host the browser connects to.                                                                                                                                                                                                               |
| `js-client-port`               | `6001`                                                                   | Port the browser connects to.                                                                                                                                                                                                               |
| `js-client-secure`             | whether your forum URL is `https`                                        | Whether the browser connects over TLS.                                                                                                                                                                                                      |
| `php-client-host`              | your forum's host                                                        | Host Flarum's backend sends events to.                                                                                                                                                                                                      |
| `php-client-port`              | `6001`                                                                   | Port Flarum's backend sends events to.                                                                                                                                                                                                      |
| `php-client-secure`            | whether your forum URL is `https`                                        | Whether the backend talks TLS to the daemon.                                                                                                                                                                                                |
| `php-client-timeout`           | `3`                                                                      | Seconds before the backend gives up sending an event.                                                                                                                                                                                       |
| `max-connections`              | `1000`                                                                   | Maximum concurrent connections. Lower it if the daemon is straining the server.                                                                                                                                             |
| `max-channels-per-connection`  | `100`                                                                    | Most channels a single connection may subscribe to. A real client needs only a handful, so this is a safety limit against a misbehaving or malicious client; raise it only if a legitimate use pushes a connection past it. |
| `max-message-size`             | `16`                                                                     | Largest message a client may send to the daemon, in kilobytes. A client that sends more is disconnected. Raise it only if an extension sends larger client events.                                          |
| `max-client-events-per-second` | `10`                                                                     | How many client events, such as typing signals, one connection may send per second. Any more are dropped. Raise it only if an extension sends them faster.                                                  |
| `app-key`                      | derived from your forum's host                                           | Public key the browser and backend authenticate with.                                                                                                                                                                                       |
| `app-secret`                   | a random secret, generated on install and stored in the forum's settings | Secret used for private channels and for sending events. Never sent to the browser.                                                                                                                                         |

The three groups are worth keeping straight: `server-*` is what the daemon binds to, `js-client-*` is what browsers are told to connect to, and `php-client-*` is how your PHP backend reaches the daemon to hand it events.

:::tip Setting the secret yourself

`app-secret` is a random value that Flarum generates once and keeps in the `flarum-realtime.app-secret` setting, so every server behind the forum shares it. Before flarum/realtime 2.0.3, it was derived from your database password, which anyone who learned that password could work out. Set `app-secret` in `config.php` only if you want to manage it yourself, for example to rotate it: use a long random value, and restart the daemon after changing it.

:::

The daemon also reads two environment variables, for unusual setups only: `WSS_MAX_REQUEST_SIZE_KB` (default `256`) limits the size of an incoming HTTP request's headers, and `WSS_MAX_BODY_SIZE_KB` (default `4096`) the size of an event the backend sends it. Raise the second only if an extension sends very large events.

:::tip Reducing latency

If the daemon runs on the same machine as the forum, pointing the backend at localhost avoids Flarum making a round trip out to your public domain and back just to hand over an event:

```php
'websocket' => [
    'php-client-host' => 'localhost',
],
```

:::

## Impostazioni

Find these on the extension's page in the admin panel.

| Setting                                                    | Default | Descrizione                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Typing indicator**                                       | On      | Shows, in a discussion, that other members are replying, to members with [**View who is typing**](#permissions). When off, typing is neither shown nor sent over the websocket.                                                                                                                                                                              |
| **Discussion list typing dots**                            | On      | Shows a small icon on the discussion list next to any discussion guests can see that someone is replying in. No names are shown.                                                                                                                                                                                                                             |
| **Discussion list typing dots in restricted tags**         | Off     | Also shows the icon for discussions in restricted tags, to members who can see those tags. From Flarum 2.1.1, a discussion that only some of them can see, such as a hidden one or one that is also in another restricted tag, doesn't show the icon to any of them through that tag. Needs [Tags](tags.md). |
| **DiscussionList updates**                                 | On      | When a discussion gets new activity, a button above the discussion list offers to show it, and the list updates by itself after the interval below. When off, the list only changes when it is reloaded.                                                                                                                                                     |
| **Interval to automatically push new discussion activity** | `10`    | In seconds. With `0`, the list never updates by itself: readers click the button to show the new activity.                                                                                                                                                                                                                                   |
| **Notification toast duration**                            | `10`    | How many seconds a notification that arrives live stays on screen. `0` turns these pop-ups off.                                                                                                                                                                                                                                                              |

Members who can see who is typing also get a **Display who is typing** switch on their own **Settings** page, to choose between seeing names and seeing only how many people are typing.

## Permessi

The extension adds two permissions on the **Permissions** page of the admin panel. Neither is given to any group by default, so only admins have them until you grant them.

| Permission                                  | Section  | Descrizione                                                                                                                                                                                     |
| ------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **View who is typing**                      | View     | See the typing indicator in a discussion. It can be given to guests, and with [Tags](tags.md) it can be granted per [restricted tag](tags.md#restricting-tags). |
| **See who is typing anywhere on the forum** | Moderate | See typing across the whole forum, for example in [Deck](deck.md#typing-activity)'s **Typing activity** column.                                                                 |

## Private conversations

With [Messages](messages.md), private conversations update live too: new messages, edits, likes and read receipts arrive as they happen, and members see when the others are typing. The Messages page lists [everything that updates](messages.md#working-with-other-extensions).

- Updates go to whoever is in the conversation at that moment: the members it was sent to, and the current members of any group it was sent to. Someone who leaves the conversation, or leaves a group it was sent to and isn't in it another way, stops getting them straight away, even in a tab they already have open.
- Every member of a conversation sees when the others are typing. The **Typing indicator** setting and the **View who is typing** permission apply only to discussions.
- A member who hides their online status is shown typing only to the members who have **Always view user last seen time**. The others don't see them typing at all.

Messages and Realtime 2.1 need each other at 2.1 or newer: Composer won't install either alongside an older version of the other.

## Sessions

A member's live updates last only as long as the session they signed in with:

- **Logging out** stops them in that browser.
- **Revoking a session** from their **Settings** page stops them for that session only.
- **Logging out everywhere**, **logging out of all other sessions**, **changing their password**, being [suspended](suspend.md#what-a-suspension-does), or their account being **deleted** stops them on every device. Sessions that are still valid reconnect by themselves straight away.
- A session that **expires**, or one removed some other way (by an extension or straight from the database), stops receiving updates within 30 seconds.
- An integration connected with an [API key](../rest-api.md#api-keys) stops receiving updates when the key is deleted.

A page left open after its session has ended, an idle tab without **Remember me** for example, tells the member so and offers to log them in again.

## Running Behind TLS

The daemon speaks plain HTTP. On an `https` forum, browsers will refuse to open an insecure websocket from a secure page, so the connection has to be terminated by your web server and proxied through.

Realtime ships an nginx config for this. Include it inside your server block, **before** your Flarum include:

```nginx
server {
  # your php matching instructions

  include /var/www/flarum/vendor/flarum/realtime/.nginx.conf;
  include /var/www/flarum/.nginx.conf;
}
```

The order matters: the Flarum config has a catch-all that would otherwise swallow the websocket path before the realtime rules are reached.

## Restarting the Daemon

The daemon holds your enabled extensions in memory, so it stops itself within ten seconds of an extension being enabled or disabled. With supervisor or systemd set up as above, it restarts immediately and comes back aware of the change. That is the intended behaviour, not a crash.

To turn that off:

```bash
php flarum realtime:serve --ignore-extension-toggles
```

It also restarts when a session length is saved under **Advanced > Sessions**, so that it expires sessions on the same schedule as the forum. A length set in `config.php` instead needs a restart by hand.

To force a restart yourself, which is the hook to use from a deployment script, ask the running daemon to stop and let the supervisor bring it back:

```bash
php flarum realtime:halt
```

Do this, and restart your queue workers, after every update of Flarum or its extensions: both load their code once, when they start, and keep running the old code until they restart.

## Risoluzione dei problemi

`php flarum realtime:info` is the first thing to reach for. It lists the channels currently open, counts how many signed-in members are connected, and then sends three test events: one directly, one asynchronously, and one through the queue.

Those three tell you different things. If the direct and async events succeed, your backend can reach the daemon, so the `php-client-*` settings and the daemon itself are fine. If those two work but the queued one never arrives, the problem is your queue worker rather than realtime. If none of them succeed, the daemon is not reachable from PHP at all.

**Nothing updates, and no errors.** Check the daemon is running (`supervisorctl status` or `systemctl status flarum-realtime.service`) and that a queue worker is running too. Realtime hands its pushes to the queue, so with no worker consuming it, events simply pile up. `realtime:info` above distinguishes the two cases.

**Members still get updates after logging out.** If the daemon runs on a different machine from the forum, check their clocks. The forum's requests to end sessions are signed with the time they were sent, and the daemon refuses any more than ten minutes out.

**`SendTriggerJob` fails every time.** Raise the queue worker's timeout. The default is 60 seconds, which this job can exceed on a busy forum:

```bash
php flarum queue:work --timeout=360
```

**How many people can it handle?** The daemon is light. One CPU and 1 GB of memory dedicated to the process should serve thousands of concurrent users. Size it generously at first and reduce it once you have seen real usage.

:::tip For developers

Extensions can broadcast their own events over realtime. See [the Realtime extender](../extend/realtime.md) for the developer guide.

:::
