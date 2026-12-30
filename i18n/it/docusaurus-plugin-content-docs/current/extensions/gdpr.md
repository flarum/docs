---
image: img/extensions/gdpr-share.png
---

# GDPR

![GDPR Data Management: members can export their data or ask for erasure. Admins choose deletion or anonymization. Bundled with Flarum 2.0.](/img/docs/extensions/gdpr.png)

The GDPR extension (`flarum/gdpr`) gives your members control over their personal data, and gives you the tools to handle their requests. It is a [bundled extension](../extensions.md), and it is disabled by default.

Once it is enabled:

- Every member gets a **Personal data** section in their settings, where they can download a copy of their data or ask for their account to be erased.
- Moderators with the right permission review erasure requests and choose whether to **anonymize** or **delete** the account.
- Confirmed requests nobody handles are processed automatically after 30 days.
- Deleting a user from the forum becomes a GDPR erasure (see [Erasing accounts as a moderator](#erasing-accounts-as-a-moderator)).

The extension handles requests made under the GDPR's right of access and right to erasure. It does not make your forum compliant by itself: what data you collect, why, and for how long is still up to you.

:::warning Set up the scheduler first

The automatic parts of this extension are scheduled tasks: processing erasure requests after 30 days, deleting old export files, and clearing stored IP addresses. Without the [scheduler](../scheduler.md), none of them run. Requests wait for a moderator forever, and export archives, which contain personal data, stay on disk. Nothing tells you this is happening.

:::

## Requirements

- The [scheduler](../scheduler.md), running every minute.
- Working [email](../mail.md). Members confirm an erasure request through a link sent by email.
- A [queue](../queue.md) is recommended. Exports and erasures run as queued jobs. On the default `sync` driver they still work, but they run inside the web request (or the scheduled task) that started them, which can be slow for active accounts.

## Installazione

The extension ships with Flarum but is not enabled by default. Enable it from the **Extensions** page of the admin panel, then check the [settings](#settings) and [permissions](#permissions) below.

If it is not present in your install, require it like any other package:

```bash
composer require flarum/gdpr
php flarum migrate
php flarum cache:clear
```

## Impostazioni

Find these on the extension's page in the admin panel.

| Setting                                      | Default       | Descrizione                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Allow anonymization for erasure requests** | On            | Lets moderators erase an account by [anonymizing](#anonymization) it.                                                                                                                                                                                                                          |
| **Allow deletion for erasure requests**      | Off           | Lets moderators erase an account by [deleting](#deletion) it, along with everything they posted.                                                                                                                                                                                               |
| **Default action for erasure requests**      | Anonymization | The action used when a request is processed automatically after 30 days, and when a moderator erases a user with **Erase using default action**.                                                                                                                                               |
| **Default username for anonymized users**    | `Anonymous`   | The username given to anonymized accounts. The ID of the erasure request is added to it, for example `Anonymous12`. If another account already has that username or its email address, a hyphen and ten random lowercase letters and digits are added as well. |

:::caution Keep the default action allowed

The default action should be one of the actions you allow. If it is not, no account is erased with it:

- The **Erase** modal doesn't offer **Erase using default action**, only a button for each allowed action.
- `DELETE /api/users/{id}` without a `gdprMode` is refused with a 422 error.
- The daily task logs an error and leaves requests due for [automatic processing](#automatic-processing) waiting. They are processed on its first run after you allow the default action or change it. Requests where a moderator already chose an action that is still allowed are processed with that action as usual.

:::

## Permessi

The extension adds three permissions on the **Permissions** page of the admin panel.

| Permission                                           | Scope    | Descrizione                                                                                                                                                                                                                                                                                                                                                       |
| ---------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Process erasure requests**                         | Moderate | See confirmed erasure requests and process them with any allowed action. Also lets the holder cancel a pending request.                                                                                                                                                                                                           |
| **Request and receive data exports for other users** | Moderate | Start a data export for another member. The export is delivered to the person who asked for it, not to the member. From Flarum 2.1.1, only administrators can export another administrator's data, and [the member is emailed](#exporting-data) when someone else exports theirs. |
| **See anonymized user badges**                       | View     | Show an **Anonymized User** badge on anonymized accounts. Can be granted to guests.                                                                                                                                                                                                                                               |

Erasing an account directly from its user controls is available to whoever can delete users, which by default means administrators only.

## What members see

Each member's settings page gets a **Personal data** section with two buttons.

### Exporting data

**Export Data** prepares a ZIP archive of the member's data in the background. When it is ready, the member gets a notification and an email with a download link.

The link works **once** and expires after **one day**. After it has been downloaded or has expired, the archive is deleted from the server by the next run of `gdpr:destroy-exports`. The download records when the file was fetched, with the IP address and browser.

From Flarum 2.1.1, when someone else exports a member's data, the member gets an email saying that a moderator or administrator did so. It doesn't say who, and doesn't include the download link. Members can't turn this email off.

The archive contains:

- A text file naming the forum, the account and the date of the export.
- The member's row from the `users` table, without the ID, password, groups or anonymized flag.
- Their avatar.
- Their public comment posts (content, date, IP address and discussion ID) and the discussions they started (title and date).
- Their access tokens, API keys, email and password tokens and connected login providers, without the token values.
- From Flarum 2.1.1, their erasure request (status, reason, dates and the IP address it was confirmed from) and a record of the exports they requested (dates, and the IP address and browser each was downloaded with). When a moderator exports someone else's data, the erasure request is only included if they have **Process erasure requests**.
- From Flarum 2.1, the bounces and spam complaints [mail providers reported](../mail.md#bounce-handling) for their address, one file per event.
- Anything that other installed extensions [add to the export](../extend/gdpr.md).

### Requesting erasure

**Erase Account** asks the member for their password and an optional reason, then emails them a confirmation link. The link opens a page where they confirm with **Confirm erasure**, and the request only reaches moderators once they do. Members who are logged in as a different account cannot confirm someone else's request; logged-out visitors with the link can.

Opening the link doesn't confirm the request by itself, so mail security scanners, which open links in incoming mail, can't confirm it for the member. This applies from Flarum 2.0.1. Before then, opening the link confirmed the request.

From Flarum 2.1.2, a member who gives a wrong password 5 times has to wait up to 5 minutes before trying again. Wrong passwords given when changing their email address count too. They can still log in meanwhile.

The member can cancel the request from the same place while it waits for their confirmation or for a moderator, but not once it is being processed. A moderator with **Process erasure requests** can also cancel it until then. The member gets a notification and an email when a request is cancelled, and a final email when their account has been erased.

## Handling erasure requests

Users with **Process erasure requests** see an **Account Erasure Requests** dropdown in the forum header whenever there are confirmed requests. Each request shows when it was made, when it was confirmed, the member's reason, and the date it becomes eligible for automatic processing.

The same list is also a page at `/erasure-requests`, which only users with **Process erasure requests** can open. On phones, the button in the header opens this page. From Flarum 2.1, the page can also be opened directly from its address or reloaded.

Processing a request asks for an optional comment, then offers a button for each allowed action: **Anonymize user** and **Delete user**. The erasure runs as a queued job.

### Automatic processing

The daily `gdpr:process-erase-requests` task queues confirmed requests that are still waiting 30 days after confirmation. It uses the [default action](#settings) and records the system as the processor. If a moderator already chose an action and that action is still enabled, the task keeps their choice and records them as the processor. If that action has since been disabled, the task uses the default action and records the system as the processor. When a moderator's chosen action failed, the request's process modal says that automatic processing will use it again, and who chose it.

The same task also requeues erasures that have been processing for at least six hours. It makes up to three attempts to requeue each stuck erasure.

The task tries each request automatically up to three times. After the third failure, or once a stuck erasure has been requeued three times without finishing, the request is no longer processed automatically and waits for a moderator. Its process modal then says that automatic processing failed and requires manual action.

### Anonymization

Anonymization keeps the member's posts and discussions in place but removes who wrote them:

- The username becomes the default anonymous username plus the request ID, and the email becomes `<username>@flarum-gdpr.local`. If either is already taken, a hyphen and ten random lowercase letters and digits are added to the username.
- The password is replaced with a random one, preferences are reset, and the account is removed from all groups.
- The other columns on the `users` table that can be empty are cleared, including data that extensions store there, such as a nickname or bio. Counts such as the number of posts are kept, and so are columns that can't be empty, unless the extension that added them anonymizes them itself.
- The avatar is deleted, along with all access tokens, API keys and connected login providers.
- IP addresses are removed from all their posts.
- From Flarum 2.1, their reported bounces and spam complaints are kept, so the forum's bounce statistics stay meaningful, but with the address and the provider's reason removed.

An anonymized account cannot be acted on afterwards: every permission check against it is denied except deleting it. Its data can no longer be exported by anyone else.

### Deletion

Deletion removes all the member's posts, their avatar, their tokens and, from Flarum 2.1, their reported bounces and spam complaints, then deletes the account itself. Data that other tables link to the account with a database cascade goes with it.

From Flarum 2.0.1, the discussions they posted in are left as if each of their posts had been deleted on its own:

- A discussion with no posts left is deleted.
- A discussion they started that others replied to stays, and now begins at the first remaining reply. It keeps its original start date, and its author is shown as a deleted user.
- Each discussion's reply count, participant count and last post are recalculated. With Tags enabled, so is each tag's most recent discussion.
- Notifications about their posts are removed.

### What is kept after an erasure

The erasure request itself is kept, whether the account was anonymized or deleted, as evidence that the member asked for it. From Flarum 2.1.1, the personal data in it is cleared once it is no longer needed:

- The IP address the request was confirmed from: 90 days after confirmation, or right away when the request is cancelled.
- The member's reason: 90 days after the request was processed or cancelled, or after it was made if it was never confirmed.

The comment a moderator left when processing the request is kept.

The IP address and browser recorded when an export was downloaded are cleared after 90 days, or when the account of whoever requested the export is erased.

### Erasing accounts as a moderator

With GDPR enabled, the **Delete** button in a user's controls is replaced by **Erase**. It does not need a request from the member:

- **Erase using default action** erases the account with the [default action](#settings). It is only offered while the default action is allowed.
- If both actions are allowed, or the default action is not, a separate button is offered for each allowed action: **Anonymize user** and **Delete user**.

The same applies to `DELETE /api/users/{id}` through the REST API, which accepts an optional `gdprMode` of `anonymization` or `deletion` in the request body. An action that is not allowed is refused with a 422 error.

:::caution Removing spam accounts

With the default settings, erasing a spam account **anonymizes** it, so its posts stay on the forum under an anonymous name. To remove the posts as well, allow deletion and use **Delete user**, or remove the posts first.

:::

## Reviewing what is covered

The **GDPR Integrations** page, linked in the admin navigation and from the extension's settings, lists every registered data type with what happens to it on export, anonymization and deletion, and which extension registered it. It also lists `users` table columns that are handled specially, and which fields are treated as personal data.

Check it before choosing your actions. Data stored by an extension is only covered if that extension registers it with GDPR; anything else stays where it is when an account is anonymized, and is not included in exports.

The bundled [Messages](messages.md) extension registers private messages: a member's messages are included in their export, lose their IP addresses when the account is anonymized, and are deleted when it is deleted. Nobody can message an anonymized account.

The bundled [OAuth Provider](oauth-provider.md) extension registers the applications a member connected: they are listed in the export, and every one is disconnected when the account is anonymized or deleted.

## Scheduled tasks

These run daily through the [scheduler](../scheduler.md). You can also run them by hand.

| Command                                  | Descrizione                                                                                                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `php flarum gdpr:process-erase-requests` | Processes [confirmed requests due for erasure](#automatic-processing) and requeues stuck erasures.                                                |
| `php flarum gdpr:destroy-exports`        | Deletes export archives that have been downloaded or have expired.                                                                                |
| `php flarum gdpr:clear-confirmation-ips` | Clears the IP addresses, browsers and reasons that erasure requests and export downloads record, [after 90 days](#what-is-kept-after-an-erasure). |

## Using a separate queue

Exports and erasures can be slow. If your forum runs [named queues](../queue.md#named-queues), you can route all of this extension's jobs to one of them in your `extend.php`:

```php
use Flarum\Extend;
use Flarum\Gdpr\Jobs\GdprJob;

return [
    // Routes every GDPR job (erasures and exports), which both extend GdprJob.
    (new Extend\Queue())
        ->route(GdprJob::class, 'low'),
];
```

## Export storage

Export archives are written to the `gdpr-export` [filesystem disk](../extend/filesystem.md), which defaults to `storage/gdpr-exports`. They contain personal data, so make sure that directory is not served by your web server.

## Audit log

When the [Audit](audit.md) extension is enabled, requests, confirmations, cancellations, erasures and exports are all recorded. See [Flarum GDPR](audit.md#flarum-gdpr) in Audit's list of logged actions.

## Known limitations

- Posts and discussions marked as private by an extension are not included in exports unless that extension adds them.

:::tip For developers

If your extension stores personal data, register it so it is exported, anonymized and deleted along with the rest of the account. See [Integrating with GDPR](../extend/gdpr.md).

:::
