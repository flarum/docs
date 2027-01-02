# Testing

Las pruebas automatizadas garantizan que tu extensión funcione como esperas, ayudan a evitar la introducción de nuevos errores o regresiones, y ahorran tiempo en las pruebas manuales.
Actualmente, Flarum proporciona herramientas para las pruebas unitarias y de integración automatizadas del backend, y planeamos lanzar soporte para las pruebas unitarias del frontend y las pruebas E2E en el futuro.

## Backend Tests

La librería `flarum/testing` es utilizada por el núcleo y algunas extensiones para realizar pruebas unitarias y de integración automatizadas.
Es esencialmente una colección de utilidades que permiten probar el núcleo y las extensiones de Flarum con PHPUnit.

### Configuración

:::tip [Desarrolladores explicando su flujo de trabajo para el desarrollo de extensiones](https://github.com/flarum/cli)

You can use the CLI to automatically add and update backend testing infrastructure to your code:

```bash
$ flarum-cli infra backendTesting
```

:::

```bash
composer require --dev flarum/testing:^2.0
```

Then, you will need to set up a file structure for tests, and add PHPUnit configuration:

```
tests
├── fixtures (put any files needed by your tests here (blade templates, images, etc))
├── integration
│   ├── setup.php (code below)
│   └── PUT INTEGRATION TESTS HERE (organizing into folder is generally a good idea)
├── unit
│   ├── PUT UNIT TESTS HERE
├── phpunit.integration.xml (code below)
└── phpunit.unit.xml (code below)
```

#### phpunit.integration.xml

This is just an example [phpunit config file](https://docs.phpunit.de/en/12.5/configuration.html) for integration tests. You can tweak this as needed, but keep `backupGlobals`, `backupStaticProperties`, and `processIsolation` unchanged.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="../vendor/phpunit/phpunit/phpunit.xsd"
    backupGlobals="false"
    backupStaticProperties="false"
    cacheDirectory=".phpunit.cache"
    displayDetailsOnTestsThatTriggerWarnings="true"
    colors="true"
    processIsolation="true"
    stopOnFailure="false">

    <testsuites>
        <testsuite name="Flarum Integration Tests">
            <directory suffix="Test.php">./integration</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

#### phpunit.unit.xml

This is just an example [phpunit config file](https://docs.phpunit.de/en/12.5/configuration.html) for unit tests. You can tweak this as needed.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="../vendor/phpunit/phpunit/phpunit.xsd"
    backupGlobals="false"
    backupStaticProperties="false"
    cacheDirectory=".phpunit.cache"
    colors="true"
    processIsolation="false"
    stopOnFailure="false">

    <testsuites>
        <testsuite name="Flarum Unit Tests">
            <directory suffix="Test.php">./unit</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

:::note

As of Flarum 2.x, `flarum/testing` requires PHPUnit 12. Example configs above reflect PHPUnit 12's schema — the legacy `convertErrorsToExceptions`, `convertNoticesToExceptions`, `convertWarningsToExceptions`, and `backupStaticAttributes` attributes were removed in PHPUnit 10, and the `<listeners>` element was removed in PHPUnit 10. If you're migrating an extension from Flarum 1.x, replace any `@test` / `@dataProvider` docblock annotations with the PHP 8 attribute equivalents (`#[Test]`, `#[DataProvider]`) — docblock annotations no longer register tests. See the [PHPUnit annotations guide](https://docs.phpunit.de/en/12.5/annotations.html) for the full list.

:::

#### setup.php

This script will be run to set up a testing database / file structure.

```php
<?php

use Flarum\Testing\integration\Setup\SetupScript;

require __DIR__.'/../../vendor/autoload.php';

$setup = new SetupScript();

$setup->run();
```

#### composer.json Modificaciones

We will also want to add scripts to our `composer.json`, so that we can run our test suite via `composer test`. Add some variant of the following to your `composer.json`:

```json
"scripts": {
    "test": [
        "@test:unit",
        "@test:integration"
    ],
    "test:unit": "phpunit -c tests/phpunit.unit.xml",
    "test:unit:filter": "phpunit -c tests/phpunit.unit.xml --filter",
    "test:integration": "phpunit -c tests/phpunit.integration.xml",
    "test:integration:filter": "phpunit -c tests/phpunit.integration.xml --filter",
    "test:setup": "@php tests/integration/setup.php"
},
"scripts-descriptions": {
    "test": "Runs all tests.",
    "test:unit": "Runs all unit tests.",
    "test:unit:filter": "Runs unit tests whose name matches: composer test:unit:filter -- ClassName",
    "test:integration": "Runs all integration tests.",
    "test:integration:filter": "Runs integration tests whose name matches: composer test:integration:filter -- ClassName",
    "test:setup": "Sets up a database for use with integration tests. Execute this only once."
}
```

The `:filter` scripts run only the tests whose name matches, which is quicker than the whole suite while you work on one change. Composer passes anything after `--` on to PHPUnit, so you can give a test class, a test method, or several separated by `|`:

```bash
composer test:integration:filter -- ShowTest
composer test:integration:filter -- 'ShowTest|ListTest'
composer test:unit:filter -- can_parse_the_value
```

Run the whole suite once before you open a pull request. Extensions created with the [Flarum CLI](cli.md) get these scripts automatically.

#### Flujo de trabajo de pruebas en Github

To run tests on every commit and pull request, check out the [GitHub Actions](github-actions.md) page.

---

Now that we have everything in place, we need to set up our testing site for integration tests. For this, we will need a MySQL or MariaDb instance, and a place to store testing files.

Testing database information is configured via the `DB_HOST` (defaults to `localhost`), `DB_PORT` (defaults to `3306`), `DB_DATABASE` (defaults to `flarum_test`), `DB_USERNAME` (defaults to `root`), `DB_PASSWORD` (defaults to `root`), and `DB_PREFIX` (defaults to `''`) environmental variables. The testing tmp directory path is configured via the `FLARUM_TEST_TMP_DIR_LOCAL` or `FLARUM_TEST_TMP_DIR` environmental variables, with the former taking precedence over the latter. If neither are provided, a `tmp` directory will be created in the `vendor` folder of your extension's local install.

Now that we've provided the needed information, all we need to do is run `composer test:setup` in our extension's root directory, and we have our testing environment ready to go!

Since [(almost)](https://github.com/flarum/framework/blob/4ecd9a9b2ff0e9ba42bb158f3f83bb3ddfc10853/framework/core/tests/integration/api/discussions/ListWithFulltextSearchTest.php#L29-L45) all database operations in integration tests are run in transactions, developers working on multiple extensions will generally find it more convenient to use one shared database and tmp directory for testing all their extensions. To do this, set the database config and `FLARUM_TEST_TMP_DIR` environmental variables in your `.bashrc` or `.bash_profile` to the path you want to use, and run the setup script for any one extension (you'll still want to include the setup file in every repo for CI testing via GitHub Actions). You should then be good to go for any Flarum extension (or core).

### Uso de las pruebas de integración

Flarum's integration test utils are contained in the `Flarum\Testing\integration\TestCase` class. It:

- Inicia (y hace disponible) una instancia de la aplicación Flarum.
- Permite prepoblar la base de datos, habilitar extensiones y añadir extensores.
- Ejecuta todos los cambios de la base de datos en las transacciones, por lo que su base de datos de prueba conserva el estado predeterminado después de la instalación.
- Permite enviar solicitudes a través de la pila de middleware para probar los puntos finales HTTP.

Your testcase classes should extend this class.

#### Configuración de casos de prueba

There are several important utilities available for your test cases:

- The `setting($key, $value)` method allows you to override settings before the app has booted. This is useful if your boot process has logic depending on settings (e.g. which driver to use for some system).
- Similarly, the `config($key, $value)` method allows you to override config.php values before the app has booted. You can use dot-delimited keys to set deep-nested values in the config array.
- El método `extension()` tomará los IDs de Flarum de las extensiones a habilitar como argumentos. Su extensión siempre debe llamar a esto con el ID de su extensión al comienzo de los casos de prueba, a menos que el objetivo del caso de prueba en cuestión sea confirmar algún comportamiento presente sin su extensión, y compararlo con el comportamiento cuando su extensión está habilitada. If your extension is dependent on other extensions, make sure they are included in the composer.json `require` field (or `require-dev` for [optional dependencies](extending-extensions.md)), and also list their Flarum extension IDs when calling `extension()`. From Flarum 2.1, the order doesn't matter: the extensions are booted and enabled in dependency order, as on a real forum.
- El método `extend()` toma instancias de extensores como argumentos, y es útil para probar extensores introducidos por su extensión para que otras extensiones los usen.
- El método `prepareDatabase()` le permite pre-poblar su base de datos. Esto podría incluir la adición de usuarios, discusiones, mensajes, configuración de permisos, etc. Its argument is an associative array that maps table names to arrays of [record arrays](https://laravel.com/docs/12.x/queries#insert-statements).

If your test case needs users beyond the default admin user, you can use the `$this->normalUser()` method of the `Flarum\Testing\integration\RetrievesAuthorizedUsers` trait.

:::warning

The `TestCase` class will boot a Flarum instance the first time its `app()` method is called. Any uses of `prepareDatabase`, `extend`, or `extension` after this happens will have no effect. Make sure you have done all the setup you need in your test case before calling `app()`, or `database()`, `server()`, or `send()`, which call `app()` implicitly. If you need to make database modifications after the app has booted, you can use the regular Eloquent save method, or the `Illuminate\Database\ConnectionInterface` instance obtained via calling the `database()` method.

:::

Of course, since this is all based on PHPUnit, you can use the `setUp()` methods of your test classes for common setup tasks.

Por ejemplo:

```php
<?php

/*
 * This file is part of Flarum.
 *
 * For detailed copyright and license information, please view the
 * LICENSE file that was distributed with this source code.
 */

namespace CoolExtension\Tests\integration;

use Flarum\Testing\integration\RetrievesAuthorizedUsers;
use Flarum\Testing\integration\TestCase;
use PHPUnit\Framework\Attributes\Test;

class SomeTest extends TestCase
{
    use RetrievesAuthorizedUsers;

    public function setUp(): void
    {
        parent::setUp();

        $this->setting('my.custom.setting', true);

        // Let's assume our extension depends on tags.
        // Note that tags will need to be in your extension's composer.json's `require-dev`.
        // Also, make sure you include the ID of the extension currently being tested, unless you're
        // testing the baseline without your extension.
        $this->extension('flarum-tags', 'my-cool-extension');

        // Note that this input isn't validated: make sure you're populating with valid, representative data.
        $this->prepareDatabase([
            'users' => [
                $this->normalUser() // Available for convenience.
            ],
            'discussions' => [
                ['id' => 1, 'title' => 'some title', 'created_at' => Carbon::now(), 'last_posted_at' => Carbon::now(), 'user_id' => 1, 'first_post_id' => 1, 'comment_count' => 1]
            ],
            'posts' => [
                ['id' => 1, 'number' => 1, 'discussion_id' => 1, 'created_at' => Carbon::now(), 'user_id' => 1, 'type' => 'comment', 'content' => '<t><p>something</p></t>']
            ]
        ]);

        // Most test cases won't need to test extenders, but if you want to, you can.
        $this->extend((new CoolExtensionExtender)->doSomething('hello world'));
    }

    #[Test]
    public function some_phpunit_test_case()
    {
        // ...
    }

    // ...
}
```

#### Model Factories

When preparing database data for tests, you can also use the [model factories to fill default data](https://laravel.com/docs/12.x/database-testing#model-factories). By using the model class as table key instead of the table name. When doing so, other model values will be generated by the factory of the model.

```php
<?php

namespace CoolExtension\Tests\integration;

use Flarum\Testing\integration\RetrievesAuthorizedUsers;
use Flarum\Testing\integration\TestCase;
use Flarum\User\User;
use Flarum\Discussion\Discussion;
use Flarum\Post\Post;

class SomeTest extends TestCase
{
    use RetrievesAuthorizedUsers;

    public function setUp(): void
    {
        parent::setUp();

        $this->prepareDatabase([
            User::class => [
                $this->normalUser(),
            ],
            Discussion::class => [
                // For example, created_at will be filled by the model factory.
                ['id' => 1, 'title' => 'some title', 'last_posted_at' => Carbon::now(), 'user_id' => 1, 'first_post_id' => 1]
            ],
            Post::class => [
                ['id' => 1, 'number' => 1, 'discussion_id' => 1, 'user_id' => 1, 'type' => 'comment']
            ],
        ]);
    }
}
```

You can also manually use the factory, but you must do so after the app has booted, by calling `$this->app()` or after a request has been sent.

```php
<?php

namespace CoolExtension\Tests\integration;

use Flarum\Testing\integration\RetrievesAuthorizedUsers;
use Flarum\Testing\integration\TestCase;
use Flarum\User\User;
use PHPUnit\Framework\Attributes\Test;

class SomeTest extends TestCase
{
    use RetrievesAuthorizedUsers;

    #[Test]
    public function some_phpunit_test_case()
    {
        $this->app();
        
        $user = User::factory()->create();
    }
}
```

To make a factory for your own model, simply use the `Illuminate\Database\Eloquent\Factories\HasFactory` trait and create a class in the same namespace as your model called `ModelFactory`. This class should extend `Illuminate\Database\Eloquent\Factories\Factory` and define a `definition` method that returns an array of attributes to be used when creating a model.

```php
<?php

namespace Flarum\User;

use Illuminate\Database\Eloquent\Factories\Factory;

class UserFactory extends Factory
{
    public function definition(): array
    {
        return [
            'username' => $this->faker->userName,
            'email' => $this->faker->safeEmail,
            'is_email_confirmed' => 1,
            'password' => $this->faker->password,
            'avatar_url' => $this->faker->imageUrl,
            'preferences' => [],
            'joined_at' => null,
            'last_seen_at' => null,
            'marked_all_as_read_at' => null,
            'read_notifications_at' => null,
            'discussion_count' => 0,
            'comment_count' => 0,
        ];
    }
}
```

#### Envío de solicitudes

A common application of automated testing is pinging various HTTP endpoints with various data, authenticated as different users.
You can use this to ensure that:

- Los usuarios no pueden acceder a contenidos a los que no están autorizados a acceder.
- Las operaciones de creación/edición/borrado basadas en permisos funcionan como se espera.
- El tipo y el esquema de los datos devueltos son correctos.
- Se aplica algún efecto secundario deseado al hacer ping a una API.
- Las operaciones básicas de la API que necesita tu extensión no dan errores y no se rompen cuando haces cambios.

`TestCase` provides several utilities:

- El método `request()` construye un objeto de implementación `Psr\Http\Message\ServerRequestInterface` a partir de una ruta, un método, y algunas opciones, que pueden utilizarse para la autenticación, adjuntar cookies, o configurar el cuerpo de la petición JSON. Consulta el [method docblock](https://github.com/flarum/testing/blob/main/src/integration/TestCase.php) para obtener más información sobre las opciones disponibles.
- Una vez que hayas creado una instancia de petición, puedes enviarla (y obtener un objeto de respuesta de vuelta) a través del método `send()`.

Por ejemplo:

```php
<?php

/*
 * This file is part of Flarum.
 *
 * For detailed copyright and license information, please view the
 * LICENSE file that was distributed with this source code.
 */

namespace CoolExtension\Tests\integration;

use Flarum\Testing\integration\TestCase;
use PHPUnit\Framework\Attributes\Test;

class SomeTest extends TestCase
{
    #[Test]
    public function can_search_users()
    {
        $response = $this->send(
          $this->request('GET', '/api/users', ['authenticatedAs' => 1])
               ->withQueryParams(['filter' => ['q' => 'john group:1'], 'sort' => 'username'])
        );

        $this->assertEquals(200, $response->getStatusCode());
    }

    #[Test]
    public function can_create_user()
    {
        $response = $this->send(
          $this->request(
                'POST',
                '/api/users',
                [
                    'authenticatedAs' => 1,
                    'json' => [
                        'data' => [
                            'attributes' => [
                                'username' => 'test',
                                'password' => 'too-obscure',
                                'email' => 'test@machine.local'
                            ]
                        ]
                    ]
                ]
            )
        );

        $this->assertEquals(200, $response->getStatusCode());
    }

    // ...
}
```

:::caution

If you want to send query parameters in a GET request, you can't include them in the path; you'll need to add them afterwards with the `withQueryParams` method.

:::

:::caution

This is an extreme edge case, but note that MySQL does not update the fulltext index in transactions, so the standard approach won't work if you're trying to test a modified fulltext query. See [core's approach](https://github.com/flarum/framework/blob/main/framework/core/tests/integration/extenders/SimpleFlarumSearchTest.php) for an example of a workaround.

:::

#### N+1 Query Detection

Requests sent with `send()` are checked for repeated queries. An N+1 — a single query shape executed once per record — **fails the test**; a query that merely repeats itself for the same few values raises a warning instead.

A failure looks like this:

```
GET /api/posts ran one query per record — an N+1.

  10x (10 distinct bindings): select * from `warnings` where `warnings`.`post_id` = ?
```

Ten executions, ten different post ids: the work grows with the data. Twenty posts on the page would mean twenty queries, and a busy forum thousands. Load the data for the whole page instead — [eager loading](api.md#eager-loading), a batched relationship, or one grouped query.

A warning looks like this:

```
POST /api/posts repeated queries for the same few values — consider memoising.

  5x (2 distinct bindings): select * from `users` where `users`.`id` = ? limit 1
```

Five executions but only two distinct users: wasteful, but bounded — it stays five queries whether the forum has two users or two million. Worth tidying when you're in the area; it won't fail your build.

Warning details are printed when your `phpunit.integration.xml` sets `displayDetailsOnTestsThatTriggerWarnings="true"` (the example config above does). Without it PHPUnit still reports the count — `OK, but there were issues! … Warnings: 11` — but not what they were.

In CI, findings also appear as annotations on the pull request and in a table in the run summary, so they don't have to be dug out of the log. Flarum's [reusable backend workflow](github-actions.md) does this by pointing `FLARUM_REPEATED_QUERY_LOG` at a file the job reads afterwards; set that variable yourself if you run tests through your own workflow.

If a repetition is genuinely necessary, exempt that one query shape rather than switching the check off, so the rest of the request stays covered:

```php
class MyTest extends TestCase
{
    protected function allowedRepeatedQueries(): array
    {
        return [
            // The lifecycle test deliberately re-reads the token each request.
            'from `access_tokens`',
        ];
    }
}
```

Each entry is matched as a substring of the normalised SQL (literals and `IN` lists replaced), so `'from `access_tokens`'` covers every query against that table.

Two blunter switches exist for when that isn't enough — a whole test case:

```php
protected function detectsRepeatedQueries(): bool
{
    return false;
}
```

and a whole run, `FLARUM_DETECT_REPEATED_QUERIES=0 composer test:integration`, which is mostly useful when bisecting an unrelated failure. The repetition threshold can be raised with `FLARUM_REPEATED_QUERY_THRESHOLD` or by overriding `repeatedQueryThreshold()`.

Batched queries never trigger the check: an `IN (…)` list is recognised as one shape regardless of how many ids it carries, which is exactly what eager loading produces.

#### Pruebas de consola

If you want to test custom console commands, you can extend `Flarum\Testing\integration\ConsoleTestCase` (which itself extends the regular `Flarum\Testing\integration\TestCase`). It provides 2 useful methods:

- `$this->console()` devuelve una instancia de `Symfony\Component\Console\Application`.
- `$this->runCommand()` toma un array que será envuelto en `Symfony\Component\ConsoleInput\ArrayInput`, y lo ejecuta. Para más información, consulte el [bloque de documentos de código Symfony](https://github.com/symfony/console/blob/5.x/Input/ArrayInput.php#L22).

Por ejemplo:

```php
<?php

/*
 * This file is part of Flarum.
 *
 * For detailed copyright and license information, please view the
 * LICENSE file that was distributed with this source code.
 */

namespace CoolExtension\Tests\integration;

use Flarum\Testing\integration\ConsoleTestCase;
use PHPUnit\Framework\Attributes\Test;

class ConsoleTest extends ConsoleTestCase
{
    #[Test]
    public function command_works()
    {
        $input = [
            'command' => 'some:command',  // The command name, equivalent of `php flarum some:command`
            'foo' => 'bar',  // arguments
            '--lorem' => 'ipsum'  // options
        ];

        $this->assertEquals('Some Output.', $this->runCommand($input));
    }
}
```

### Sharing backend test helpers

Put reusable helpers in `src/Testing/` under your extension's normal PSR-4 namespace, for example `Acme\Reactions\Testing`. Keep concrete test cases in `tests/` and their namespace in `autoload-dev`.

With the usual `"Acme\\Reactions\\": "src/"` mapping in `autoload`, Composer can load `Acme\Reactions\Testing\InteractsWithReactions` when another extension installs your package. Dependencies' `autoload-dev` mappings are not loaded. Files under `tests/` may also be excluded from release archives.

Keep fixtures that a published helper reads alongside it, outside `tests/`, and resolve them relative to `__DIR__`. Check your release archive contains both the helper and its fixtures.

Keep PHPUnit and `flarum/testing` in your extension's `require-dev`. Consumers must add their own development requirements; Composer does not install a dependency's development requirements:

```bash
composer require --dev acme/reactions flarum/testing
```

If your extension optionally integrates with the provider, this development requirement is sufficient for testing that integration. Set its minimum version to the release that introduced the helper. A runtime dependency is only needed when your extension requires the provider to operate.

Publish helpers as supported PHP APIs: preserve their signatures within a major release, document setup and cleanup, and choose method names that compose with other testing traits. Call configuration helpers before booting the test application unless their documentation says otherwise. Restore any shared state your helper changes, including when a test fails.

Traits and fakes can refer to PHPUnit assertions without requiring PHPUnit in production. A base class that extends a testing class requires the consumer's development dependencies to be installed before it is loaded. Production code, service discovery and preload scripts must not load those testing base classes.

This layout uses Composer's existing autoloading and can be adopted by third-party extensions immediately; it does not require a Flarum 2.1 framework change. The bundled helpers listed below require the bundled package release that publishes them.

#### Bundled backend helpers

The bundled helper namespaces use `Flarum\<Package>\Testing`. Install the corresponding package and a compatible `flarum/testing` in `require-dev`.

| Package                    | Helpers                                                                      | Purpose                                                                                                                                                                                                      |
| -------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `flarum/ai`                | `InteractsWithAi`                                                            | [Configure test connections, features and permissions](ai.md#testing). Fake provider calls separately.                                                                       |
| `flarum/akismet`           | `FakeAkismetProvider`                                                        | Fake spam classification and key verification.                                                                                                                                               |
| `flarum/approval`          | `InteractsWithUnapprovedContent`                                             | Seed representative approved/unapproved content and provide authorization cases.                                                                                                             |
| `flarum/audit`             | `InteractsWithAuditLog`, `BuildsAuditRequests`, `TestCase`                   | [Audit assertions, setup and optional guest-auth request support](audit.md#testing).                                                                                                         |
| `flarum/gdpr`              | `InteractsWithGdpr`                                                          | [Construct a data type for an existing test user](gdpr.md#testing).                                                                                                                          |
| `flarum/mcp`               | `InteractsWithMcp`, `IssuesOAuthTokens`, `McpTestCase`, `Fixtures` namespace | [Exercise JSON-RPC requests, sessions, tools and OAuth authorization](mcp.md#testing). `McpTestCase` enables MCP and OAuth Provider; the token trait is composed separately. |
| `flarum/messages`          | `CapturesSentMail`                                                           | Capture sent mail with `captureSentMail()` and count recipients with `emailsTo()`.                                                                                                           |
| `flarum/oauth-provider`    | `InteractsWithOAuth`, `CollectingLogger`                                     | Exercise OAuth flows and collect log records.                                                                                                                                                |
| `flarum/extension-manager` | `EnglishTranslator`, `FakeHttp` in `Flarum\ExtensionManager\Testing`       | Translate test messages and fake extension-manager HTTP responses.                                                                                                                           |
| `flarum/tags`              | `RetrievesRepresentativeTags`                                                | Return representative tag seed rows with `tags()`.                                                                                                                                           |

MCP fault-injection fixtures are opt-in. Call `ThrowingTool::reset()` and `RecordingReporter::reset()` before configuring a test and again in teardown (including failure paths) to isolate their static state. Set `ThrowingTool::$throwFrom` after resetting it; inspect `RecordingReporter::$messages` before cleanup. These classes live in `Flarum\Mcp\Testing\Fixtures\Extend`.

Core's shared helpers live in `flarum/testing`, including `Flarum\Testing\CompiledColors` for compiling core LESS colour fixtures. Existing core, Flags and Tags model factories remain in their `Factory` namespaces.

### Using Unit Tests

Unit testing in Flarum uses [PHPUnit](https://phpunit.de/) and so unit testing in flarum is much like any other PHP application. You can find [general tutorials on testing](https://www.youtube.com/watch?v=9-X_b_fxmRM) if you're also new to php.

When writing unit tests in Flarum, here are some helpful tips.

#### Mocking Flarum Services

Unlike the running app, or even integration tests, there is no app/container/etc to inject service instances into our classes.  Now all the  useful settings, or helpers your extension use require a _mock_ . We want to limit mocking to just the key services, supporting only the minimum interactions needed to test the contract of our individual functions.

```php
public function setUp(): void
{
    parent::setUp();
    // example - if our setting needs settings, we can mock the settings repository
    $settingsRepo = m::mock(SettingsRepositoryInterface::class);
    // and then control specific return values for each setting key
    $settingsRepo->shouldReceive('get')->with('some-plugin-key')->andReturn('some-value-useful-for-testing');
    // construct your class under test, passing mocked services as needed
    $this->serializer = new YourClassUnderTest($settingsRepo);
}
```

Some aspects require more mocks. If you're validating authorization interactions for instance you might need to mock your users `User::class` and the request's method that provides them as well!

```php
$this->actor = m::mock(User::class);
$request = m::mock(Request::class)->makePartial();
$request->shouldReceive('getAttribute->getActor')->andReturn($this->actor);
$this->actor->shouldReceive('SOME PERMISSION')->andReturn(true/false);
```

NOTE: If you find your extension needs _lots and lots_ of mocks, or mocks that feel unrelated, it might be an opportunity to simplify your code, perhaps moving key logic into their own smaller functions (that dont require mocks).

## Frontend Tests

### Configuración

:::tip [Desarrolladores explicando su flujo de trabajo para el desarrollo de extensiones](https://github.com/flarum/cli)

You can use the CLI to automatically add and update frontend testing infrastructure to your code:

```bash
$ flarum-cli infra frontendTesting
```

:::

:::info Prerequisites

- **Node.js 22.22.2, 24.15 or 26**, or a later release of one of those. `@flarum/jest-config` 2.3 needs it, on your machine and in CI. The [reusable frontend workflow](github-actions.md#frontend) uses Node.js 26 unless you set `node_version`.
- **`@flarum/jest-config` 2.3.0 or newer.** If your extension already has tests written for an older version, see [Upgrading to `@flarum/jest-config` 2.3](#upgrading-to-flarumjest-config-23).
- **Flarum core installed via Composer**, so that its frontend source is present at `vendor/flarum/core/js`. The Jest config resolves core from there (or from the monorepo, if you are developing inside `flarum/framework`). If you have run `composer install` for your extension, this is already the case.

:::

First, you need to install the Jest config dev dependency:

```bash
$ yarn add --dev @flarum/jest-config@^2.3.0
```

`@flarum/jest-config` also carries the frontend dependencies core needs at test time (Mithril, dayjs, and so on), so this single install — run in your extension's `js` directory, as usual — provides everything. You do **not** need to install anything inside `vendor`.

:::caution `@types/node` and older TypeScript

The test toolchain pulls in `@types/node`. If your extension is on an older TypeScript (many extensions still ship TypeScript 4.x), the latest `@types/node` can use syntax your compiler doesn't understand, and `check-typings` will fail on files inside `node_modules/@types/node` — nothing to do with your own code.

If you hit this, pin `@types/node` to a major your TypeScript supports. For TypeScript 4.x, version 22 works well:

```json
{
  "devDependencies": {
    "@types/node": "^22.0.0"
  },
  "resolutions": {
    "@types/node": "^22.0.0"
  }
}
```

The `resolutions` entry (yarn) ensures the pin applies even when a dependency asks for a newer version. This isn't Flarum-specific — it's the usual way to keep `@types/node` in step with your TypeScript version.

:::

Then, add the following to your `package.json`:

```json
{
  "type": "module",
  "scripts": {
    ...,
    "test": "yarn node --experimental-vm-modules $(yarn bin jest)"
  }
}
```

Rename `webpack.config.js` to `webpack.config.cjs`. This is necessary because Jest doesn't support ESM yet.

Create a `jest.config.cjs` file in the root of your extension:

```js
module.exports = require('@flarum/jest-config')();
```

If you are using TypeScript, create tsconfig.test.json with the following content:

```json
{
  "extends": "./tsconfig.json",
  "include": ["tests/**/*"],
  "files": ["./node_modules/@flarum/jest-config/shims.d.ts"]
}
```

(The path to `shims.d.ts` is relative to `tsconfig.test.json`, which sits in your extension's `js` directory, so it points at your own `node_modules`.)

Then, you will need to set up a file structure for tests:

```
js
├── dist
├── src
├── tests
│   ├── unit
│   │   └── functionTest.test.js
│   ├── integration
│   │   └── componentTest.test.js
├── package.json
├── tsconfig.json
├── tsconfig.test.json
├── jest.config.cjs
└── webpack.config.cjs
```

#### Flujo de trabajo de pruebas en Github

To run tests on every commit and pull request, check out the [GitHub Actions](github-actions.md) page.

### Using Unit Tests

Like any other JS project, you can use Jest to write unit tests for your frontend code. Like any other JS project, you can use Jest to write unit tests for your frontend code.

Import your extension's own code with a relative path, and anything from core with the `flarum/...` alias — the same alias you use in your extension's source. The Jest config maps it to whichever copy of core is installed (vendored, or the monorepo). Unit tests suit pure functions that don't touch the running app; here's an example against core's `classList` helper:

```ts
import classList from 'flarum/common/utils/classList';

test('joins truthy class names', () => {
  expect(classList('a', 'b')).toBe('a b');
});

test('drops falsy values', () => {
  expect(classList('a', false, undefined, 'b')).toBe('a b');
});

test('supports conditional objects', () => {
  expect(classList({ a: true, b: false, c: true })).toBe('a c');
});
```

If the code under test reaches for the global `app` (for example, anything that calls `app.translator.trans(...)`), it needs the app bootstrapped first — see [Bootstrapping the flarum app](#bootstrapping-the-flarum-app) below.

### Uso de las pruebas de integración

Integration tests are used to test the components of your frontend code and the interaction between different components. For example, you might test that a page component renders the correct content based on certain parameters.

Component tests need the app bootstrapped first — see [Bootstrapping the flarum app](#bootstrapping-the-flarum-app), and note the `app.boot()` requirement if your component reads `app.forum`.

Here's a simple example of an integration test for core's `Alert` component (`Alert` doesn't read `app.forum`, so `bootstrapForum()` alone is enough here):

```ts
import bootstrapForum from '@flarum/jest-config/src/bootstrap/forum';
import Alert from 'flarum/common/components/Alert';
import m from 'mithril';
import mq from 'mithril-query';
import { jest } from '@jest/globals';

beforeAll(() => bootstrapForum());

describe('Alert displays as expected', () => {
  it('should display alert messages with an icon', () => {
    const alert = mq(m(Alert, { type: 'error' }, 'Shoot!'));
    expect(alert).toContainRaw('Shoot!');
    expect(alert).toHaveElement('i.icon');
  });

  it('should display alert messages with a custom icon when using a title', () => {
    const alert = mq(Alert, { type: 'error', icon: 'fas fa-users', title: 'Woops..' });
    expect(alert).toContainRaw('Woops..');
    expect(alert).toHaveElement('i.fas.fa-users');
  });

  it('should display alert messages with a title', () => {
    const alert = mq(m(Alert, { type: 'error', title: 'Error Title' }, 'Shoot!'));
    expect(alert).toContainRaw('Shoot!');
    expect(alert).toContainRaw('Error Title');
    expect(alert).toHaveElement('.Alert-title');
  });

  it('should display alert messages with custom controls', () => {
    const alert = mq(Alert, { type: 'error', controls: [m('button', { className: 'Button--test' }, 'Click me!')] });
    expect(alert).toHaveElement('button.Button--test');
  });
});

describe('Alert is dismissible', () => {
  it('should show dismiss button', function () {
    const alert = mq(m(Alert, { dismissible: true }, 'Shoot!'));
    expect(alert).toHaveElement('button.Alert-dismiss');
  });

  it('should call ondismiss when dismiss button is clicked', function () {
    const ondismiss = jest.fn();
    const alert = mq(Alert, { dismissible: true, ondismiss });
    alert.click('.Alert-dismiss');
    expect(ondismiss).toHaveBeenCalled();
  });

  it('should not be dismissible if not chosen', function () {
    const alert = mq(Alert, { type: 'error', dismissible: false });
    expect(alert).not.toHaveElement('button.Alert-dismiss');
  });
});
```

#### Custom Matchers

Apart from the [available Jest matchers](https://jestjs.io/docs/expect), these are the custom methods that are available for mithril component tests:

- **`toHaveElement(selector)`** - Checks if the component has an element that matches the given selector.
- **`toHaveElementAttr(selector, attribute, value)`** - Checks if the component has an element that matches the given selector with the given attribute and value.
- **`toContainRaw(content)`** - Checks if the component HTML contains the given content.

To negate any of these methods, simply prefix them with `not.`. Por ejemplo:

```ts
expect(alert).not.toHaveElement('button.Alert-dismiss');
```

For more information, check out the [Jest docs](https://jestjs.io/docs/using-matchers). For example you may need to check how to [mock functions](https://jestjs.io/docs/mock-functions), or how to use `beforeEach` and `afterEach` to set up and tear down tests.

### Importing Other Extensions

:::info

This needs `@flarum/jest-config` 2.2.0 or newer.

:::

If your extension builds on another one, its `ext:` imports work in tests too. `ext:<vendor>/<name>/...` resolves to that extension's `js/src`, so install the extension with Composer first:

```bash
$ composer require --dev flarum/tags
```

```ts
import Tag from 'ext:flarum/tags/common/models/Tag';
```

If an import fails with `Cannot use import statement outside a module`, the other extension's `js/package.json` has no `"type": "module"`, which its `.js` files need. Its TypeScript files load either way.

To use a stub instead of the real extension, add a `moduleNameMapper` entry to your `jest.config.cjs`. Your entries are added to the default ones, and matched before them:

```js
module.exports = require('@flarum/jest-config')({
  moduleNameMapper: {
    '^ext:flarum/tags/(.*)$': '<rootDir>/tests/stubs/tags.js',
  },
});
```

### Memory Use in Large Test Suites

With `--experimental-vm-modules`, Jest keeps the modules of every test file it has run in memory. To stop large suites running out, `@flarum/jest-config` 2.2.0 and newer restart a worker once it uses more than 512 MB. Set `workerIdleMemoryLimit` in your `jest.config.cjs` to change the limit:

```js
module.exports = require('@flarum/jest-config')({
  workerIdleMemoryLimit: '1GB',
});
```

With a limit set, Jest always runs tests in workers. To debug them in a single process, use `yarn test --runInBand`.

### Upgrading to `@flarum/jest-config` 2.3 {#upgrading-to-flarumjest-config-23}

Version 2.3 runs tests in a current version of [jsdom](https://github.com/jsdom/jsdom), the browser environment that Jest tests run in. Check your Node.js version against the prerequisites above, including any `node_version` you set in your GitHub workflow. Some tests may need changes:

- Remove `testEnvironment: 'jsdom'` and `@jest-environment jsdom` overrides. `jest-environment-jsdom` is no longer installed, and the Flarum config sets its own environment.
- Pass a custom user agent as `testEnvironmentOptions: { resources: { userAgent: '…' } }`, not `{ userAgent: '…' }`.
- `window.location` can't be replaced, and its methods can't be mocked. To check for a navigation, spy on `console.error`: jsdom logs `Not implemented: navigation to another Document`, twice for each navigation.
- `window.scrollY` is a getter. Mock it with `jest.spyOn(window, 'scrollY', 'get')`.
- `select()` fires its `select` event asynchronously, as browsers do, so wait for it before checking the result.
- jsdom applies more of the browser's default styles, such as a list's padding, and may write CSS values differently (`80%` as `80% auto`).

If `check-typings` reports that a `NodeListOf` has no `[Symbol.iterator]()`, update `flarum-tsconfig` to 2.0.1 or newer.

npm and pnpm also install `@types/jsdom`, whose current versions need TypeScript 5.3 or newer. Yarn 1 only warns that it's missing, which is harmless.

### Bootstrapping the flarum app

Depending on the test you are writing, you may need to bootstrap the Flarum app. This is done by calling either `bootstrapForum()` or `bootstrapAdmin()` from `@flarum/jest-config/src/bootstrap`. This will initialize the global Flarum app object for you to use in your tests.

You cannot bootstrap both the forum and admin app in the same test file. If you need to test both, you will need to split your tests into separate files.

###### Examples

```ts
import bootstrapForum from '@flarum/jest-config/src/bootstrap/forum';
import app from 'flarum/forum/app';

describe('Forum tests', () => {
  beforeAll(() => {
    bootstrapForum();
    app.boot();
  });

  it('should do something', () => {
    // your test code here
  });
});
```

```ts
import bootstrapAdmin from '@flarum/jest-config/src/bootstrap/admin';
import app from 'flarum/admin/app';

describe('Admin tests', () => {
  beforeAll(() => {
    bootstrapAdmin();
    app.boot();
  });

  it('should do something', () => {
    // your test code here
  });
});
```

:::warning `bootstrapForum()` on its own does not populate `app.forum`

`bootstrapForum()` (or `bootstrapAdmin()`) initializes the global `app` object, but `app.forum` — and anything else set up during boot — is only populated once you also call `app.boot()`. If your code under test reads `app.forum`, follow the bootstrap call with `app.boot()`, as the examples above do. Without it, `app.forum` is `undefined` and your test fails in a way that has nothing to do with the code you're testing.

The simpler `beforeAll(() => bootstrapForum())` form is fine only when nothing in the test touches `app.forum`.

:::

#### Setting forum data in a test

Once the app is booted, you can push forum attributes your component depends on — the base URL, settings, permissions, and so on — with `pushAttributes`:

```ts
beforeAll(() => {
  bootstrapForum();
  app.boot();

  app.forum.pushAttributes({ baseUrl: 'https://example.com' });
});
```

This mirrors the data the backend would send in a real request, so the component sees the environment it expects.

:::tip

For more examples, check out the Flarum core tests:
https://github.com/flarum/framework/tree/2.x/framework/core/js/tests

For a worked example in a real, standalone (Composer-installed) extension — including the `package.json`, `jest.config.cjs`, and CI wiring — see FriendsOfFlarum/links:
https://github.com/FriendsOfFlarum/links/tree/2.x/js/tests

:::

## E2E Tests

Coming Soon!
