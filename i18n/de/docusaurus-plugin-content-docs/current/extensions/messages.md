---
image: img/extensions/messages-share.png
---

# Messages

![Messages: private conversations between members. Bundled with Flarum 2.0.](/img/docs/extensions/messages.png)

The Messages extension (`flarum/messages`) lets members talk to each other privately, one to one or in groups, away from the forum's discussions. It is a [bundled extension](../extensions.md), but it is not enabled on new installs.

## Installation

The extension ships with Flarum. Enable it from the **Extensions** page of the admin panel.

If it is not present in your install, require it like any other package, then enable it:

```bash
composer require flarum/messages
php flarum cache:clear
```

## Conversations

A conversation is between two members, or a group of them. A member can start one with:

- **Send a message** on the other member's profile;
- **Send a Message** on the Messages page, which asks who the message is for;
- a [link to a new message](#linking-to-a-new-message), from Flarum 2.1.

A message to one member continues the conversation the two already have, rather than starting another. A message to two or more members, or to a [group](#sending-to-groups), starts a group conversation, a new one every time, so the same members can have several.

Only the members of a conversation can see it: the members it was sent to, and the current members of any group it was sent to. That includes admins and moderators: they can't read conversations they aren't part of, not even when a message in one is [reported](#reporting-messages).

## Group conversations

How many members one message can go to is set by **Recipients per message** (see [Settings](#settings)). Set it to 1 to turn group conversations off.

A group conversation without a name is titled with up to three of the other members' names, and the names of the groups it was sent to that you can see, in alphabetical order, then how many more there are, such as "bob, carol, dave +3". Its header says how many members it has, or shows **Participants** when it was sent to a group; select that to see who they are.

### Sending to groups

A message can also go to whole groups, such as your moderators. Choose which groups can receive messages with **Groups that can receive messages** (see [Settings](#settings)); none can until you do, and **Guests** and **Members** can't be chosen. Members with **Start conversations with groups**, only admins by default, then see those groups under **Groups** when choosing who a message is for, and can choose up to 10 of them, with or without members by name. A hidden group is only offered to those who can see hidden groups.

Everyone in the group can read the whole conversation, from its first message, including members who join the group later. Members removed from the group can no longer read it, unless it was also sent to them by name. So anyone who can change a group's members can give someone the conversation's full history. Members of the group are emailed about new messages like any other member.

**Recipients per message** only counts members chosen by name: a group's members don't count towards it. Removing a group from **Groups that can receive messages** doesn't remove it from conversations it is already in.

### Leaving

Any member of a group conversation can leave it with **Leave conversation**. They no longer see it, or hear about new messages in it. What they wrote stays for the others. When the last member leaves, the conversation and its messages are deleted, unless one of its messages has been [reported](#reporting-messages): then nobody can see the conversation, and it is deleted once its last report is gone.

Leaving is for good: the member doesn't get the conversation back through a group it is sent to, now or later, by staying in that group or joining it again. Only whoever started the conversation, or a moderator, can [add them back](#adding-and-removing-members). A conversation sent to a group is never deleted by its members leaving.

A conversation between two members can't be left.

### Adding and removing members

Any member who can write in a group conversation, and can start conversations, can add people to it with **Add people**, in the conversation's menu or its **Details**. Members with **Start conversations with groups** can add groups the same way. Everyone added can read the whole conversation, from its first message. Each person added is checked as a new recipient would be: they must be able to [reply](#members-who-cant-reply), mustn't [refuse new conversations](#refusing-new-conversations), and the conversation can't go past **Recipients per message**. A conversation has at most 10 groups.

Whoever started the conversation, and groups with **Remove people from group conversations** (moderators by default), can take members and groups out of it, with the ✕ beside each in **Details**. Whoever started it can only do so while they can start conversations: not while they are [suspended](suspend.md), for example. Someone taken out loses the conversation as if they had left, even while they are in a group it was sent to; what they wrote stays. Taking out a group takes out those who could only read it through that group. Members leave, rather than take themselves out.

Whoever started the conversation can't take out administrators, though: only groups with **Remove people from group conversations** can. Nor can they take out a group when an administrator could only read the conversation through it, unless that administrator is in it by name or through another group it was sent to. The ✕ isn't shown beside administrators or the Admins group; for other groups, the change is refused when they try.

Someone who left or was taken out can only be added back by whoever started the conversation, or a moderator. A conversation between two members can't have anyone added: start a group conversation instead.

When you update from an earlier release, whoever wrote a conversation's first message is taken to have started it. Where that message was deleted forever, nobody is, and only moderators can take members out.

### Naming

When **Let members name group conversations** is on, any member who can write in a group conversation can name it with **Rename conversation**, or remove its name. Everyone in it then sees the name instead of the list of members. Names are up to 50 characters.

Turning the setting off hides the names already given, rather than removing them: they come back if you turn it on again.

### Notices

When a member leaves or names a group conversation, or adds or removes people or groups, a notice in the conversation says so, such as _alice left the conversation_ or _alice added carol and dave_. Notices don't count as unread, aren't emailed, can't be found in search, and can't be edited or deleted by members.

## Members who can't reply

Members can only message someone who could reply: someone whose groups have **Send private messages**. A member who is [suspended](suspend.md), or who hasn't confirmed their email address, has only a guest's permissions, so they can't reply.

When a member chooses who to message, anyone who can't reply is shown as **Can't reply to messages** and can't be chosen. On that person's profile, **Send a message** is unavailable and says **This user cannot reply**. In an existing conversation with them, the reply box is gone and the conversation shows **This user cannot reply**.

Admins, and any group you grant **Message users without messaging permission**, can message them anyway. Once one of them has sent a message in a conversation, everyone in it can reply there, so a suspended member can answer a moderator. That member still can't start conversations of their own.

A group conversation can only be started if every member chosen by name could reply, or by someone with **Message users without messaging permission**. Once it exists, a member who can't reply doesn't stop the others writing in it.

When you update from an earlier release, conversations that an admin has already written in are opened to replies in the same way.

## Refusing new conversations

Members who don't want private messages can turn on **Don't let others start private conversations with me** in the privacy settings on their **Settings** page. Nobody can then start a conversation with them, put them in a new group conversation, or add them to one. When choosing who to message, they are shown as **Doesn't accept new messages** and can't be chosen, and **Send a message** on their profile says **This user doesn't accept new messages**.

Conversations they are already in carry on. Admins, and any group you grant **Message users without messaging permission**, can still message them. The setting is off by default.

## The Messages page

Members open the Messages page from the **Messages** icon in the header, which counts the conversations with something unread, or from **Messages** in the forum's navigation. The page lists their conversations, and opens none until the member chooses one, so nothing is marked read unseen. On wider screens the open conversation shows beside the list; on phones and tablets it takes the list's place, and the back button in the header returns to the list. The open conversation's name and participants head the page, with **Details** and, where they may, **Rename conversation**, **Add people** and **Leave conversation**. A visitor who opens the page without being logged in is asked to log in, and is brought back to it afterwards.

Where participant avatars or group icons overlap, hover over one to bring it to the front and see it in full.

From the page, members can:

- sort their conversations by **Latest** activity, **Newest** or **Oldest**;
- mark a conversation as read, or all of them with **Mark all as read**. Marking every conversation read clears the count without telling anyone their messages were read (see [Read receipts](#read-receipts));
- see a conversation's participants and when it started, with **Details**.

## Linking to a new message

From Flarum 2.1, a link to `/messages/compose` on your forum opens a new message, ready to send. Put one in a post, a welcome email or a help page, for example so members can contact your moderators in one click.

| Parameter | What it fills in                                                                                                                                                                                    |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `to`      | The members the message is for, by username, separated by commas.                                                                                                                   |
| `groups`  | The [groups](#sending-to-groups) the message is for, by ID, separated by commas. The Mods group's ID is 4; you can find the others' at `/api/groups` on your forum. |
| `content` | The message itself. Encode it as in any link: `%20` for a space, `%0A` for a new line.                                                              |

Each one is optional. For example, this link opens a message to alice and bob that starts with "Hello there":

```
https://example.com/messages/compose?to=alice,bob&content=Hello%20there
```

And this one opens a message to the moderators:

```
https://example.com/messages/compose?groups=4&content=I%20need%20help%20with
```

The link only fills in the message: nothing is sent until the member selects **Send message**, and they can change who it's for and what it says first. When the link is opened:

- A visitor who isn't logged in is asked to log in, and the message opens afterwards.
- A member who can't send messages is told so, and nothing opens.
- A member who is already writing something is asked whether to discard it first. If they keep it, they stay where they were, with what they were writing.
- The recipients are checked as if the member had chosen them themselves. Anyone who can't be messaged is left out, and the member is told who: a username that doesn't exist, the member themselves, a member who [can't reply](#members-who-cant-reply) or [refuses new conversations](#refusing-new-conversations), members beyond **Recipients per message**, or a group the member can't [send to](#sending-to-groups). Anything in `to` or `groups` that can't be a username or a group ID is only counted.
- Finding members by username needs the **Search users** permission, which members have by default. Without it, the members named in `to` are left out.
- A message to one member continues the conversation the two already have, as usual.

The address then changes to the Messages page, so reloading it or going back doesn't open the message again.

## Read receipts

A member's own messages show whether they have been read, beside when they were sent:

| Shown                   | Meaning                                                                                                                            |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| ✓ **Sent**              | Nobody else has read it yet.                                                                                       |
| ✓✓ **Read**             | In a one-to-one conversation, the other member has read it.                                                        |
| ✓✓ **Read by 2 of 5**   | In a group conversation, some of the other members have read it. Select it to see who.             |
| ✓✓ **Read by everyone** | Every other member has read it. In a conversation with a group, that is everyone in the group now. |

A message counts as read when it has been shown to the member in the conversation, when they reply after it, or when they mark that one conversation read. **Mark all as read** doesn't count, so it never tells anyone their messages were read. Apps and other clients using the API mark a conversation read the same way, so they produce receipts too.

Members only see receipts for their own messages, not how far the others have read anyone else's, and never for members they couldn't otherwise see, such as members of a hidden group. With [Realtime](realtime.md), receipts update as members read; without it, they update when the conversation is next loaded.

Receipts start when you update to the release that adds them: messages sent before then show none. Earlier releases moved every conversation's read position when someone used **Mark all as read**, so those positions don't show what was actually read.

Members can stop sharing receipts by turning off **Show others when I've read their messages (and see when they've read mine)** in the privacy settings on their **Settings** page. It works both ways: they then see nobody else's either. Members who don't share receipts aren't counted, so in a group, **Read by everyone** means everyone who shares them. Receipts are shared by default.

## Notifications

When someone sends a member a message, the member gets an email. They get one email per conversation, then no more about that conversation until they've read it. In a group conversation, the email says how many others the message went to.

The **Messages** icon in the header shows new messages whether or not the member is emailed.

With [likes](#likes), a member is also alerted in the forum when someone likes one of their messages. There is no email for it. Taking the like back withdraws the alert. A member who has left the conversation, or whom the member who liked it can't message, isn't alerted.

Members choose which of these they get in the notification settings on their **Settings** page: **Someone sends me a message** for the emails, and **Someone likes one of my messages** for the alerts.

## Editing and deleting messages

Members can edit and delete their own messages for as long as you allow. Choose how long under **Edit own messages** and **Delete own messages** on the **Permissions** page of the admin panel:

| Option               | A member can edit or delete a message they sent                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Indefinitely**     | at any time                                                                                                                                 |
| **For 10 minutes**   | for 10 minutes after sending it                                                                                                             |
| **Until next reply** | while it is the conversation's latest message: until someone sends another, or a notice such as a member leaving follows it |
| **Never**            | never                                                                                                                                       |

Until you choose an option, both are allowed until the next reply.

An edited message is marked **Edited**; hovering over the mark shows who edited it and when.

Deleting a message replaces it with _This message was deleted._ for the other members. Its author still sees what it said, and can restore it within the same time limit.

Only groups with **Delete messages forever** can remove a message for good. Those who can also delete messages do it from a message that has already been deleted; those who can't get **Delete Forever** straight away. Nobody has this permission by default, so only admins can. Deleting a message forever can't be undone, and deleting the last message left in a conversation deletes the conversation.

## Likes

With the Likes extension enabled, members can like messages in their conversations, as they like posts, and see who liked each one. The same rules apply as for posts: a member needs **Like posts**, and can only like their own messages when Likes' **Users may like their own posts** setting is on. They can only like messages in conversations they can reply in, and can't like a deleted message or a notice. A like can always be taken back.

## Reporting messages

From Flarum 2.1, with the Flags extension enabled, members can report a message someone else sent them to moderators, with **Report** in the message's menu. They choose a reason, as when flagging a post: **Inappropriate**, **Spam** or **Other**, with details if they want. They can't report their own messages, notices, or messages that have been deleted.

Whoever reads the report can't open the conversation. The report holds a copy of the message, as the member read it when they reported it, so editing or deleting it afterwards doesn't change what moderators see. The member can also choose **Share the messages around it**: the copy then holds up to 5 messages before the reported one and up to 5 after, leaving out notices and deleted messages. Nothing else of the conversation is shared.

Reported messages appear under **Reported Messages** in the flags dropdown in the header, and on the flags page on phones, counted with flagged posts. Only admins, and groups you grant **View and dismiss reported messages**, see them: moderators of discussions don't, unless you grant it. Opening a report shows every report of that message, who made each, and the copy each member shared; choose whose copy to read when they differ. From there, those who can read reports can:

- **Dismiss Reports**, which removes every report of the message;
- **Suspend** its author, if they can suspend members.

That is all a report lets them do: they can't edit or delete the message. A member who reports the same message again replaces their earlier report. Reports go when the message is deleted forever, or its author's account is deleted. A member's reports go with their account. Reports stay when everyone leaves the conversation, which is kept, out of everyone's sight, until its last report is gone.

## Search

Members can find text from their own conversations in the forum's search, where matches appear under **Messages**. Guests never see this section. A deleted message can only be found by its author. Putting a phrase in quotes finds it [exactly as written](../admin.md#searching-for-an-exact-phrase).

## Flood control

So that a new account can't flood members' inboxes, each member can:

- send one message every 10 seconds. Naming a group conversation, or adding people to one, waits the same way;
- start at most 10 new conversations an hour;
- reach at most 20 members an hour through the conversations they start and the people and groups they add to group conversations, or as many as **Recipients per message** allows, if that's more. The members of a group count, so only members who can send messages without throttling can start a conversation with, or add, a group larger than that.

Only what a member does counts: being added to someone else's group conversation doesn't use up their allowance.

With [likes](#likes), each member can like or unlike messages at most 30 times a minute, and any one message at most 4 times a minute.

Grant **Send messages without throttling** to any group that should skip these limits, such as your moderators.

## Settings

Find these in the **Group conversations** section of the extension's page in the admin panel.

| Setting                                  | Default | Description                                                                                                                                                                                                           |
| ---------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Groups that can receive messages**     | None    | The groups members can [send messages to](#sending-to-groups), if they have **Start conversations with groups**. Removing a group here doesn't remove it from existing conversations. |
| **Recipients per message**               | 10      | How many members one message can be sent to, from 1 to 50. More than one starts a [group conversation](#group-conversations), so 1 turns group conversations off.                     |
| **Let members name group conversations** | Off     | Lets members who can write in a group conversation [name it](#naming). Turning it off hides names already given.                                                                      |

## Permissions

Set these on the **Permissions** page of the admin panel:

| Permission                                     | Granted to by default | What it allows                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Send private messages**                      | Members               | Starting conversations and sending messages.                                                                                                                                                                                                                                                                                                    |
| **Start conversations with groups**            | Admins only           | Sending messages to the groups chosen under **Groups that can receive messages**. See [Sending to groups](#sending-to-groups).                                                                                                                                                                                                  |
| **Message users without messaging permission** | Admins only           | Messaging members who can't send messages themselves. They can then reply in that conversation. See [Members who can't reply](#members-who-cant-reply).                                                                                                                                                         |
| **Edit own messages**                          | Until next reply      | Editing messages the member sent, for the time you choose. See [Editing and deleting messages](#editing-and-deleting-messages).                                                                                                                                                                                                 |
| **Delete own messages**                        | Until next reply      | Deleting messages the member sent, for the time you choose; they can restore them for as long. See [Editing and deleting messages](#editing-and-deleting-messages).                                                                                                                                                             |
| **Remove people from group conversations**     | Mods                  | Taking members and groups out of group conversations the member is in, and adding back those who left or were taken out. Whoever started a conversation can do this in it anyway while they can start conversations, except to administrators. See [Adding and removing members](#adding-and-removing-members). |
| **Delete messages forever**                    | Admins only           | Removing deleted messages for good.                                                                                                                                                                                                                                                                                                             |
| **Send messages without throttling**           | Admins only           | Sending messages without [flood control](#flood-control).                                                                                                                                                                                                                                                                                       |
| **View IP addresses of messages**              | Admins only           | Seeing the IP address each message was sent from. Messages records it for every message.                                                                                                                                                                                                                                        |
| **Report messages**                            | Members               | Reporting messages sent to them to moderators, with Flags enabled. See [Reporting messages](#reporting-messages).                                                                                                                                                                                                               |
| **View and dismiss reported messages**         | Admins only           | Reading reported messages and dismissing their reports, with Flags enabled. It never opens the conversation. See [Reporting messages](#reporting-messages).                                                                                                                                                     |

## Working with other extensions

| Extension                   | What it adds to Messages                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Realtime](realtime.md)     | New messages appear in an open conversation as they are sent, for everyone in it, including the members of groups it was sent to, and edits, deletions, restored messages and likes show straight away; the header's count, and the count of [reported messages](#reporting-messages), update straight away; members see when the other person is typing, and [read receipts](#read-receipts) update as members read.                                                                |
| Mentions                    | Members can mention other members and posts in their messages.                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Likes                       | Members can [like messages](#likes), and are alerted when someone likes theirs.                                                                                                                                                                                                                                                                                                                                                                                                      |
| Flags                       | Members can [report messages](#reporting-messages) to moderators, who read a copy of what was reported but never the conversation.                                                                                                                                                                                                                                                                                                                                                   |
| [MCP](mcp.md)               | AI assistants connected to the forum through MCP can list and read the member's conversations, send messages, mark conversations read, delete the member's own messages, and leave or rename group conversations, with the member's own permissions.                                                                                                                                                                                                                                 |
| [Statistics](statistics.md) | The **PM started** and **PM replies** statistics count conversations and the replies in them.                                                                                                                                                                                                                                                                                                                                                                                        |
| [Audit](audit.md)           | The audit log records when a member starts a conversation and each message they send, with an entry for each member and each group it was sent to, when a message is edited, deleted, restored or deleted forever, with whose it was, each member and group added to or removed from a group conversation, and when a message is reported or its reports dismissed. It never records what a message says.                                                            |
| [GDPR](gdpr.md)             | A member's data export includes their messages. Erasing a member deletes their messages, and removes them from copies held by [reports](#reporting-messages); anonymising them removes the IP addresses recorded with their messages and forgets how far they had read each conversation. Nobody, admins included, can message an anonymised member, in a new conversation or an existing one, and they aren't offered when choosing who to message. |

## For developers

From Flarum 2.1.1, your extension can open the message composer with `openMessageComposer()`, for example from a button of its own:

```tsx
import app from 'flarum/forum/app';
import Button from 'flarum/common/components/Button';
import openMessageComposer from 'ext:flarum/messages/forum/utils/openMessageComposer';

<Button onclick={() => openMessageComposer({ recipients: [user], originalContent: 'Hello!' })} disabled={!app.session.user?.canSendAnyMessage()}>
  {app.translator.trans('acme-example.forum.message_button')}
</Button>
```

It takes the composer's attributes, all optional:

| Attribute         | What it does                                                                                                                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `recipients`      | The users the message is for.                                                                                                                                                                                                     |
| `recipientGroups` | The groups the message is for.                                                                                                                                                                                                    |
| `originalContent` | The text the message starts with.                                                                                                                                                                                                 |
| `replyingTo`      | The conversation to reply in, instead of starting a new message.                                                                                                                                                                  |
| `onsubmit`        | Called with the message once it is sent. By default, the member's list of conversations is updated. Pass your own for a reply opened from within its own conversation, to show the message there. |

It returns a promise that resolves to `true` when the composer has opened, or `false` when the member chose to keep what they were already writing.

It doesn't check that the member may send messages, so check that before offering it, as above. The server checks it again, along with the recipients, when the message is sent.

If your extension also works without Messages, list `flarum/messages` as an [optional dependency](../extend/extending-extensions.md), and only offer the button when `'flarum-messages' in flarum.extensions`.
