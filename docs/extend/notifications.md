# Notifications

Flarum includes a powerful notification system to alert users to new activity.

## Notification Types

### Defining a Notification Type

To define a notification type, you will need to create a new class which implements `Flarum\Notification\Blueprint\BlueprintInterface` and `Flarum\Notification\AlertableInterface`. This class will define your notification's content and behaviour through the following methods:

* `getFromUser()` The `User` model for the user that triggered the notification.
* `getSubject()` The model that the notification is about (eg. the `Post` that was liked).
* `getData()` Any other data you might wish to include for access on the frontend (eg. the old discussion title when renamed).
* `getType()` This is where you name your notification, this will be important for later steps.
* `getSubjectModel()`: Specify the type of model the subject is (from `getSubject`).

Lets take a look at an example from [Flarum Likes](https://github.com/flarum/likes/blob/master/src/Notification/PostLikedBlueprint.php):

```php
<?php

namespace Flarum\Likes\Notification;

use Flarum\Notification\AlertableInterface;
use Flarum\Notification\Blueprint\BlueprintInterface;
use Flarum\Post\Post;
use Flarum\User\User;

class PostLikedBlueprint implements BlueprintInterface, AlertableInterface
{
    public $post;

    public $user;

    public function __construct(Post $post, User $user)
    {
        $this->post = $post;
        $this->user = $user;
    }

    public function getSubject()
    {
        return $this->post;
    }

    public function getFromUser()
    {
        return $this->user;
    }

    public function getData()
    {
    }

    public static function getType()
    {
        return 'postLiked';
    }

    public static function getSubjectModel()
    {
        return Post::class;
    }
}
```

Take a look at [`DiscussionRenamedBlueprint`](https://github.com/flarum/framework/blob/main/framework/core/src/Notification/Blueprint/DiscussionRenamedBlueprint.php) if you want another example.

### Registering a Notification Type

Next, let's register your notification so Flarum knows about it. This will allow users to be able to change how they want to be notified of your notification.
We can do this with the `type` method of the `Notification` extender

* `$blueprint`: Your class static (example: `PostLikedBlueprint::class`)
* `$enabledByDefault`: This is where you set which notification methods will be enabled by default. It accepts an array of strings, include 'alert' to have forum notifications (the bell icon), include 'email' for email notifications. You can use, one both, or none! (example: `['alert']` would set only in-forum notifications on by default)

Lets look at an example from [Flarum Subscriptions](https://github.com/flarum/subscriptions/blob/master/extend.php):

```php
<?php
use Flarum\Extend
use Flarum\Subscriptions\Notification\NewPostBlueprint;

return [
    // Other extenders
    (new Extend\Notification())
        ->type(NewPostBlueprint::class, ['alert', 'email']),
    // Other extenders
];
```

Your notification is coming together nicely! Just a few things left to do!

### Reading a Notification With Its Post

From Flarum 2.2, a notification that tells the user about a post can be marked as read when they read that post in its discussion, or mark its discussion as read. The bundled extensions do this for mentions and for new posts in followed discussions. To have it for your own type, implement `Flarum\Notification\Blueprint\AboutPostInterface`.

If the notification's subject is the post, add the `AboutSubjectPost` trait too, and there is nothing else to write:

```php
use Flarum\Notification\AlertableInterface;
use Flarum\Notification\Blueprint\AboutPostInterface;
use Flarum\Notification\Blueprint\AboutSubjectPost;

class PostAssignedBlueprint implements AboutPostInterface, AlertableInterface
{
    use AboutSubjectPost;

    // getSubject() returns the post
}
```

Otherwise, write the interface's `matchPost()` method. It receives a query on the `posts` table, and limits it to the post that a row of `notifications` is about. `Notification::dataInteger()` reads a number from what your `getData()` returned. This is how Subscriptions does it, whose notifications have the discussion as their subject and the post's number in their data:

```php
use Flarum\Notification\Notification;
use Illuminate\Database\Query\Builder;

public static function matchPost(Builder $posts): void
{
    $posts
        ->whereColumn('posts.discussion_id', 'notifications.subject_id')
        ->where('posts.number', Notification::dataInteger('postNumber'));
}
```

The query runs for each of the user's unread notifications of that type, so match on the post's ID, or on its discussion and number, which are indexed.

Only do this when reading the post tells the user what the notification would. Someone liking a post isn't visible from having read it, so Likes leaves the interface out.

Flarum dispatches `Flarum\Notification\Event\ReadWithPosts` when it reads notifications this way, with the user and the IDs of the notifications.

### Mailable Notifications

In addition to registering our notification to send by email, if we actually want it to send, we need to provide a bit more information: namely, code for generating the email subject and body.
To do this, your notification blueprint should implement [`Flarum\Notification\MailableInterface`](https://api.docs.flarum.org/php/master/flarum/notification/mailableinterface) in addition to [`Flarum\Notification\Blueprint\BlueprintInterface`](https://api.docs.flarum.org/php/master/flarum/notification/blueprint/blueprintinterface).
This comes with 2 additional methods:

- `getEmailViews()` should return an array of email types (both `text` and `html`) to [Blade View](https://laravel.com/docs/12.x/blade) names. The namespaces for these views must [first be registered](routes.md#views). These will be used to generate the body of the email.
- `getEmailSubject(TranslatorInterface $translator)` should return a string for the email subject. An instance of the translator is passed in to enable translated notification emails.

Let's take a look at an example from [Flarum Mentions](https://github.com/flarum/mentions/blob/master/src/Notification/PostMentionedBlueprint.php)

```php
<?php

namespace Flarum\Mentions\Notification;

use Flarum\Database\AbstractModel;
use Flarum\Notification\AlertableInterface;
use Flarum\Notification\Blueprint\BlueprintInterface;
use Flarum\Notification\MailableInterface;
use Flarum\Post\Post;
use Flarum\User\User;
use Symfony\Contracts\Translation\TranslatorInterface;

class PostMentionedBlueprint implements BlueprintInterface, AlertableInterface, MailableInterface
{
    public function __construct(
      public Post $post, 
      public Post $reply
    ) {
    }

    public function getSubject(): ?AbstractModel
    {
        return $this->post;
    }

    public function getFromUser(): ?User
    {
        return $this->reply->user;
    }

    public function getData(): mixed
    {
        return ['replyNumber' => (int) $this->reply->number];
    }

    public function getEmailViews(): array
    {
        return [
          'text' => 'flarum-mentions::emails.plain.postMentioned',
          'html' => 'flarum-mentions::emails.html.postMentioned',
        ];
    }

    public function getEmailSubject(TranslatorInterface $translator): string
    {
        return $translator->trans('flarum-mentions.email.post_mentioned.subject', [
            '{replier_display_name}' => $this->post->user->display_name,
            '{title}' => $this->post->discussion->title
        ]);
    }

    public static function getType(): string
    {
        return 'postMentioned';
    }

    public static function getSubjectModel(): string
    {
        return Post::class;
    }
}
```

:::tip

If you need your notification to be sent by email **only**, you can remove the `AlertableInterface` implementation, which will skip sending an alert for that notification.

:::

#### Mail Templates

Now that we have our email views registered, we need to create the actual email templates. These are Blade views, and should be placed in the `views/emails` directory of your extension (unless you registered a different path). The filenames should match the names you returned in `getEmailViews`.

You can use the following blade components:
* `mail::html.notification`: The HTML template for notification emails. Use this when your notification is a type that can be disabled by the user, as it includes an unsubscribe link.
* `mail::plain.notification`: The plain text template for notification emails. Use this when your notification is a type that can be disabled by the user, as it includes an unsubscribe link.
* `mail::html.information`: The HTML template for informational emails. Use this when your notification is a type that cannot be disabled by the user. For example, the suspensions extension uses this for suspension emails.
* `mail::plain.information`: The plain text template for informational emails. Use this when your notification is a type that cannot be disabled by the user. For example, the suspensions extension uses this for suspension emails.

The footer of the notification template tells the recipient which type of notification the email is for. From Flarum 2.1, it names the type with the translation `core.email.notification.types.<type>`, in the recipient's language, where `<type>` is what your blueprint's `getType()` returns. Add it to your extension's locale file:

```yaml
core:
  email:
    notification:
      types:
        postMentioned: Replies to your posts
```

A type without a name is left out of the footer. Your views receive the name as `$typeName` (`null` when there is none), beside the type key as `$type`.

##### Showing a post in an email

A post can mention groups, tags and discussions that only some members can see. From Flarum 2.1, posts and private messages have two methods that show their content as a given user sees it. Your views receive the recipient as `$user`:

```php
{{-- In the HTML view --}}
{!! $blueprint->post->formatContentFor($user) !!}

{{-- In the plain text view --}}
{!! $blueprint->post->getContentFor($user) !!}
```

Don't use `formatContent()` or `content` for this. Without a request, `formatContent()` renders the post as a guest, so recipients don't see the names of hidden groups or restricted tags they have access to. `content` is the source the author wrote, whoever is reading it.

A model of your own has both methods if it uses the `Flarum\Formatter\HasFormattedContent` trait.

### Notification Drivers

In addition to registering notification types, we can also add new drivers alongside the default `alert` and `email`.
The driver should implement `Flarum\Notification\Driver\NotificationDriverInterface`. Let's look at an annotated example from the [Pusher extension](https://github.com/flarum/pusher/blob/master/src/PusherNotificationDriver.php):

```php
<?php

namespace Flarum\Pusher;

use Flarum\Notification\Blueprint\BlueprintInterface;
use Flarum\Notification\Driver\NotificationDriverInterface;
use Illuminate\Contracts\Queue\Queue;

class PusherNotificationDriver implements NotificationDriverInterface
{
    /**
     * @var Queue
     */
    protected $queue;

    public function __construct(Queue $queue)
    {
        $this->queue = $queue;
    }

    /**
     * {@inheritDoc}
     */
    public function send(BlueprintInterface $blueprint, array $users): void
    {
        // The `send` method is responsible for determining any notifications need to be sent.
        // If not (for example, if there are no users to send to), there's no point in scheduling a job.
        // We HIGHLY recommend that notifications are sent via a queue job for performance reasons.
        if (count($users)) {
            $this->queue->push(new SendPusherNotificationsJob($blueprint, $users));
        }
    }

    /**
     * {@inheritDoc}
     */
    public function registerType(string $blueprintClass, array $driversEnabledByDefault): void
    {
        // This method is generally used to register a user preference for this notification.
        // In the case of pusher, there's no need for this.
    }
}
```

Notification drivers are also registered via the `Notification` extender, using the `driver` method. The following arguments are provided

* `$driverName`: A unique, human readable name for the driver
* `$driverClass`: The class static of the driver (example: `Driver::class`)
* `$typesEnabledByDefault`: An array of types for which this driver should be enabled by default. This will be used in calculating `$driversEnabledByDefault`, which is provided to the `registerType` method of the driver.

Another example from [Flarum Pusher](https://github.com/flarum/pusher/blob/master/extend.php):

```php
<?php

use Flarum\Extend
use Flarum\Pusher\PusherNotificationDriver;

return [
    // Other extenders
    (new Extend\Notification())
        ->driver('pusher', PusherNotificationDriver::class),
    // Other extenders
];
```

## Rendering Notifications

As with everything in Flarum, what we register in the backend, must be registered in the frontend as well.

Similar to the notification blueprint, we need tell Flarum how we want our notification displayed.

First, create a class that extends the notification component. Then, there are 4 functions to add:

* `icon()`: The [Font Awesome](https://fontawesome.com/) icon that will appear next to the notification text (example: `fas fa-code-branch`).
* `href()`: The link that should be opened when the notification is clicked (example: `app.route.post(this.attrs.notification.subject())`).
* `content()`: What the notification itself should show. It should say the username and then the action. It will be followed by when the notification was sent (make sure to use translations).
* `excerpt()`: A little excerpt that is shown below the notification (commonly an excerpt of a post).

*Let take a look at our example shall we?*

From [Flarum Subscriptions](https://github.com/flarum/subscriptions/blob/master/js/src/forum/components/NewPostNotification.js), when a new post is posted on a followed discussion:

```jsx harmony
import Notification from 'flarum/forum/components/Notification';
import username from 'flarum/common/helpers/username';

export default class NewPostNotification extends Notification {
  icon() {
    return 'fas fa-star';
  }

  href() {
    const notification = this.attrs.notification;
    const discussion = notification.subject();
    const content = notification.content() || {};

    return app.route.discussion(discussion, content.postNumber);
  }

  content() {
    return app.translator.trans('flarum-subscriptions.forum.notifications.new_post_text', {user: this.attrs.notification.fromUser()});
  }
}
```

In the example, the icon is a star, the link will go to the new post, and the content will say that "`{user}` posted".

Next, we need to tell Flarum that the notification you send in the backend corresponds to the frontend notification we just created.

Open up your index.js (the forum one) and start off by importing your newly created notification template. Then add the following line:

`app.notificationComponents.{nameOfNotification} = {NotificationTemplate};`

Make sure to replace `{nameOfNotification}` with the name of the notification in your PHP blueprint (`getType()`) and replace `{NotificationTemplate}` with the name of the JS notification template we just made! (Make sure it's imported!)

:::tip

If the subject of your notification is a new model, make sure you have a frontend represantation of it registered in the frontend store. [Read more about it here](./models.md#adding-new-models-1)

:::

Let's give users an option to change their settings for your notification. All you have to do is extend the [`notificationGrid`](https://github.com/flarum/framework/blob/main/framework/core/js/src/forum/components/NotificationGrid.js)'s [`notificationTypes()`](https://github.com/flarum/framework/blob/main/framework/core/js/src/forum/components/NotificationGrid.js#L204) function

From [Flarum-Likes](https://github.com/flarum/likes/blob/master/js/src/forum/index.js):

```js
import { extend } from 'flarum/common/extend';
import app from 'flarum/forum/app';
import NotificationGrid from 'flarum/forum/components/NotificationGrid';

import PostLikedNotification from './components/PostLikedNotification';

app.initializers.add('flarum-likes', () => {
  app.notificationComponents.postLiked = PostLikedNotification;

  extend(NotificationGrid.prototype, 'notificationTypes', function (items) {
    items.add('postLiked', {
      name: 'postLiked',
      icon: 'far fa-thumbs-up',
      label: app.translator.trans('flarum-likes.forum.settings.notify_post_liked_label')
    });
  });
});
```
Simply add the name of your notification (from the blueprint), an icon you want to show, and a description of the notification and you are all set!

### Grouping Notifications

The notification list groups notifications by the discussion they're about, with the discussion's title as the group's header. Flarum finds the discussion from the notification's subject: the subject itself if it is a discussion, or else its `discussion()` relationship, as for a post. Notifications that aren't about a discussion are listed together under the forum's title.

If your notifications aren't about a discussion, you can give them a group of their own with the `Notification` extender's `group()` method, in your forum `extend.js`:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/forum/app';

import BadgeAwardedNotification from './components/BadgeAwardedNotification';

export default [
  new Extend.Notification()
    .add('badgeAwarded', BadgeAwardedNotification)
    .group('badgeAwarded', (notification) => ({
      key: 'acme-badges:awards',
      label: app.translator.trans('acme-badges.forum.notifications.group_label'),
      href: app.route('user.badges', { username: app.session.user.slug() }),
    })),
];
```

The function is called with each notification of that type when the list is drawn, and returns its group:

* `key`: notifications whose groups have the same key are listed together, even when they are of different types. As with discussions, this applies within each page of notifications the list loads. Prefix the key with your extension's ID (`acme-badges:awards`), unless you mean to share a group with another extension.
* `label`: the group's header, as text or as a component.
* `href` (optional): where the header links to: a forum path from `app.route()`, or a full URL to leave the forum. Without it, the header isn't a link.
* `badges` (optional): badges shown before the label.

Return `null` to list a notification with its discussion as usual, for example when only some of your notifications need a group of their own.

## Sending Notifications

*Data doesn't just appear in the database magically*

Now that you have your notification all setup, it's time to actually send the notification to the user!

Thankfully, this is the easiest part, simply use[`NotificationSyncer`](https://github.com/flarum/framework/blob/main/framework/core/src/Notification/NotificationSyncer.php)'s sync function. It accepts 2 arguments:

* `BlueprintInterface`: This is the blueprint to be instantiated we made in the first step, you must include all variables that are used on the blueprint (example: if a user likes a post you must include the `user` model that liked the post).
* `$users`: This accepts an array of `user` modals that should receive the notification

*Whats that? You want to be able to delete notifications too?* The easiest way to remove a notification is to pass the exact same data as sending a notification, except with an empty array of recipients.

Lets take a look at our **final** example for today:

From [Flarum Likes](https://github.com/flarum/likes/blob/master/src/Listener/SendNotificationWhenPostIsLiked.php):

```php
<?php

namespace Flarum\Likes\Listener;

use Flarum\Likes\Event\PostWasLiked;
use Flarum\Likes\Event\PostWasUnliked;
use Flarum\Likes\Notification\PostLikedBlueprint;
use Flarum\Notification\NotificationSyncer;
use Flarum\Post\Post;
use Flarum\User\User;
use Illuminate\Contracts\Events\Dispatcher;

class SendNotificationWhenPostIsLiked
{
    protected $notifications;

    public function __construct(NotificationSyncer $notifications)
    {
        $this->notifications = $notifications;
    }

    public function subscribe(Dispatcher $events)
    {
        $events->listen(PostWasLiked::class, [$this, 'whenPostWasLiked']);
        $events->listen(PostWasUnliked::class, [$this, 'whenPostWasUnliked']);
    }

    public function whenPostWasLiked(PostWasLiked $event)
    {
        $this->syncNotification($event->post, $event->user, [$event->post->user]);
    }

    public function whenPostWasUnliked(PostWasUnliked $event)
    {
        $this->syncNotification($event->post, $event->user, []);
    }

    public function syncNotification(Post $post, User $user, array $recipients)
    {
        if ($post->user->id != $user->id) {
            $this->notifications->sync(
                new PostLikedBlueprint($post, $user),
                $recipients
            );
        }
    }
}
```

The unread and new notification counts shown to each user are cached. `notify()` and the syncer forget them for the users they change. If you change which notifications count for a user some other way, such as updating `is_deleted` with a query of your own, call `Notification::forgetCachedCounts()` with the IDs of the users affected:

```php
use Flarum\Notification\Notification;

Notification::forgetCachedCounts([$user->id]);
```

### One Notification per Action

One action can make several extensions notify the same user: a reply in a discussion they follow that also mentions them, for example. Replying, editing or approving a post and starting a discussion through the API therefore run in a notification scope, and within it each user gets at most one notification per channel (one alert, one email). The first notification sent to them in the scope wins; the others are left out. Only notification types the user has turned on for a channel count, so a type they muted can't take the place of one they want.

The scope travels with jobs queued while it is open, so notifications sent from your own queued jobs are covered too, on every queue driver. You don't need to do anything for the actions above.

To give an action of your own the same limit, run it in a scope:

```php
use Flarum\Notification\NotificationScope;

NotificationScope::run(function () {
    // Dispatch the events, or queue the jobs, that send its notifications.
});
```

`NotificationSyncer::onePerUser()` is deprecated: use `NotificationScope::run()`.

**Awesome!** Now you can spam users with updates on happenings around the forum!

*Tried everything?* Well if you've tried everything then I guess... Kidding. Feel free to post in the [Flarum Community](https://discuss.flarum.org/t/extensibility) and someone will be around to lend a hand!
