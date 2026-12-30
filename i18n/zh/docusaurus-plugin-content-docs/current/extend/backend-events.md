# Backend Events

Often, an extension will want to react to some events occuring elsewhere in Flarum. For instance, we might want to increment a counter when a new discussion is posted, send a welcome email when a user logs in for the first time, or add tags to a discussion before saving it to the database. These events are known as **domain events**, and are broadcasted across the framework through [Laravel's event system](https://laravel.com/docs/12.x/events).

For a full list of backend events, see our [API documentation](https://api.docs.flarum.org/php/master/search.html?search=Event). Domain events classes are organized by namespace, usually `Flarum\TYPE\Event`.

:::info [Flarum CLI](https://github.com/flarum/cli)

You can use the CLI to automatically generate event listeners:

```bash
$ flarum-cli make backend event-listener
```

:::

## Listening to Events

You can attach a listener to an event using the [`Event`](https://api.docs.flarum.org/php/master/flarum/extend/event) [extender](start.md#extenders):

```php
use Flarum\Extend;
use Flarum\Post\Event\Deleted;
use Symfony\Contracts\Translation\TranslatorInterface;


return [
    (new Extend\Event)
        ->listen(Deleted::class, function($event) {
            // do something here
        })
        ->listen(Deleted::class, PostDeletedListener::class)
];
```

```php
class PostDeletedListener
{
    protected $translator;

    public function __construct(TranslatorInterface $translator)
    {
        $this->translator = $translator;
    }

    public function handle(Deleted $event)
    {
        // Your logic here
    }
}
```

As shown above, a listener class can be used instead of a callback. This allows you to [inject dependencies](https://laravel.com/docs/12.x/container) into your listener class via constructor parameters. In this example we resolve a translator instance, but we can inject anything we want/need.

A listener can also name a class and the method to call on it, which is handy when one class handles several events. The class is resolved through the container in the same way, so it can take dependencies, and the method does not have to be static:

```php
use Flarum\Extend;
use Flarum\Post\Event\Deleted;
use Flarum\Post\Event\Restored;

return [
    (new Extend\Event)
        ->listen(Deleted::class, [PostCountListener::class, 'whenPostDeleted'])
        ->listen(Restored::class, [PostCountListener::class, 'whenPostRestored']),
];
```

:::info

Flarum 2.0.0 only accepts this form when the method is `static`: an instance method throws a `TypeError` when `extend.php` loads. From Flarum 2.0.1, either works.

:::

You can also listen to multiple events at once via an event subscriber. You can also listen to multiple events at once via an event subscriber. This is useful for grouping common functionality; for instance, if you want to update some metadata on changes to posts:

```php
use Flarum\Extend;
use Flarum\Post\Event\Deleted;
use Flarum\Post\Event\Saving;
use Symfony\Contracts\Translation\TranslatorInterface;


return [
    (new Extend\Event)
        ->subscribe(PostEventSubscriber::class),
];
```

```php
class PostEventSubscriber
{
    protected $translator;

    public function __construct(TranslatorInterface $translator)
    {
        $this->translator = $translator;
    }

    public function subscribe($events)
    {
        $events->listen(Deleted::class, [$this, 'handleDeleted']);
        $events->listen(Saving::class, [$this, 'handleSaving']);
    }

    public function handleDeleted(Deleted $event)
    {
        // Your logic here
    }

    public function handleSaving(Saving $event)
    {
        // Your logic here
    }
}
```

## Dispatching Events

Dispatching events is very simple. Dispatching events is very simple. 就像这样：

```php
use Flarum\Post\Event\Deleted;
use Illuminate\Contracts\Events\Dispatcher;


class SomeClass
{
    /**
      * @var Dispatcher
      */
    protected $events;

    /**
      * @param Dispatcher $events
      */
    public function __construct(Dispatcher $events)
    {
        $this->events = $events;
    }

    public function someMethod()
    {
        // Logic
        $this->events->dispatch(
            new Deleted($somePost, $someActor)
        );
        // More Logic
    }
}
```

## Notable Core Events

Most of Flarum's domain events are listed in the [API documentation](https://api.docs.flarum.org/php/master/search.html?search=Event). A few lifecycle events are worth calling out specifically.

### `Flarum\Discussion\Event\Deleted`

Fired after a discussion is permanently deleted. From Flarum 2.1.2, this also covers the discussion that is automatically removed when its last post is permanently deleted. The event carries the actor from the post deletion when available.

For API requests that delete the last post, `Flarum\Discussion\Event\Deleting` runs before the post is removed. Listeners can still read the post and check who can see the discussion at that point.

### `Flarum\Foundation\Event\ApplicationBooted`

Fired after the application has finished booting — all service providers have registered and booted, and all extension extenders have been applied — but before any HTTP request is handled. This is the earliest reliable point at which all bindings, extensions, and settings are fully available.

This is useful for one-time setup that must happen after the entire extension system is ready but before any request is processed:

```php
use Flarum\Extend;
use Flarum\Foundation\Event\ApplicationBooted;

return [
    (new Extend\Event())
        ->listen(ApplicationBooted::class, function () {
            // Everything is booted. Safe to resolve any binding or read any setting.
        }),
];
```

:::tip

This event fires on every request. If you are doing work that should only happen once (e.g. warming a cache), make sure to guard against repeated execution yourself.

:::

## Custom Events

As an extension developer you can define your own events to allow yourself (or other extensions) to react to events in your extension. Events are generally instances of simple classes (no need to extend anything). When defining a new event, you'll typically want to use public properties, and maybe some methods for convenience of users. For example, if we take a look at <code>Flarum\Post\Event\Deleted</code>, it's just a wrapping around some data:
Events are generally instances of simple classes (no need to extend anything). 当定义一个新事件时，您通常想要使用公共属性，也许是一些方便用户的方法。
For example, if we take a look at `Flarum\Post\Event\Deleted`, it's just a wrapping around some data:

```php
<?php

/*
 * This file is part of Flarum.
 *
 * For detailed copyright and license information, please view the
 * LICENSE file that was distributed with this source code.
 */

namespace Flarum\Post\Event;

use Flarum\Post\Post;
use Flarum\User\User;

class Deleted
{
    /**
     * @var Post
     */
    public $post;

    /**
     * @var User
     */
    public $actor;

    /**
     * @param Post $post
     * @param User $user
     */
    public function __construct(Post $post, User $actor = null)
    {
        $this->post = $post;
        $this->actor = $actor;
    }
}
```
