---
image: img/extensions/mentions-share.png
---

# Mentions

![Mentions: mention members and reply to specific posts. Bundled with Flarum 2.0.](/img/docs/extensions/mentions.png)

The Mentions extension (`flarum/mentions`) lets members mention each other, reply to a specific post, quote it, and notify a whole group at once. It is a [bundled extension](../extensions.md), and it is enabled by default.

## Mentioning someone or something

Type `@` in the composer, or use its **@** button, and pick from the suggestions. In a reply, the suggestions start with the discussion's latest posts; keep typing to find members and groups by name.

| To mention | Type | What the composer inserts |
| --- | --- | --- |
| A member | `@` and their name | `@"Display Name"#1` |
| A post in the discussion | `@` and its author's name | `@"Display Name"#p1` |
| A group | `@` and the group's name | `@"Mods"#g4` |
| A tag, with [Tags](tags.md) | `#` and the tag's name | `#general` |

The number is what counts, so a mention keeps working, and shows the current name, after a member changes theirs.

Mentioning a group needs the [**Mention groups**](#permissions) permission. The **Guests** and **Members** groups can't be mentioned. Readers who can't see a hidden group see "[not available]" in place of its name.

## Replying and quoting

**Reply** under a post opens the composer with a mention of that post. To quote part of it, select the text and choose **Quote**.

A mention of a post links to it, and hovering over the link shows a preview. The mentioned post lists who replied to it underneath.

## Notifications

| Notification | On by default | Sent to |
| --- | --- | --- |
| **Someone mentions me in a post** | Forum | The member mentioned. |
| **Someone replies to one of my posts** | Forum | The author of the post mentioned. |
| **Someone mentions a group I'm a member of in a post** | Forum | Everyone in the group. |

Members choose between forum and email notifications, or neither, in their settings. Nobody is notified about their own posts, or about a post they can't see.

Editing a mention into a post sends its notification, and editing it out removes it again.

From Flarum 2.2, reading a post in its discussion also marks these notifications about it as read, and so does **Mark All as Read** on the discussion list. A mention edited into a post the member had already read stays unread until they open the notification or mark it as read.

## Finding mentions

The **Mentions** tab on a member's profile lists the posts that mention them. In a search for posts, `mentioned:username` finds the same posts.

## Settings

Find this on the extension's page in the admin panel.

| Setting | Default | Description |
| --- | --- | --- |
| **Allow username mention format (@Username)** | On | Also accepts a mention typed as `@Username`, without picking a suggestion. It is converted to the current format when the post is saved. |

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| **Mention groups** | Admins | Mention a group, which notifies everyone in it. |

## Working with other extensions

| Extension | What it adds to Mentions |
| --- | --- |
| [Tags](tags.md) | Members can mention a tag with `#slug`, which links to it in the tag's color. |
| [Messages](messages.md) | Mentions work in private messages too. |
| [Realtime](realtime.md) | Notifications about mentions arrive without reloading the page. |
