---
image: img/extensions/subscriptions-share.png
---

# Subscriptions

![Subscriptions: follow discussions and get notified about new posts. Bundled with Flarum 2.0.](/img/docs/extensions/subscriptions.png)

The Subscriptions extension (`flarum/subscriptions`) lets members follow discussions, to be notified about new posts, and ignore the ones they don't want to see. It is a [bundled extension](../extensions.md), and it is enabled by default.

## Following and ignoring a discussion

Choose **Follow** beside a discussion's posts, or open the menu next to it:

| Option | What it does |
| --- | --- |
| **Not Following** | The default. No notifications about new posts. |
| **Following** | Notifies the member about new posts, and lists the discussion on their **Following** page. |
| **Ignoring** | No notifications about new posts, and hides the discussion from **All Discussions**. It still appears on tag pages and in searches. |

A discussion's menu in the discussion list has **Follow** and **Unfollow** too. Followed discussions carry a star badge, and ignored ones a crossed-out eye.

Ignoring a discussion doesn't stop [mentions](mentions.md): a member who is mentioned there, or whose post is replied to, is still notified.

## Notifications

**Someone posts in a discussion I'm following** is on by default both on the forum and by email. Members change that in their settings, along with these:

| Setting | Default | Description |
| --- | --- | --- |
| **Automatically follow discussions that I reply to** | Off | Follows a discussion when the member replies in it. |
| **Automatically follow discussions that I create** | Off | Follows each discussion the member starts. |
| **Notify about every new post instead of only the last in a discussion** | Off | When off, the member is notified about the first new post since they last read the discussion, and then not again until they have caught up. When on, they are notified about every post. |

Members are only notified about posts they can see, and never about their own.

From Flarum 2.2, reading a post in its discussion also marks the notification about it as read, and so does **Mark All as Read** on the discussion list.

## Finding followed discussions

The **Following** page, linked beside the discussion list, lists the discussions a member follows. In a search, `is:following` and `is:ignoring` find followed and ignored discussions, and `-is:following` leaves the followed ones out.

## Settings and permissions

The extension has no settings or permissions in the admin panel. Every member can follow and ignore discussions.

## Working with other extensions

| Extension | What it adds to Subscriptions |
| --- | --- |
| [Realtime](realtime.md) | Notifications about new posts arrive without reloading the page. |
| [Deck](deck.md) | A **Following** column with the discussions the member follows. |
| [MCP](mcp.md) | AI assistants can follow and ignore discussions for the member who connected them. |
