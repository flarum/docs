# Notificaciones

Flarum incluye un potente sistema de notificaciones para alertar a los usuarios de nuevas actividades.

## Tipos de notificaciones

### Definir un tipo de notificación

To define a notification type, you will need to create a new class which implements `Flarum\Notification\Blueprint\BlueprintInterface` and `Flarum\Notification\AlertableInterface`. Esta clase definirá el contenido y el comportamiento de su notificación a través de los siguientes métodos:

- `getFromUser()` The `User` model for the user that triggered the notification.
- `getSender()` El modelo del usuario que ha activado la notificación.
- `getData()` Cualquier otro dato que desee incluir para el acceso en el frontend (por ejemplo, el título de la antigua discusión cuando se renombra).
- `getType()` Aquí es donde se nombra la notificación, esto será importante para los pasos posteriores.
- `getSubjectModel()`: Specify the type of model the subject is (from `getSubject`).

Veamos un ejemplo de [Flarum Likes](https://github.com/flarum/likes/blob/master/src/Notification/PostLikedBlueprint.php):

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

### Registrar un tipo de notificación

A continuación, vamos a registrar su notificación para que Flarum la conozca. Esto permitirá a los usuarios ser capaces de cambiar cómo quieren ser notificados de su notificación.
Podemos hacer esto con el método `type` del extensor `Notification`.

- `$blueprint`: Su clase estática (ejemplo: `PostLikedBlueprint::class`)
- `$enabledByDefault`: Aquí es donde estableces qué métodos de notificación estarán habilitados por defecto. Acepta un array de cadenas, incluye 'alert' para tener notificaciones del foro (el icono de la campana), incluye 'email' para las notificaciones por correo electrónico. Puedes usar, uno de los dos, o ninguno. (ejemplo: `['alert']` activaría sólo las notificaciones en el foro por defecto)

Veamos un ejemplo de [Flarum Subscriptions](https://github.com/flarum/subscriptions/blob/master/extend.php):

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

Tu notificación está quedando muy bien. Sólo faltan algunas cosas por hacer.

### Notificaciones que se pueden enviar por correo

Además de registrar nuestra notificación para que se envíe por correo electrónico, si realmente queremos que se envíe, tenemos que proporcionar un poco más de información: concretamente, el código para generar el asunto y el cuerpo del correo electrónico.
Para ello, tu blueprint de notificación debe implementar [`Flarum\tification\MailableInterface`](https://api.docs.flarum.org/php/master/flarum/notification/mailableinterface) además de [`Flarum\tification\Blueprint\BlueprintInterface`](https://api.docs.flarum.org/php/master/flarum/notification/blueprint/blueprintinterface).
Esto viene con 2 métodos adicionales:

- `getEmailViews()` should return an array of email types (both `text` and `html`) to [Blade View](https://laravel.com/docs/12.x/blade) names. Los espacios de nombres para estas vistas deben [primero ser registrados](routes.md#views). Estos se utilizarán para generar el cuerpo del correo electrónico.
- `getEmailSubject(TranslatorInterface $translator)` debe devolver una cadena para el asunto del correo electrónico. Se pasa una instancia del traductor para habilitar los correos electrónicos de notificación traducidos.

Veamos un ejemplo de [Flarum Mentions](https://github.com/flarum/mentions/blob/master/src/Notification/PostMentionedBlueprint.php)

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

- `mail::html.notification`: The HTML template for notification emails. Use this when your notification is a type that can be disabled by the user, as it includes an unsubscribe link.
- `mail::plain.notification`: The plain text template for notification emails. Use this when your notification is a type that can be disabled by the user, as it includes an unsubscribe link.
- `mail::html.information`: The HTML template for informational emails. Use this when your notification is a type that cannot be disabled by the user. For example, the suspensions extension uses this for suspension emails.
- `mail::plain.information`: The plain text template for informational emails. Use this when your notification is a type that cannot be disabled by the user. For example, the suspensions extension uses this for suspension emails.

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

### Controladores de notificaciones

Además de registrar tipos de notificación, también podemos añadir nuevos controladores junto a los predeterminados `alert` y `email`.
El controlador debe implementar `Flarum\Notification\Driver\NotificationDriverInterface`. Veamos un ejemplo anotado de la [extensión Pusher](https://github.com/flarum/pusher/blob/master/src/PusherNotificationDriver.php):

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
        // El método `send` se encarga de determinar si es necesario enviar notificaciones.
        // Si no (por ejemplo, si no hay usuarios a los que enviar), no tiene sentido programar un trabajo.
        // Recomendamos encarecidamente que las notificaciones se envíen a través de una cola de trabajo por razones de rendimiento.
        if (count($users)) {
            $this->queue->push(new SendPusherNotificationsJob($blueprint, $users));
        }
    }

    /**
     * {@inheritDoc}
     */
    public function registerType(string $blueprintClass, array $driversEnabledByDefault): void
    {
        // Este método se utiliza generalmente para registrar una preferencia del usuario para esta notificación.
        // En el caso de pusher, no hay necesidad de esto.
    }
}
```

Los controladores de notificaciones también se registran a través del extensor `Notification`, utilizando el método `driver`. Se proporcionan los siguientes argumentos

- `$driverName`: Un nombre único y legible para el controlador
- `$driverClass`: The class static of the driver (example: `Driver::class`)
- `$typesEnabledByDefault`: Un array de tipos para los que este controlador debería estar habilitado por defecto. Se utilizará para calcular `$driversEnabledByDefault`, que se proporciona al método `registerType` del controlador.

Otro ejemplo de [Flarum Pusher](https://github.com/flarum/pusher/blob/master/extend.php):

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

## Notificaciones de renderización

Como todo en Flarum, lo que registramos en el backend, debe ser registrado también en el frontend.

Al igual que en el plano de notificaciones, tenemos que decirle a Flarum cómo queremos que se muestre nuestra notificación.

Primero, crear una clase que extienda el componente de notificación. Entonces, hay 4 funciones que añadir:

- `icon()`: El icono [Font Awesome](https://fontawesome.com/) que aparecerá junto al texto de la notificación (ejemplo: `fas fa-code-branch`).
- `href()`: El enlace que debe abrirse al hacer clic en la notificación (ejemplo: `app.route.post(this.attrs.notification.subject())`).
- `content()`: Lo que debe mostrar la notificación en sí. Debería decir el nombre de usuario y luego la acción. Le seguirá la fecha de envío de la notificación (asegúrate de usar las traducciones).
- `excerpt()`: A little excerpt that is shown below the notification (commonly an excerpt of a post).

_Veamos nuestro ejemplo, ¿de acuerdo?_

De [Flarum Subscriptions](https://github.com/flarum/subscriptions/blob/master/js/src/forum/components/NewPostNotification.js), cuando se publica un nuevo post en una discusión seguida:

```jsx harmony
import Notification from 'flarum/components/Notification';
import username from 'flarum/helpers/username';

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
    return app.translator.trans('flarum-subscriptions.forum.notifications.new_post_text', {user: this.attrs.notification.sender()});
  }
}
```

In the example, the icon is a star, the link will go to the new post, and the content will say that "`{user}` posted".

A continuación, tenemos que decirle a Flarum que la notificación que envía en el backend se corresponde con la notificación del frontend que acabamos de crear.

Abre tu index.js (el del foro) y empieza importando tu plantilla de notificación recién creada. Luego añade la siguiente línea

`app.notificationComponents.{nombreDeLaNotificación} = {NotificationTemplate};`

Asegúrate de sustituir `{nameOfNotification}` por el nombre de la notificación en tu plano PHP (`getType()`) y sustituye `{NotificationTemplate}` por el nombre de la plantilla de notificación JS que acabamos de crear. (¡Asegúrate de que se importa!)

:::tip

If the subject of your notification is a new model, make sure you have a frontend represantation of it registered in the frontend store. [Read more about it here](./models.md#adding-new-models-1)

:::

Vamos a dar a los usuarios una opción para cambiar la configuración de su notificación. All you have to do is extend the [`notificationGrid`](https://github.com/flarum/framework/blob/main/framework/core/js/src/forum/components/NotificationGrid.js)'s [`notificationTypes()`](https://github.com/flarum/framework/blob/main/framework/core/js/src/forum/components/NotificationGrid.js#L204) function

De [Flarum-Likes](https://github.com/flarum/likes/blob/master/js/src/forum/index.js):

```js
import { extend } from 'flarum/extend';
import app from 'flarum/app';
import NotificationGrid from 'flarum/components/NotificationGrid';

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

Sólo tienes que añadir el nombre de tu notificación (desde el plano), un icono que quieras mostrar y una descripción de la notificación y ya está todo listo.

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

- `key`: notifications whose groups have the same key are listed together, even when they are of different types. As with discussions, this applies within each page of notifications the list loads. Prefix the key with your extension's ID (`acme-badges:awards`), unless you mean to share a group with another extension.
- `label`: the group's header, as text or as a component.
- `href` (optional): where the header links to: a forum path from `app.route()`, or a full URL to leave the forum. Without it, the header isn't a link.
- `badges` (optional): badges shown before the label.

Return `null` to list a notification with its discussion as usual, for example when only some of your notifications need a group of their own.

## Envío de notificaciones

_Los datos no aparecen en la base de datos por arte de magia_

Ahora que tienes tu notificación configurada, es el momento de enviar la notificación al usuario.

Thankfully, this is the easiest part, simply use[`NotificationSyncer`](https://github.com/flarum/framework/blob/main/framework/core/src/Notification/NotificationSyncer.php)'s sync function. Acepta 2 argumentos:

- `BlueprintInterface`: Este es el blueprint a instanciar que hicimos en el primer paso, debes incluir todas las variables que se usan en el blueprint (ejemplo: si a un usuario le gusta un post debes incluir el modelo `user` que le gustó el post).
- `$users`: Acepta un array de modelos de `user` que deben recibir la notificación

_¿Qué es eso? ¿Quieres poder eliminar notificaciones también?_ La forma más sencilla de eliminar una notificación es pasar exactamente los mismos datos que al enviar una notificación, pero con una matriz de destinatarios vacía.

Veamos nuestro **último** ejemplo de hoy:

De [Flarum Likes](https://github.com/flarum/likes/blob/master/src/Listener/SendNotificationWhenPostIsLiked.php):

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

**¡Genial!** Ahora puedes enviar spam a los usuarios con actualizaciones de los acontecimientos del foro.

**¿Intentaste todo?** Bueno, si lo intentaste todo, supongo que... Es una broma. ¡Siéntete libre de postear en la [Comunidad Flarum](https://discuss.flarum.org/t/extensibility) o en el [Discord](https://flarum.org/discord/) y alguien estará por ahi para echarte una mano!
