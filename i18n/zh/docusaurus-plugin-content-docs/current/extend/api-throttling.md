# API 调节器

Flarum comes with a builtin `Flarum\Api\Middleware\ThrottleApi` [middleware](middleware.md) for throttling requests to the API.
这将运行在每一个 API 路由上，扩展可以将自己的自定义逻辑添加到节流请求中。

:::caution Forum Routes

Some forum routes (login, register, forgot password, etc) work by calling an API route under the surface. The <code>ThrottleApi</code> middleware does not currently run for these requests, but that is planned for the future.
The `ThrottleApi` middleware does not currently run for these requests, but that is planned for the future.

:::

## 自定义限流处理器

自定义限流处理器格式非常简单：您需要的只是一个关闭或可调用的类，将当前请求作为一个参数， 并返回一个：

- `false`: This explicitly bypasses throttling for this request, overriding all other throttlers
- `true`: This marks the request as to be throttled.
- `null`: This means that this throttler doesn't apply.
Any other outputs will be ignored, with the same effect as `null`.

Throttlers will be run on EVERY request, and are responsible for figuring out whether or not they apply. For example, consider Flarum's post throttler: 例如, 请查看 Flarum 的 post 限流器：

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

Throttlers can be added or removed via the `ThrottleApi` middleware in `extend.php`. For example:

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
