# Notifiche

Flarum include un potente sistema di notifica per avvisare gli utenti di nuove attività.

## Tipi di notifiche

### Definizione di un tipo di notifica

To define a notification type, you will need to create a new class which implements `Flarum\Notification\Blueprint\BlueprintInterface` and `Flarum\Notification\AlertableInterface`. Questa classe definirà il contenuto e il comportamento della notifica tramite i seguenti metodi:

- `getSubject()` Il modello su cui si riferisce la notifica (ad es.
- `getSender()` Il modello `User` per l'utente che ha attivato la notifica.
- `getData()` Qualsiasi altro dato che potresti voler includere per l'accesso sul frontend (es. Il vecchio titolo della discussione quando rinominato).
- `getType()` Qui è dove assegni il nome alla notifica, questo sarà importante per i passaggi successivi.
- `getSubjectModel()`: Specify the type of model the subject is (from `getSubject`).

Diamo un'occhiata a un esempio tratto da [Flarum Likes](https://github.com/flarum/likes/blob/master/src/Notification/PostLikedBlueprint.php):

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

### Registrazione di un tipo di notifica

Quindi, registriamo la tua notifica in modo che Flarum lo sappia. Ciò consentirà agli utenti di modificare il modo in cui desiderano ricevere l'avviso della notifica.
Possiamo farlo con il metodo `type` dell'extender `Notification`

- `$blueprint`: La tua classe statica (esempio: `PostLikedBlueprint::class`)
- `$enabledByDefault`: Qui è dove imposti i metodi di notifica che saranno abilitati per impostazione predefinita. Accetta una serie di stringhe, include "alert" per avere notifiche del forum (l'icona della campana), include "email" per le notifiche email. Puoi usarne uno entrambi o nessuno! (esempio: `['alert']` imposterebbe solo le notifiche nel forum per impostazione predefinita)

Vediamo un esempio da [Flarum Subscriptions](https://github.com/flarum/subscriptions/blob/master/extend.php):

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

La tua notifica sta venendo davvero bene! Rimangono solo poche cose da fare!

### Notifiche spedibili

Oltre a registrare la nostra notifica da inviare via e-mail, se vogliamo effettivamente inviarla, dobbiamo fornire un po 'più di informazioni: vale a dire, il codice per generare l'oggetto e il corpo dell'e-mail.
A tale scopo, è necessario implementare [`Flarum\Notification\MailableInterface`](https://api.docs.flarum.org/php/master/flarum/notification/mailableinterface) in aggiunta a [`Flarum\Notification\Blueprint\BlueprintInterface`](https://api.docs.flarum.org/php/master/flarum/notification/blueprint/blueprintinterface). Questo viene fornito con 2 metodi aggiuntivi:
Questo viene fornito con 2 metodi aggiuntivi:

- `getEmailViews()` should return an array of email types (both `text` and `html`) to [Blade View](https://laravel.com/docs/12.x/blade) names. I namespace per queste devono [prima essere registrati](routes.md#views). Questi poi verranno utilizzati per generare il corpo dell'email.
- `getEmailSubject(TranslatorInterface $translator)` dovrebbe restituire una stringa per l'oggetto dell'email. Viene passata un'istanza del traduttore per abilitare le e-mail di notifica tradotte.

Diamo un'occhiata a un esempio tratto da [Menzioni di Flarum](https://github.com/flarum/mentions/blob/master/src/Notification/PostMentionedBlueprint.php)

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

### Driver di notifica

Oltre a registrare i tipi di notifica, possiamo anche aggiungere nuovi driver accanto a quelli predefiniti `alert` e `email`.
Il driver dovrebbe implementare `Flarum\Notification\Driver\NotificationDriverInterface`. Diamo un'occhiata a un esempio annotato dall'[estensione Pusher](https://github.com/flarum/pusher/blob/master/src/PusherNotificationDriver.php):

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
        // Consigliamo ALTAMENTE che le notifiche vengano inviate tramite una coda per motivi di prestazioni.
        if (count($users)) {
            $this->queue->push(new SendPusherNotificationsJob($blueprint, $users));
        }
    }

    /**
     * {@inheritDoc}
     */
    public function registerType(string $blueprintClass, array $driversEnabledByDefault): void
    {
        // Questo metodo è generalmente utilizzato per registrare una preferenza utente per questa notifica.
        // Nel caso di Pusher, non ce n'è bisogno.
    }
}
```

Anche i driver di notifica vengono registrati tramite l'extender `Notification`, usando il metodo `driver`. Vengono forniti i seguenti argomenti

- `$driverName`: Un nome unico e leggibile per il driver
- `$driverClass`: The class static of the driver (example: `Driver::class`)
- `$typesEnabledByDefault`: Un array di tipi per i quali questo driver dovrebbe essere abilitato per impostazione predefinita. Questo verrà utilizzato nel calcolo `$driversEnabledByDefault`, che viene fornito dal metodo `registerType` del driver.

Un altro esempio da [Flarum Pusher](https://github.com/flarum/pusher/blob/master/extend.php):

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

## Notifiche di rendering

Come per tutto in Flarum, ciò che registriamo nel backend, deve essere registrato anche nel frontend

Come per i progetti di notifica, dobbiamo dire a Flarum come vogliamo che venga visualizzata la nostra notifica.

Innanzitutto, crea una classe che estenda il componente di notifica. Quindi, ci sono 4 funzioni da aggiungere:

- `icon()`: Le icone [Font Awesome](https://fontawesome.com/) che appariranno accanto al testo della notifica (esempio: `fas fa-code-branch`).
- `href()`: Il collegamento che dovrebbe essere aperto quando si fa clic sulla notifica (esempio: `app.route.post(this.attrs.notification.subject())`).
- `content()`: Cosa dovrebbe mostrare la notifica stessa. Dovrebbe dire il nome utente e quindi l'azione. Sarà seguito da quando è stata inviata la notifica (assicurati di utilizzare le traduzioni).
- `excerpt()`: A little excerpt that is shown below the notification (commonly an excerpt of a post).

_Diamo un'occhiata al nostro esempio, vero?_

From [Flarum Subscriptions](https://github.com/flarum/subscriptions/blob/master/js/src/forum/components/NewPostNotification.js), when a new post is posted on a followed discussion:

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

Successivamente, dobbiamo dire a Flarum che la notifica che invii nel backend corrisponde alla notifica frontend che abbiamo appena creato.

Apri il tuo index.js (quello del forum) e inizia importando il modello di notifica appena creato. Quindi aggiungi la seguente riga:

`app.notificationComponents.{nameOfNotification} = {NotificationTemplate};`

Assicurati di sostituire `{nameOfNotification}`con il nome della notifica nel tuo progetto PHP (`getType()`) e sostituisci `{NotificationTemplate}` con il nome del modello di notifica JS che abbiamo appena creato! (Assicurati che sia importato!)

:::tip

If the subject of your notification is a new model, make sure you have a frontend represantation of it registered in the frontend store. [Read more about it here](./models.md#adding-new-models-1)

:::

Diamo agli utenti un'opzione per modificare le loro impostazioni per la tua notifica. All you have to do is extend the [`notificationGrid`](https://github.com/flarum/framework/blob/main/framework/core/js/src/forum/components/NotificationGrid.js)'s [`notificationTypes()`](https://github.com/flarum/framework/blob/main/framework/core/js/src/forum/components/NotificationGrid.js#L204) function

From [Flarum-Likes](https://github.com/flarum/likes/blob/master/js/src/forum/index.js):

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

Aggiungi semplicemente il nome della tua notifica (dal progetto), un'icona che desideri mostrare e una descrizione della notifica e il gioco è fatto!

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

## Inviare Notifiche

_I dati non appaiono solo magicamente nel database_

Ora che hai configurato la tua notifica, è il momento di inviarla all'utente!

Thankfully, this is the easiest part, simply use[`NotificationSyncer`](https://github.com/flarum/framework/blob/main/framework/core/src/Notification/NotificationSyncer.php)'s sync function. Accetta due argomenti:

- `BlueprintInterface`: This is the blueprint to be instantiated we made in the first step, you must include all variables that are used on the blueprint (example: if a user likes a post you must include the `user` model that liked the post).
- `$users`: Questo accetta un array di `user` che dovrebbe ricevere la notifica

\*Che cos'è? Vuoi essere in grado di eliminare anche le notifiche? \* Il modo più semplice per rimuovere una notifica è passare esattamente gli stessi dati dell'invio di una notifica, tranne che con un array vuoto di destinatari.

Diamo un'occhiata al nostro \*\* ultimo \*\* esempio di oggi:

Da [Flarum Likes](https://github.com/flarum/likes/blob/master/src/Listener/SendNotificationWhenPostIsLiked.php):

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

**Fantastico!** Ora puoi spammare gli utenti con aggiornamenti sugli eventi del forum!

_Provato tutto?_ Beh, se hai provato tutto allora indovino... Scherzo. Sentiti libero di postare nella [Community di Flarum](https://discuss.flarum.org/t/extensibility) o su [Discord](https://flarum.org/discord/) e qualcuno ti darà una mano.
