---
image: img/extensions/oauth-provider-share.png
---

# OAuth Provider

![OAuth Provider: let people sign in to other apps with their forum account, over OAuth 2.0 and OpenID Connect. New in Flarum 2.1.](/img/docs/extensions/oauth-provider.png)

The OAuth Provider extension (`flarum/oauth-provider`) turns your forum into an **OAuth 2.0 authorization server** and **OpenID Connect provider**. Other applications can then offer "Sign in with" your forum, and act on a member's behalf with the access the member agrees to. These might be another website, a mobile app, or an AI assistant such as Claude or ChatGPT connecting over [MCP](mcp.md).

It is a [bundled extension](../extensions.md), but it is not enabled on new installs.

:::tip For developers

Extensions can add their own scopes and protect their own APIs with tokens from this extension. The developer guide also lists every endpoint for anyone building an application that connects to a forum. See [OAuth Provider](../extend/oauth-provider.md).

:::

## Installation

Enable the extension from the **Extensions** page of the admin panel. If it is not present in your install, require it like any other Flarum package:

```bash
composer require flarum/oauth-provider
php flarum migrate
php flarum cache:clear
```

The extension needs PHP's OpenSSL extension to sign tokens. It also needs the cURL extension to accept applications that identify themselves with a [metadata document](#applications-that-register-themselves).

## How signing in works

1. An application sends the member to your forum.
2. If they aren't signed in, the forum shows its usual login form. Afterwards they continue where they left off.
3. The forum shows a consent screen. It names the application and lists what it is asking for, such as their profile or their email address.
4. When the member selects **Authorize**, they go back to the application, which can now act with the access they granted. If they select **Cancel**, the application is told they declined.

The forum remembers each member's decision. The next time the same application asks for the same access, the member goes straight back without seeing the consent screen. The screen appears again when the application:

- asks for more access;
- changes where it sends members back to;
- asks for the screen explicitly.

The consent screen can't be shown inside another site's frame, so it can't be disguised as part of another page.

## Managing applications

Go to the extension's page in the admin panel. Applications are listed on two tabs:

- **Applications**: the ones an administrator added, such as another site that lets members sign in with their account here.
- **Self-registered**: the ones that [registered themselves](#applications-that-register-themselves), such as AI assistants. They are labelled **Self-registered** or **Metadata document**.

Each application shows its client ID, its redirect URIs, and whether it is revoked. It also shows how many members have connected it and when it was last used.

Only administrators can see and manage applications.

### Who connected an application

Select an application's member count to open the **Users** page filtered to the members who connected it. The same filter works in the Users page search: `connected:<client ID>` finds those members, and `-connected:<client ID>` the others. Only administrators can use it.

### Adding an application

Select **Add client** and fill in:

| Field                   | What it is                                                                                                                                                                                           |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Display name**        | The name members see on the consent screen.                                                                                                                                                          |
| **Redirect URIs**       | Where the forum may send members back to, one per line. The application must use one of them exactly.                                                                                                |
| **Allowed scopes**      | The most the application may ask for, separated by spaces. The default is `openid profile email`. Leave the field empty to allow every scope, including those other extensions add.                  |
| **Confidential client** | On for an application with a server that can keep a secret. Off for an app that runs entirely on a device or in the browser, such as a mobile app or a single-page app. This can't be changed later. |

When you save, the forum shows the **client ID** and, for a confidential client, the **client secret**. The secret is shown only once: copy it into the application straight away.

Redirect URIs must be `https://` URLs. Two exceptions:

- `http://` is allowed for addresses on the same computer (`localhost`, `127.0.0.1` or `[::1]`). For an application that isn't confidential, any port on such an address is accepted.
- Mobile and desktop apps can use their own scheme, such as `com.example.app:/callback`. Only administrators can register these.

An application can have up to 10 redirect URIs.

The scopes the forum offers are:

| Scope     | What the application gets                                |
| --------- | -------------------------------------------------------- |
| `openid`  | An identifier for the member. Needed to sign members in. |
| `profile` | Their display name and avatar.                           |
| `email`   | Their email address, and whether it is confirmed.        |

Other extensions can add more.

### Revoking, rotating and deleting

Use **Edit** to change an application's details. Switching on **Revoked** stops the application at once. Members can't authorize it, and the access it already has stops working. Switch it off again to restore the application.

For a confidential client, **Rotate secret** replaces its secret and shows the new one once. Everything issued to the application stops working at once, and it must use the new secret to connect again. Use this when a secret may have leaked.

**Delete** removes the application, everything issued to it, and members' approvals of it.

Narrowing an application's allowed scopes applies to new sign-ins at once. Access the application already has loses the removed scopes the next time it is renewed.

## Applications that register themselves

Some applications, AI assistants in particular, connect to forums they have never seen. They can't wait for an administrator to add them, so the extension supports two standard ways for them to identify themselves:

- **Dynamic Client Registration** (RFC 7591). The application registers itself at `/oauth/register`.
- **Client ID Metadata Documents.** The application's client ID is an `https://` URL that describes it. The forum fetches it when the application first connects and refreshes it after it expires: by default after an hour, and never sooner than 5 minutes or later than a day.

Applications that identify themselves this way:

- can't keep a secret, so they must prove each request the way mobile apps do (PKCE);
- can only use `https://` redirect URIs, or `http://` ones on the same computer;
- appear on the **Self-registered** tab, where you can revoke or delete them like any other.

Because these applications choose their own name, members see them marked **unverified, self-registered** on the consent screen. The screen also shows which site the member will be sent back to, and for a metadata document, which site describes the application. Until a member has approved such an application, the forum never sends them on to it without showing the consent screen first.

To stop them, see [Choosing which applications may connect](#choosing-which-applications-may-connect).

### Limits and clean-up

Anyone can register an application without signing in, so the forum limits how often it happens from each IP address:

- 10 registration requests an hour, counting refused and malformed ones;
- 20 metadata document fetches an hour.

IPv6 addresses are counted per `/64` network.

A self-registered application that no member ever authorized is deleted after 30 days. This runs daily through the [scheduler](../scheduler.md), or by hand with:

```bash
php flarum oauth:prune-clients
```

## Choosing which applications may connect

The **Settings** tab has a switch for each kind of application. Both are on by default.

- **Allow self-registered applications.** Switched off, no application can register itself or identify itself with a metadata document, and the forum stops advertising either.
- **Allow applications added by an admin.** Switched off, **Add client** is hidden as well.

While a kind is switched off, its applications can't sign members in, and the access they already have stops working. Nothing is deleted: switch it back on and they work again, with the access members gave them.

## What members see

Members find the applications they've approved under **Connected applications** on their **Security** page, listed like their browser sessions. For each one it shows:

- what it can access;
- when it was connected;
- when it last used that access, and from which IP address.

The address is where the application connected from. For an application running on the member's own computer, such as Claude Code, that is the member's address. For one run by a service, such as a connector on claude.ai, it is the service's.

**Revoke** signs the application out at once. It must ask for permission again to come back. With more than one application connected, **Revoke all** does that for every one of them.

**Global Logout**, further down the same page, also disconnects every application, as well as ending the member's sessions. So does a change of the member's password, whether they change it themselves, reset it, or an admin changes it.

## How long access lasts

|                    | Lifetime                               |
| ------------------ | -------------------------------------- |
| Authorization code | 10 minutes, and usable once            |
| Access token       | 1 hour                                 |
| Refresh token      | 1 month, replaced each time it is used |

An application renews its access with its refresh token, without asking the member again. If an authorization code or a refresh token is used a second time, the forum treats it as stolen. It revokes everything that came from the same sign-in, and the application has to send the member through sign-in again.

## Keys and backups

The extension signs tokens with an RSA key, and encrypts authorization codes and refresh tokens with a second key. It creates both the first time it needs them, and stores them in the `oauth_provider_keys` database table. Every server or container behind the forum shares them through the database.

- **Back up the database.** If the keys are lost, every token stops working, and applications have to send members through sign-in again.
- **Keys from an earlier beta**, in `storage/oauth-provider/` or in the settings, are taken over on first use, so tokens they issued keep working. If only some servers have that directory, let one of them answer the first OAuth request after the upgrade. Keep the directory until every server runs Flarum 2.1, then delete it.

### Keys in config.php

To keep the keys out of the database, for example in a secrets manager, set them in `config.php`. Keys set there take precedence over the stored ones:

```php
'oauth_provider' => [
    'signing_key' => getenv('FLARUM_OAUTH_SIGNING_KEY'),
    'encryption_key' => getenv('FLARUM_OAUTH_ENCRYPTION_KEY'),
],
```

- `signing_key` is an RSA private key of at least 2048 bits, in PEM format.
- `encryption_key` is a key such as `php flarum oauth:keys:generate` makes.
- `previous_signing_keys` and `previous_encryption_keys` are optional lists of [replaced keys](#rotating-the-keys) that should keep working. A replaced signing key can be given as its public key.

An entry that is set but empty, such as an environment variable that isn't set, is an error: the forum doesn't fall back to the database. Back up wherever the keys come from, as well as the database.

To move keys a forum already uses into `config.php` without invalidating any token, use `php flarum oauth:keys:export`. Once every server has them in `config.php`, delete the copies in the database with `php flarum oauth:keys:delete-stored`.

### Rotating the keys

`php flarum oauth:keys:rotate` replaces the stored keys. What the replaced keys issued keeps working until it expires: the replaced signing key stays published for two hours, and the replaced encryption key is kept for 32 days. Members don't have to sign in again.

If a key may have leaked, add `--revoke-replaced`. Everything the replaced keys issued stops working at once, and applications have to send members through sign-in again. Applications that check tokens themselves accept the old ones until they fetch `/.well-known/jwks.json` again.

Tokens issued before the upgrade from an earlier beta don't name their key, and some applications check them only against the first key published. Wait an hour after upgrading before the first rotation.

The command doesn't replace keys set in `config.php`, and refuses to run if both are set there. Replace them in `config.php` instead, and keep the replaced ones in `previous_signing_keys` for two hours and in `previous_encryption_keys` for 32 days. If your servers pick up a new `config.php` one at a time, first add the new keys to `previous_signing_keys` and `previous_encryption_keys` on every server, then make them the keys in use. If only one of the keys is set in `config.php`, the command replaces the stored one and reminds you to replace the other there.

### Commands

| Command                                            | What it does                                                                                                                                                                                                            |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `php flarum oauth:keys`                            | Shows where the keys come from, `config.php` or the database, and which are in use. It also warns about stored keys that `config.php` overrides, and about keys left in `storage/oauth-provider/`.                      |
| `php flarum oauth:keys:generate`                   | Prints new keys for `config.php`. It doesn't use or store them.                                                                                                                                                         |
| `php flarum oauth:keys:export`                     | Prints the keys in use, and the replaced ones that still verify or decrypt, for `config.php`.                                                                                                                           |
| `php flarum oauth:keys:rotate [--revoke-replaced]` | Replaces the stored keys. See [Rotating the keys](#rotating-the-keys).                                                                                                                                                  |
| `php flarum oauth:keys:delete-stored`              | Deletes the stored keys that `config.php` overrides. Run it only once every server has the keys in `config.php`: a server without them would create new ones. Database backups made before still hold the deleted keys. |

`oauth:keys:generate` and `oauth:keys:export` print secrets: whoever has them can sign members in to every connected application. Keep their output out of version control and logs.

## Running behind a reverse proxy

The [registration limits](#limits-and-clean-up) count requests per IP address. Flarum takes the address from the web server (`REMOTE_ADDR`) and doesn't read `X-Forwarded-For` itself. Behind a reverse proxy, load balancer or CDN, every request then seems to come from the proxy. All visitors share one limit, and one of them can use it up for everyone.

Configure the web server to restore the visitor's address from the forwarding header, **trusting only your own proxies**:

- **nginx** (`ngx_http_realip_module`):

  ```nginx
  set_real_ip_from <proxy address or range>;
  real_ip_header X-Forwarded-For;
  ```

- **Apache** (`mod_remoteip`):

  ```apache
  RemoteIPHeader X-Forwarded-For
  RemoteIPTrustedProxy <proxy address or range>
  ```

Never trust the header from every address. Anyone could then choose their own address and escape the limits.

## Permissions

| Permission                                | Default |                                                               |
| ----------------------------------------- | ------- | ------------------------------------------------------------- |
| **Connect applications to their account** | Members | Approving applications, and using the ones already connected. |

Members without it can't approve applications, and the applications they connected stop working until they have it again. This is how suspended members are kept out: while suspended they only have guests' permissions. Members whose email address isn't confirmed don't have it either.

Only administrators can manage applications. Members can always revoke their own approvals.

## Audit log

With [Audit](audit.md) enabled, the log records:

- a member connecting an application, and signing in to it again with an approval they gave earlier;
- a member disconnecting an application, or all of them;
- an administrator adding, editing or deleting a client, or rotating its secret.

See [Audit](audit.md#flarum-oauth-provider) for the entries.

## Deleting members

Deleting a member deletes their approvals and everything issued for them.

With [GDPR](gdpr.md) enabled, a member's data export lists the applications they connected. Erasing a member, by deletion or anonymisation, disconnects every one of them. An anonymised member also loses the **Connect applications to their account** permission, as their email address is no longer confirmed.
