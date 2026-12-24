# Contribuire a Flarum

Interested in contributing to Flarum? È fantastico! From [reporting a bug](bugs.md) to opening a pull request, every contribution is welcome. Flarum wouldn't be possible without its community.

This guide is for people who want to contribute code to Flarum itself: the core, and the extensions bundled with it. If you want to build an extension of your own, start with the [extension docs](extend/README.md). They're also the best introduction to how Flarum works, so they're worth reading before you change core.

Please read our [code of conduct](code-of-conduct.md) before you take part.

:::danger Found a security vulnerability?

Don't open an issue or a pull request for it. Follow our [security policy](https://github.com/flarum/framework/security/policy) instead, so that we can fix it before it becomes public.

:::

## Su cosa lavorare

Flarum's core, its bundled extensions and its development packages all live in one repository, [flarum/framework](https://github.com/flarum/framework). That's also where their [issues](https://github.com/flarum/framework/issues) are.

Good places to look for something to do:

- the [milestones](https://github.com/flarum/framework/milestones), which show what's planned for upcoming releases;
- [open bugs](https://github.com/flarum/framework/issues?q=is%3Aissue%20is%3Aopen%20label%3Atype%2Fbug). Confirming a bug, or finding the steps that reproduce it, helps even if you don't fix it;
- issues labelled [Good first issue](https://github.com/flarum/framework/labels/Good%20first%20issue), when there are any.

**Before you start, comment on the issue, or open one if there isn't one yet.** Small, obvious fixes can go straight to a pull request. For anything larger, agree on the approach with us first, so that you don't spend time on something we can't merge.

### Core or Extension?

Flarum is kept small on purpose, and most new features belong in an extension. Before you propose a feature for core, ask whether an extension could do it. If the only thing in the way is a missing [extender](extend/start.md#extenders), event or hook, then adding that to core is often the better contribution.

Everything we merge has to be maintained for years, so we sometimes turn down good ideas that work well as extensions.

## Setup area di sviluppo

Avrai bisogno:

- PHP 8.3 or newer, with the extensions listed in the [server requirements](install.md#server-requirements)
- [Composer](https://getcomposer.org) 2
- [Node.js](https://nodejs.org) and [Yarn](https://classic.yarnpkg.com) 1
- a database. SQLite is enough to get started

### Get the Code

You need two things side by side: your fork of the [flarum/framework](https://github.com/flarum/framework) monorepo, and a forum that runs on it.

[Fork the monorepo](https://github.com/flarum/framework/fork), then clone your fork and the [Flarum skeleton](https://github.com/flarum/flarum) into the same folder:

```bash
git clone https://github.com/<username>/framework.git
git clone https://github.com/flarum/flarum.git forum
```

Tell the forum to use your local packages, through a Composer [path repository](https://getcomposer.org/doc/05-repositories.md#path), and install it:

```bash
cd forum
composer config repositories.0 path "../framework/*/*"
composer config minimum-stability dev
composer config prefer-stable true
composer install
```

Composer links the packages rather than copying them, so any change you make in `framework` applies to the forum straight away.

### Run the Forum

PHP's built-in web server is enough for most work:

```bash
php -S localhost:8000 -t public
```

Open `http://localhost:8000` and complete the installer. You can also use any other local server, as long as it serves the `public` folder.

Then turn on debug mode in the forum's `config.php`:

```php
'debug' => true,
```

Debug mode shows detailed errors, and recompiles the forum's JavaScript and CSS when they change, so you don't need to clear the cache after every edit.

### Work on the Frontend

The monorepo uses Yarn workspaces, so you install the JavaScript dependencies once, from its root:

```bash
cd framework
yarn install
```

Then start a watcher in the package you're working on, which rebuilds it as you make changes:

```bash
cd framework/core/js      # or, for example, extensions/tags/js
yarn dev
```

:::caution Don't commit `dist` files

Building changes the compiled files in `js/dist` and `js/dist-typings`. Leave them out of your commits: they're rebuilt automatically after your pull request is merged.

:::

## Making Your Change

### Branches

Create a branch from `2.x`, and open your pull request against `2.x`. That goes for bug fixes and features alike.

Flarum 1.x has an end-of-life date of 31 December 2026. Until then, we only consider [critical fixes](/1.x/contributing) for it.

### What We Look For

Keep each pull request to one change. Two unrelated fixes are easier to review, and quicker to merge, as two pull requests.

Beyond working correctly, a change should:

- **Be extensible.** Other extensions should be able to add to, change or replace what you build. Use item lists for anything listed in the interface, and [extenders](extend/start.md#extenders), events and container bindings in the backend.
- **Keep backwards compatibility.** Extensions rely on core's public API. If you can't avoid a breaking change, discuss it in the issue first.
- **Work on every supported database**: MySQL, MariaDB, PostgreSQL and SQLite.
- **Respect permissions.** Check that guests, members and moderators each see and do only what they should.
- **Work on phones and desktops**, and in both light and dark mode.
- **Be accessible.** It should work with a keyboard and a screen reader, with enough contrast to read.
- **Work in right-to-left languages** such as Arabic and Hebrew. To check, set `dir="rtl"` on the page's `<html>` element in your browser's developer tools.
- **Be translatable.** Put text in the locale files, never in the code.

### Tests

Add tests with your change wherever they make sense. For a bug fix, that means a test that fails without the fix.

Before you run the backend tests for the first time, install the monorepo's own dependencies from its root:

```bash
cd framework
composer install
```

Then run the tests from the package you changed:

```bash
cd extensions/tags        # or framework/core
composer test:setup       # prepares the test database
composer test
```

:::danger

`composer test:setup` deletes every table in the database it uses. That's a separate SQLite file by default. If you point it at another database, never use one whose data you want to keep.

:::

While you work, run only the tests you need:

```bash
composer test:unit:filter -- SomeTest
composer test:integration:filter -- SomeTest
```

Frontend tests run from the package's `js` folder, in packages that have them:

```bash
yarn test
```

See [Testing](extend/testing.md) for how to write tests, and how to run them on another database.

### Before You Open a Pull Request

These checks also run on your pull request, but it's quicker to catch problems locally.

| Changed                  | Run                        | From                      |
| ------------------------ | -------------------------- | ------------------------- |
| PHP                      | `composer test`            | the package               |
| PHP                      | `composer analyse:phpstan` | the monorepo's root       |
| JavaScript or TypeScript | `yarn format`              | the package's `js` folder |
| JavaScript or TypeScript | `yarn check-typings`       | the package's `js` folder |
| JavaScript or TypeScript | `yarn test`                | the package's `js` folder |

You don't need to run the tests on every PHP version and database yourself. We do that on your pull request.

### Documentazione

If your change affects how people use, configure or extend Flarum, the documentation needs to change too. Open a second pull request on [flarum/docs](https://github.com/flarum/docs), and link the two together.

## Opening a Pull Request

1. **Write a clear title**, following the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) format with the package as the scope, such as `fix(tags): keep the tag order after a reload`. For a fix, describe the problem rather than how you solved it.
2. **Fill in the template.** A few plain sentences on what was wrong and what you changed are worth more than several paragraphs. If there's an issue, include `Fixes #123`, with its number.
3. **Show visible changes.** If your change affects what people see, include screenshots or a video from before and after it.
4. **Respond to the review.** We may ask questions or suggest changes. Push new commits rather than rewriting old ones, so that we can see what's new. We squash them when we merge.

Reviews can take a while, as we take care over what goes into Flarum. If you're unsure about anything, open the pull request as a draft and ask.

### Using AI Tools

You're welcome to use AI tools, but the contribution is still yours. Make sure you understand every line you submit, have tested it yourself, and can answer questions about it. Write the pull request's description in your own words. We may close pull requests that don't meet this.

## Stile del codice

Don't worry if your code style isn't perfect: automated checks will point out most problems. When in doubt, follow the code around yours, preferring newer code to older.

### PHP

[StyleCI](https://styleci.io) checks the formatting of every pull request against [our rules](https://github.com/flarum/framework/blob/2.x/.styleci.yml). Classes are autoloaded using [PSR-4](https://www.php-fig.org/psr/psr-4/).

- Declare types for parameters, properties and return values. Use PHPDoc only for what native types can't express, such as `Collection<int, Post>`.
- Keep namespaces singular (`Flarum\Discussion`, not `Flarum\Discussions`).
- Start the names of abstract classes with `Abstract` (`AbstractModel`).
- End the names of interfaces that you'd swap implementations of with `Interface` (`MailableInterface`).
- Name traits after what they add to a class (`HasFormattedContent`).

### JavaScript and TypeScript

The frontend is built with [Mithril](https://mithril.js.org) and JSX. [Prettier](https://prettier.io) takes care of the formatting.

- Write new files in TypeScript. Some older files are still JavaScript, and converting them is welcome, in a pull request of its own.
- Give each part of a component its own method, so that extensions can reach it with `extend` and `override`.

### CSS

Styles are written in [Less](https://lesscss.org), with CSS custom properties for colors and anything else a theme may change.

- Name classes `.ComponentName-descendentName--modifierName`, roughly following the [SUIT CSS conventions](https://github.com/suitcss/suit/blob/master/doc/naming-conventions.md).
- Use logical properties, such as `margin-inline-start` rather than `margin-left`, so that the layout also works from right to left.

### Database

Name **columns** after the data they hold:

| Data          | Format                                                             | Examples                        |
| ------------- | ------------------------------------------------------------------ | ------------------------------- |
| Date and time | `{verbed}_at` or `{verbed}_until`                                  | `created_at`, `suspended_until` |
| Count         | `{noun}_count`                                                     | `comment_count`                 |
| Foreign key   | `{verbed}_{entity}_id`, or `{entity}_id` for the main relationship | `hidden_user_id`, `user_id`     |
| Boolean       | `is_{adjective}`                                                   | `is_locked`                     |

Name **tables** in the plural, with underscores between words (`access_tokens`). For a table that joins two others, use both names in the singular, in alphabetical order (`discussion_user`).

### Traduzioni

Name translation keys using our [standard key format](extend/i18n.md#appendix-a-standard-key-format).

## Getting Help

For questions about a particular issue or pull request, ask there. For everything else, from getting unstuck to just saying hello, come to [our community forum](https://discuss.flarum.org). We all started somewhere, so no question is too small.

## Contratto di licenza del collaboratore

By contributing your code to Flarum you grant the Flarum Foundation (Stichting Flarum) a non-exclusive, irrevocable, worldwide, royalty-free, sublicensable, transferable license under all of Your relevant intellectual property rights (including copyright, patent, and any other rights), to use, copy, prepare derivative works of, distribute and publicly perform and display the Contributions on any licensing terms, including without limitation: (a) open source licenses like the MIT license; and (b) binary, proprietary, or commercial licenses. Except for the licenses granted herein, You reserve all right, title, and interest in and to the Contribution.

You confirm that you are able to grant us these rights. You represent that You are legally entitled to grant the above license. If Your employer has rights to intellectual property that You create, You represent that You have received permission to make the Contributions on behalf of that employer, or that Your employer has waived such rights for the Contributions.

You represent that the Contributions are Your original works of authorship, and to Your knowledge, no other person claims, or has the right to claim, any right in any invention or patent related to the Contributions. You also represent that You are not legally obligated, whether by entering into an agreement or otherwise, in any way that conflicts with the terms of this license.

The Flarum Foundation acknowledges that, except as explicitly described in this Agreement, any Contribution which you provide is on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OR CONDITIONS OF TITLE, NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR A PARTICULAR PURPOSE.
