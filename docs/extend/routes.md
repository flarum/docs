# Routes and Content

A fundamental part of extending Flarum is adding routes — both to expose new resources in the JSON-API, and to add new pages to the frontend.

Routing happens on both the PHP backend and the JavaScript frontend.

## Backend Routes

On the backend, Flarum has three collections of routes:

* `forum` These routes are accessible under `yourforum.com/`. They include routes that show pages in the frontend (like `yourforum.com/d/123-title`) and other utility routes (like the reset password route).

* `admin` These routes are accessible under `yourforum.com/admin/`. By default, there is only one `admin` route on the backend; the rest of the admin routing happens on the frontend.

* `api` These routes are accessible under `yourforum.com/api/` and make up Flarum's JSON:API.

### Defining Routes

You can add routes to any of these collections using the `Routes` extender. Pass the name of the collection in the extender's constructor, then call its methods to add routes.

There are methods to register routes for any HTTP request method: `get`, `post`, `put`, `patch`, and `delete`. All of these methods accept three arguments:

* `$path` The route path using [FastRoute](https://github.com/nikic/FastRoute#defining-routes) syntax.
* `$name` A unique name for the route, used for generating URLs. To avoid conflicts with other extensions, you should use your vendor name as a namespace.
* `$handler` The name of the controller class that will handle the request. This will be resolved through the container.

```php
<?php

use Flarum\Extend;
use Acme\HelloWorld\HelloWorldController;

return [
    (new Extend\Routes('forum'))
        ->get('/hello-world', 'acme.hello-world', HelloWorldController::class)
];
```

:::info [Flarum CLI](https://github.com/flarum/cli)

You can use the CLI to automatically generate your routes:
```bash
$ flarum-cli make backend route
```

:::

### Controllers

In Flarum, **Controller** is just another name for a class that implements [RequestHandlerInterface](https://github.com/php-fig/http-server-handler/blob/master/src/RequestHandlerInterface.php). Put simply, a controller must implement a `handle` method which receives a [Request](https://github.com/php-fig/http-message/blob/master/src/ServerRequestInterface.php) and must return a [Response](https://github.com/php-fig/http-message/blob/master/src/ResponseInterface.php). Flarum includes [laminas-diactoros](https://github.com/laminas/laminas-diactoros) which contains `Response` implementations that you can return.

```php
<?php

namespace Acme\HelloWorld;

use Laminas\Diactoros\Response\HtmlResponse;
use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface;

class HelloWorldController implements RequestHandlerInterface
{
    public function handle(Request $request): Response
    {
        return new HtmlResponse('<h1>Hello, world!</h1>');
    }
}
```

Controllers are resolved from the [container](https://laravel.com/docs/12.x/container) so you can inject dependencies into their constructors.

:::tip What are Controllers?

The `handle` method of a Controller is the code that runs when someone visits your route (or sends data to it via a form submission). Generally speaking, Controller implementations follow the pattern:

1. Retrieve information (GET params, POST data, the current user, etc) from the Request object.
2. Do something with that information. For instance, if our controller handles a route for creating posts, we'll want to save a new post object to the database.
3. Return a response. Most routes will return an HTML webpage, or a JSON api response.

:::

### Streaming Responses

From Flarum 2.1, a controller for work that takes a while can send its progress as it goes, such as a step finished or a line of output, with `Flarum\Http\EventStream`. The body is newline-delimited JSON, one event per line. Each event has its `type`, whatever data you send with it, and `ms`, the milliseconds since the stream began:

```php
use Closure;
use Flarum\Http\EventStream;
use Flarum\Http\RequestUtil;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\RequestHandlerInterface;

class ImportController implements RequestHandlerInterface
{
    public function __construct(
        protected EventStream $events,
        protected Importer $importer
    ) {
    }

    public function handle(ServerRequestInterface $request): ResponseInterface
    {
        RequestUtil::getActor($request)->assertAdmin();

        return $this->events->response(function (Closure $send) {
            foreach ($this->importer->batches() as $batch) {
                $send('imported', ['count' => $this->importer->import($batch)]);
            }

            $send('done');
        });
    }
}
```

The callback runs as the response is sent, after the middleware has passed the request and the status has been sent. So a failure can't be an error response: send it as an event of your own, and end with an event saying the work is done, since a dropped connection looks just like a finished one. An exception the callback doesn't catch is reported like any other, and sent as `{"type": "error"}`.

The response asks proxies not to hold it back, and Flarum stops PHP from doing so, but a server can still be set up to. The admin dashboard warns when it is: see [Responses held back](../troubleshoot.md#responses-held-back).

In the browser, `app.request` gives the body only once it's complete. Read the stream with `flarum/common/utils/readEventStream` instead, which hands over each event as its line arrives. It's a chunk of its own, loaded the first time it's imported:

```js
const { default: readEventStream } = await import('flarum/common/utils/readEventStream');

await readEventStream(app.forum.attribute('apiUrl') + '/acme/import', { method: 'POST' }, (event) => {
  if (event.type === 'imported') this.count += event.count;
  m.redraw();
});
```

It takes the request's `method` and a `body`, sent as JSON, and sends the CSRF token. It resolves once the response has ended, and throws an `EventStreamRefusedError`, with the `status` and `errors`, when the server answers with an error before it starts streaming.

### Letting Other Sites Frame a Route

Forum and admin responses send `Content-Security-Policy: frame-ancestors 'self'`, or whatever the forum's [`headers.frameAncestors`](../config.md#framing-the-forum) setting says, so other sites can't show them in a frame. A route made to be framed on other sites sets its own value with the `FrameAncestors` extender, by frontend (`'forum'` or `'admin'`) and route name:

```php
use Flarum\Extend;

return [
    (new Extend\FrameAncestors('forum'))
        ->route('acme.widget', '*')                                 // any site may frame it
        ->route('acme.partner', "'self' https://partner.example")  // a CSP source list
        ->route('acme.feed', false),                                // no header: framed as before 2.1
];
```

The value replaces the forum's setting for that route, unless the forum has set it to `false`, which turns the header off everywhere. A route the admin picks as the forum's homepage passes its value on to `/`. To let any site frame a page, prefer `false` to `'*'`: `'*'` only allows `http:` and `https:` pages, and overrides an `X-Frame-Options` header the web server sends.

A controller that sets its own `X-Frame-Options`, or a `Content-Security-Policy` with a `frame-ancestors` directive, keeps it: core doesn't add its own.

The value applies to the page the route serves when it is loaded. If that page runs the forum app, links that the app follows inside the frame show other screens without loading them from the server, so those screens are framed under this route's value. Open such links in a new tab, as the Embed extension does, or serve a page that doesn't link into the rest of the forum.

### Route Parameters

Sometimes you will need to capture segments of the URI within your route. You may do so by defining route parameters using the [FastRoute](https://github.com/nikic/FastRoute#defining-routes) syntax:

```php
    (new Extend\Routes('forum'))
        ->get('/user/{id}', 'acme.user', UserController::class)
```

The values of these parameters will be merged with the request's query params, which you can access in your controller by calling `$request->getQueryParams()`:

```php
use Illuminate\Support\Arr;

$id = Arr::get($request->getQueryParams(), 'id');
```

### Generating URLs

You can generate URLs to any of the defined routes using the `Flarum\Http\UrlGenerator` class. Inject an instance of this into your controller or view, and call the `to` method to select a route collection. Then, you can generate a URL to a route using the name you gave it when it was defined. You can pass an array of parameters as the second argument. Parameters will fill in matching URI segments, otherwise they will be appended as query params.

```php
$url = $this->url->to('forum')->route('acme.user', ['id' => 123, 'foo' => 'bar']);
// http://yourforum.com/user/123?foo=bar
```

### Views

You can inject Laravel's [View](https://laravel.com/docs/12.x/views) factory into your controller. This will allow you to render a [Blade template](https://laravel.com/docs/12.x/blade) into your controller's response.

First, you will need to tell the view factory where it can find your extension's view files by adding a `View` extender to `extend.php`:

```php
use Flarum\Extend;
use Illuminate\Contracts\View\Factory;

return [
    (new Extend\View)
        ->namespace('acme.hello-world', __DIR__.'/views');
];
```

Then, inject the factory into your controller and render your view into an `HtmlResponse`:

```php
class HelloWorldController implements RequestHandlerInterface
{
    protected $view;
    
    public function __construct(Factory $view)
    {
        $this->view = $view;
    }
    
    public function handle(Request $request): Response
    {
        $view = $this->view->make('acme.hello-world::greeting');
        
        return new HtmlResponse($view->render());
    }
}
```

## Frontend Routes

Adding routes to the frontend actually requires you to register them on _both_ the frontend and the backend. This is because when your route is visited, the backend needs to know to serve up the frontend, and the frontend needs to know what to display on the page.

On the backend, instead of adding your frontend route via the `Routes` extender, you should use the `Frontend` extender's `route` method. This always assumes `GET` as the method, and accepts a route path and name as the first two arguments:

```php
    (new Extend\Frontend('forum'))
        ->route('/users', 'acme.users')
```

Now when `yourforum.com/users` is visited, the forum frontend will be displayed. However, since the frontend doesn't yet know about the `users` route, the discussion list will still be rendered.

Flarum builds on [Mithril's routing system](https://mithril.js.org/index.html#routing), adding route names and an abstract class for pages (`common/components/Page`).

To register the route on the frontend, there is a `Routes` extender which works much like the backend one. Instead of a controller, however, you pass a component instance as the third argument:

```jsx
import Extend from 'flarum/common/extenders';
import FoobarPage from './components/FoobarPage';

export default [
  new Extend.Routes()
    .add('acme.foobar', '/foobar', FoobarPage),
];
```

:::info

Remember to export the `extend` module from your entry `index.js` file:

```js
export { default as extend } from './extend';
```

:::

Now when `yourforum.com/users` is visited, the forum frontend will be loaded and the `UsersPage` component will be rendered in the content area. For more information on frontend pages, please see [that documentation section](frontend-pages.md).

Advanced use cases might also be interested in using [route resolvers](frontend-pages.md#route-resolvers-advanced).

### Route Parameters

Frontend routes also allow you to capture segments of the URI:

```jsx
  new Extend.Routes()
    .add('acme.user', '/user/:id', UsersPage)
```

Route parameters will be passed into the `attrs` of the route's component. They will also be available through [`m.route.param`](https://mithril.js.org/route.html#mrouteparam)

### Route Resolvers

Optionally, the `Routes` extender also allows passing a custom resolver class as the fourth argument when adding routes.

```jsx
import Extend from 'flarum/common/extenders';
import FoobarUserPage from './components/FoobarUserPage';
import UserPageResolver from 'flarum/forum/resolvers/UserPageResolver';

export default [
  new Extend.Routes()
    .add('user.foobar', '/u/:username/foobar', FoobarUserPage, UserPageResolver),
];

```
Custom route resolvers let you control how Mithril identifies and keys route instances — for example, treating `/d/5-wrong-slug` and `/d/5-correct-slug` as the same page to prevent unnecessary remounts — and hook into the render lifecycle to perform side effects like auto-correcting URLs or triggering scroll-to-post behavior.

Extensions that add user profile routes should use the `UserPageResolver` to ensure consistent slug canonicalization across the multiple profile routes.

### Generating URLs

To generate a URL to a route on the frontend, use the `app.route` method. This accepts two arguments: the route name, and a hash of parameters. Parameters will fill in matching URI segments, otherwise they will be appended as query params.

```js
const url = app.route('acme.user', { id: 123, foo: 'bar' });
// http://yourforum.com/users/123?foo=bar
```

The extender also allows you to define a route helper method:

```js
  new Extend.Routes()
   .add('acme.user', '/user/:id', <UsersPage />)
   .helper('acmeUser', (user) => app.route('acme.user', { id: user.id() }))
```

This allows you to generate URLs to the route using the `acmeUser` helper method:

```js
const url = app.route.acmeUser(user);
// http://yourforum.com/users/123
```

### Linking to Other Pages

A forum wouldn't be very useful if it only had one page.
While you could, of course, implement links to other parts of your forum with HTML anchor tags and hardcoded links, this can be difficult to maintain, and defeats the purpose of Flarum being a [Single Page Application](https://en.wikipedia.org/wiki/Single-page_application) in the first place.

Flarum uses Mithril's routing API to provide a `Link` component that neatly wraps links to other internal pages. Its use is fairly simple:

```jsx
import Link from 'flarum/common/components/Link';

// Link can be used just like any other component:
<Link href="/route/known/to/mithril">Hello World!</Link>

// You'll frequently use Link with generated routes:
<Link href={app.route('settings')}>Hello World!</Link>

// Link can even generate external links with the external attr:
<Link external={true} href="https://google.com">Hello World!</Link>

// The above example with external = true is equivalent to:
<a href="https://google.com">Hello World!</a>
// but is provided for flexibility: sometimes you might have links
// that are conditionally internal or external.
```

#### Is a link a forum page?

Links you don't build yourself, such as ones an admin types into a setting, may point at a forum page or at something the frontend can't render: a file under `/assets`, the API, the admin panel, or a route that exists only on the server. `isForumRoute()` tells them apart, so you can route the first kind through Mithril and leave the rest to the browser:

```js
import isForumRoute from 'flarum/forum/utils/isForumRoute';

isForumRoute('/d/123-hello'); // true
isForumRoute('/assets/files/manual.pdf'); // false
```

It takes a path on the forum's own origin, base path included (a `URL`'s `pathname`), and ignores any query string or fragment. The forum's own base path is used unless you pass another as the second argument. Routes are read from `app.routes`, so extensions' routes count too: call it after the forum has booted. The default route's own address, such as `/all`, counts as the home page. Core's own handling of links in posts uses the same check.

## Content

Whenever you visit a frontend route, the backend constructs a HTML document with the scaffolding necessary to boot up the frontend JavaScript application. You can easily modify this document to perform tasks like:

* Changing the `<title>` of the page
* Adding external JavaScript and CSS resources
* Adding SEO content and `<meta>` tags
* Adding data to the JavaScript payload (eg. to preload resources which are going to be rendered on the page immediately, thereby preventing an unnecessary request to the API)

You can make blanket changes to the frontend using the `Frontend` extender's `content` method. This accepts a closure which receives two parameters: a `Flarum\Frontend\Document` object which represents the HTML document that will be displayed, and the `Request` object.

```php
use Flarum\Frontend\Document;
use Psr\Http\Message\ServerRequestInterface as Request;

return [
    (new Extend\Frontend('forum'))
        ->content(function (Document $document, Request $request) {
            $document->head[] = '<script>alert("Hello, world!")</script>';
        })
];
```

You can also add content onto your frontend route registrations:

```php
return [
    (new Extend\Frontend('forum'))
        ->route('/users', 'acme.users', function (Document $document, Request $request) {
            $document->title = 'Users';
        })
];
```
