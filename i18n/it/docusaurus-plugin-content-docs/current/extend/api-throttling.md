# Limitazione delle API

Flarum viene fornito con `Flarum\Api\Middleware\ThrottleApi` [middleware](middleware.md) per limitare le richieste alle API.
Questo viene eseguito su ogni percorso API e le estensioni possono aggiungere la propria logica personalizzata per limitarne le richieste.

:::caution Percorsi del forum

Alcuni percorsi del forum (login, registrazione, password dimenticata, etc) funzionano richiamando un API.
`ThrottleApi` di middleware attualmente non viene eseguito per queste richieste, ma è in previsione per il futuro.

:::

## Throttlers personalizzati

Il formato per un limitatore personalizzato è estremamente semplice: tutto ciò di cui hai bisogno è una classe di chiusura o invocabile che prenda la richiesta corrente come argomento e ne restituisca uno di:

- `false`: Questo ignora esplicitamente la limitazione per questa richiesta, ignorando tutti gli altri limitatori
- `true`: Questo contrassegna la richiesta come da limitare.
- `null`: Significa che la limitazione non viene applicata.
Qualsiasi altra uscita verrà ignorata, con lo stesso effetto di `null`.

Le limitazioni si applicano a OGNI richiesta. Ad esempio, considera le limitazioni ai post di Flarum:

```php
use DateTime;
use Flarum\Http\RequestUtil;
use Flarum\Post\Post;

function ($request) {
    if (! in_array($request->getAttribute('routeName'), ['discussions.create', 'posts.create'])) {
        return;
    }

    $actor = RequestUtil::getActor($request);

    if ($actor->can('postWithoutThrottle')) {
        return false;
    }

    if (Post::where('user_id', $actor->id)->where('created_at', '>=', new DateTime('-10 seconds'))->exists()) {
        return true;
    }
};
```

Le limitazioni possono essere aggiunte o rimosse tramite `ThrottleApi` in `extend.php`. Per esempio:

```php
<?php

use Flarum\Extend;

return [
    // Other extenders
    (new Extend\ThrottleApi())
        ->set('throttleAll', function () {
          return false;
        })
        ->remove('bypassThrottlingAttribute'),
    // Other extenders
];
```

## Limiting Password Confirmations

If your extension asks signed-in users for their current password before a sensitive action, check it with `Flarum\User\PasswordConfirmation` (from Flarum 2.1.2) instead of `$user->checkPassword()`, which has no limit. Inject it and pass the password as it came in the request:

```php
use Flarum\Api\Context;
use Flarum\Api\Endpoint;
use Flarum\Foundation\ValidationException;
use Flarum\User\PasswordConfirmation;
use Illuminate\Support\Arr;

public function __construct(
    protected PasswordConfirmation $passwordConfirmation
) {
}

public function endpoints(): array
{
    return [
        Endpoint\Create::make()
            ->authenticated()
            ->before(function (Context $context): void {
                $password = Arr::get($context->body(), 'meta.password');

                if (! $this->passwordConfirmation->check($context->getActor(), $password)) {
                    throw new ValidationException(['password' => 'Incorrect password']);
                }
            }),
    ];
}
```

`check()` returns whether the password is right. After 5 wrong passwords in 5 minutes it throws a `FloodingException`, even for the right one, until the 5 minutes are over. The API answers that with a `429` error, so let it through, and tell the user to wait a few minutes in your form's error handler.

- The count is per user and shared by everything that uses the class, including changing the email address. A right password clears it.
- It is separate from the limit on logging in, so users who reach it can still log in.
- It works wherever you call it, not only on API routes. Requests made with an API key are limited too.
