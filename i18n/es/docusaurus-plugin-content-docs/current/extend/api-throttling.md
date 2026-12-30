# Aceleración de la API

Flarum viene con un `Flarum\Api\Middleware\ThrottleApi` [middleware](middleware.md) para acelerar las peticiones a la API.
Esto se ejecuta en cada ruta de la API, y las extensiones pueden añadir su propia lógica personalizada para acelerar las solicitudes.

:::caution Rutas del Foro

Algunas rutas del foro (inicio de sesión, registro, olvido de contraseña, etc) funcionan llamando a una ruta de la API bajo la superficie.
El middleware `ThrottleApi` no se ejecuta actualmente para estas peticiones, pero está previsto para el futuro.

:::

## Aceleradores personalizados

El formato de un acelerador personalizado es extremadamente simple: todo lo que necesitas es un cierre o clase invocable que tome la petición actual como argumento, y devuelva una de las siguientes opciones

- `false`: Esto evita explícitamente el aceleramiento para esta solicitud, anulando todos los demás aceleradores.
- `true`: Esto marca la solicitud como para ser acelerada.
- `null`: Esto significa que este acelerador no se aplica.
Cualquier otra salida será ignorada, con el mismo efecto que `null`.

Los aceleradores se ejecutarán en TODAS las peticiones, y son responsables de averiguar si se aplican o no. Por ejemplo, considere el acelerador de correos de Flarum:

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

Los aceleradores pueden ser añadidos o eliminados a través del middleware `ThrottleApi` en `extend.php`. Por ejemplo:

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
