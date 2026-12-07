# Read-only Mode

From Flarum 2.1, an admin can put the forum in [read-only mode](../admin.md#read-only-mode): everyone can still browse, but nothing can be posted or changed. Your extension is covered without doing anything:

- Every request to the `forum`, `api` and `admin` frontends that isn't `GET`, `HEAD` or `OPTIONS` is refused with a `503` error of type `read_only_mode`, whichever extension's route it is. The frontend shows a message saying the forum is read only.
- Every `can…` attribute the API sends is `false`, so the frontend hides the buttons that depend on them. Attributes whose verb is `View`, `Search`, `See` or `Use`, such as `canViewFlags` or `canUseDeck`, are about reading, and keep their value. Abilities themselves are unchanged: `$actor->can()` answers as usual, so visibility and queued jobs work as before.
- Scheduled tasks don't run.

Admins are read-only too, unless the admin lets them make changes. To check whether read-only mode applies to an actor, use `Flarum\Foundation\ReadOnlyMode`:

```php
use Flarum\Foundation\ReadOnlyMode;

$readOnly = resolve(ReadOnlyMode::class);

$readOnly->active();            // whether the forum is in read-only mode
$readOnly->appliesTo($actor);   // whether it applies to this actor
```

Your extension only needs to act when something should still work, or when it changes something without a request that read-only mode can see.

## Exceptions

The `ReadOnlyMode` extender declares exceptions:

```php
use Flarum\Extend;
use Flarum\User\User;
use Psr\Http\Message\ServerRequestInterface;

return [
    (new Extend\ReadOnlyMode())
        // A route that reads, but over POST.
        ->allowRoute('forum', 'acme.search')
        // A route that only changes the actor's own state, under a condition.
        ->allowRoute('api', 'acme.mute', fn (ServerRequestInterface $request, User $actor) => ! $actor->isGuest())
        // A JSON:API update that changes nothing but these attributes.
        ->allowUpdate('acme-bookmarks.update', ['lastReadAt'])
        // A `can…` attribute that is about reading.
        ->keepAttribute('canBrowseArchive')
        // A command scheduled with Extend\Console, that keeps running.
        ->runScheduledCommand(Console\RefreshFeedsCommand::class),
];
```

A route you let through must change nothing but what logging in or out does, or the actor's own state, such as a read marker or a preference. Core lets through logging in and out, revoking sessions and tokens, marking discussions and notifications as read, and a member's own preferences. Conditions for the same route add up: if any of them lets a request through, it goes through, so declaring one never takes away core's.

## What you need to handle yourself

- **Writes on `GET`.** Read-only mode trusts `GET` requests not to change anything. A `GET` route that writes (a callback that creates an account, for example) should check `ReadOnlyMode::active()` itself.
- **Writes outside a request.** Commands dispatched straight to the command bus, console commands and queued jobs aren't requests, so read-only mode doesn't see them. Check `ReadOnlyMode::appliesTo()` where an actor's action reaches them without a request, as the MCP extension does for the commands its tools dispatch.
- **Write controls that don't use a `can…` attribute.** A button shown whenever something exists, rather than when a `can…` attribute is `true`, stays visible and fails with the read-only message when used. Hide it with `app.data.maintenanceMode === 'read_only' && !app.data.readOnlyExempt`.
