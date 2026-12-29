# Cerca

Flarum comes with a default simple search driver that uses MySQL's fulltext search capabilities. However, Flarum's search system is designed to be extensible, and you can easily add support for more advanced search drivers, such as ElasticSearch.

Flarum treats searching and filtering as the same process, but makes a distinction between them depending on the existence of a search query. Flarum will always use the default database search driver when only filters are provided, and will use the model's configured search driver when a search query is provided.

- I filtri rappresentano **query strutturate**: per esempio, potresti voler recuperare solo le discussioni in una determinata categoria, o gli utenti che si sono registrati prima di una certa data.
- La ricerca viene applicata quando il `filter[q]` query param è incluso. Searches represent **unstructured** queries: the user submits an arbitrary string, and data records that _match_ it are returned. For instance, you might want to search discussions based on the content of their posts, or users based on their username. Searching computes results based primarily on the `filter[q]` query param. Searches aren't however entirely unstructured: the dataset being searched can still be constrained by filters.

This distinction is important because searches and filters have very different use cases: filters represent _browsing_: that is, the user is passively looking through some category of content. In contrast, searches represent, well, _searching_: the user is actively looking for content based on relevance to a query.

From this point forward we will refer to both as just searching as the system is one and the same.

## Searching Process

This section explains the internal process Flarum goes through when searching. You can skip this section if you're just looking to add searching to a new model, add a filter/mutator, or create a new search driver.

1. An Eloquent query builder instance for the model is obtained. This is provided by the per-model `Searcher` class's `getQuery()` method.
2. The query is constrained based on:
   1. A `Fulltext` filter, which is a special filter that is always applied when a search query is provided. This filter is responsible for the actual searching logic.
   2. `Filters` which constrain the results further. These are classes that implement `Flarum\Search\Filter\FilterInterface` and run depending on the request `filter` parameter.
      - We loop through all `filter[KEY]=VALUE` query params. For each of these, any `Filter`s registered to the model whose `getFilterKey()` method matches the query param `KEY` is applied. `Filter`s can be negated by providing the query param as `filter[-KEY] = VALUE`. Whether a `Filter` is negated is passed to it as an argument: implementing negation is up to the `Filter`s.
3. [Sorting](https://jsonapi.org/format/#fetching-sorting) and [pagination](https://jsonapi.org/format/#fetching-pagination) are applied.
4. Any _search mutators_ are applied. These are callbacks that receive the search state _(a wrapper around the query builder and current user)_ and search criteria, and perform some arbitrary changes. All mutators run on any request.
5. We calculate if there are additional matching model instances beyond the query set we're returning for this request, and return this value along with the actual model data, wrapped in a `Flarum\Search\SearchResults` object.

## Adding a filter & mutator for a searchable model

Let's say you've added a `country` column to the User model, and would like to filter users by country. We'll need to define a custom `Filter`. Assuming you want to add this filter to the default database search driver:

```php
namespace YourPackage\Filter;

use Flarum\Search\Database\DatabaseSearchState;
use Flarum\Search\Filter\FilterInterface;
use Flarum\Search\SearchState;

/**
 * @implements FilterInterface<DatabaseSearchState>
 */
class CountryFilter implements FilterInterface
{
    public function getFilterKey(): string
    {
        return 'country';
    }

    public function filter(SearchState $state, string|array $value, bool $negate): void
    {
        $country = trim((string) (is_array($value) ? $value[0] : $value), '"');

        $state->getQuery()->where('users.country', $negate ? '!=' : '=', $country);
    }
}
```

Note that `SearchState` is a wrapper around the Eloquent builder's underlying Query builder and the current user.

:::caution Match the interface signature exactly

`FilterInterface::filter()` declares `string|array $value` and a `void` return. PHP does not allow an implementation to narrow a parameter type, so declaring just `string` is a fatal error rather than a style choice, and the return type cannot be omitted either. The value arrives as an array when the same filter key is given more than once, which is why the example normalises it before use.

:::

Also, let's pretend that for some reason, we want to omit any users that have a different country from the current user on ANY filter.
We can use a _search mutator_ for this:

```php
namespace YourPackage\Filter;

use Flarum\Search\Database\DatabaseSearchState;
use Flarum\Search\SearchCriteria;

class OnlySameCountrySearchMutator
{
    public function __invoke(DatabaseSearchState $state, SearchCriteria $criteria)
    {
        $state->getQuery()->where('users.country', $state->getActor()->country);
    }
}
```

Now, all we need to do is register these via the search driver extender:

```php
use Flarum\Extend;
use Flarum\Search\Database\DatabaseSearchDriver;
use Flarum\User\Search\UserSearcher;

return [
  // Other extenders..
  
    (new Extend\SearchDriver(DatabaseSearchDriver::class))
        ->addFilter(UserSearcher::class, CountryFilter::class)
        ->addMutator(UserSearcher::class, OnlySameCountrySearchMutator::class),
    
  // Other extenders..
];
```

### Filters that pick a window of a list

From Flarum 2.1, some mutators can tell the unfiltered list apart from a filtered one. They only apply to the unfiltered list. Tags, for example, hides discussions in hidden tags from All Discussions, but not from a tag's own page. To tell the two apart, such a mutator checks `$state->getListFilters()`, which returns the active filters that decide which list the request is for:

```php
if (count($state->getListFilters()) === 0 && ! $state->isFulltextSearch()) {
    // This is the unfiltered list.
}
```

Some filters don't ask for a different list; they ask for part of the same one. Deck's `lastPostedAfter`, for example, asks which discussions have had a post since a given time. Implement `Flarum\Search\Filter\WindowFilterInterface` instead of `FilterInterface` for a filter like this. It takes the same methods. `getListFilters()` leaves these filters out, so the list's own mutators still apply. `getActiveFilters()` still returns every active filter. Filters people choose, such as `created:` in a search, and lookups such as `id` ask for a different list, so they implement `FilterInterface`.

### Filters that narrow a list

From Flarum 2.1, a filter people pick to narrow the list they're on, rather than to go to another one, implements `Flarum\Search\Filter\RefineFilterInterface`. A date range or a language picked on All Discussions is one: the page is still All Discussions, so it should still leave out discussions in hidden tags and those the member ignores, and keep sticky discussions pinned. `getListFilters()` leaves these filters out too, and Sticky doesn't count them when it decides whether to pin, on All Discussions or on a tag page:

```php
use Flarum\Search\Database\DatabaseSearchState;
use Flarum\Search\Filter\RefineFilterInterface;
use Flarum\Search\SearchState;

/**
 * @implements RefineFilterInterface<DatabaseSearchState>
 */
class CreatedRangeFilter implements RefineFilterInterface
{
    public function getFilterKey(): string
    {
        return 'createdRange';
    }

    public function filter(SearchState $state, string|array $value, bool $negate): void
    {
        $range = explode('..', (string) $value, 2);

        if (count($range) !== 2) {
            return;
        }

        [$from, $to] = $range;

        $state->getQuery()->whereBetween('discussions.created_at', [$from, $to]);
    }
}
```

The difference from a window filter is pinning. A window filter's client wants the latest activity first, so a request with one never pins sticky discussions; a refined list is still read in its usual order, so it does. A filter implementing both interfaces counts as a window filter.

Keep a refine filter's conditions in one group: wrap any `orWhere` in a closure, as you would in any filter. Sticky copies the query to find the sticky discussions to pin, and an ungrouped `orWhere` would escape that copy's conditions as well as the list's own.

## Making a new model searchable

If you want to make a non-searchable model searchable _(for instance, your extension adds a new model)_, you'll need to create a searcher class for the model, by implementing the `Flarum\Search\SearcherInterface` interface. Assuming this is meant for the default database search driver, you can instead extend `Flarum\Search\Database\AbstractSearcher`:

```php
namespace YourPackage\Search;

use Flarum\Search\Database\AbstractSearcher;
use Flarum\User\User;
use Illuminate\Database\Eloquent\Builder;
use YourPackage\Model\Acme;

class AcmeSearcher extends AbstractSearcher
{
    public function getQuery(User $actor): Builder
    {
        // Selecting explicitly avoids column conflicts with other extensions
        // that join onto this query.
        return Acme::whereVisibleTo($actor)->select('acmes.*');
    }
}
```

`whereVisibleTo()` comes from `Flarum\Database\ScopeVisibilityTrait`, so use it only if your model has that trait; see [Model Visibility](model-visibility.md). Scoping the searcher's base query is what stops search returning rows the actor is not allowed to see, so it is worth doing rather than filtering afterwards.

You can optionally create a fulltext filter implementation for actual searching. This is a special filter that is always applied when a search query is provided. For instance, if you want to search Acme models by their `name` column:

```php
namespace YourPackage\Search;

use Flarum\Search\AbstractFulltextFilter;
use Flarum\Search\Database\DatabaseSearchState;
use Flarum\Search\SearchState;

/**
 * @extends AbstractFulltextFilter<DatabaseSearchState>
 */
class AcmeFulltextFilter extends AbstractFulltextFilter
{
    public function search(SearchState $state, string $value): void
    {
        $state->getQuery()
            ->whereLike('acmes.name', '%'.addcslashes($value, '\\%_').'%');
    }
}
```

Use `whereLike()` rather than `where(..., 'like', ...)`: it ignores upper and lower case on every database, while PostgreSQL's `like` doesn't, and from Flarum 2.1 it does so for letters beyond ASCII on SQLite as well. `addcslashes()` escapes `\`, `%` and `_` so what was typed is matched literally; backslash is the escape character on every database. To sort by the same rule, for example names that start with the text first, compile a `whereLike()` instead of writing `LOWER(...) LIKE` by hand, which ignores case only for ASCII on SQLite:

```php
public function search(SearchState $state, string $value): void
{
    $value = addcslashes($value, '\\%_');

    $state->getQuery()->whereLike('acmes.name', "%$value%");

    $state->setDefaultSort(function (Builder $query) use ($value) {
        $startsWith = $query->getQuery()->newQuery()->whereLike('acmes.name', "$value%");

        $query->orderByRaw(
            'CASE WHEN '.substr($query->getGrammar()->compileWheres($startsWith), 6).' THEN 0 ELSE 1 END',
            $startsWith->getBindings()
        );
    });
}
```

`compileWheres()` returns the clause with a leading `where `, which `substr()` removes.

To support phrases in quotes, as core does for discussions and posts, read the text with `Flarum\Search\SearchText` (from Flarum 2.1.1). Its `phrases` are what was in quotes, to be found exactly as written, and its `words` are the rest, or all of the text when nothing is quoted. A custom search driver can use it too: the text it is given still has its quotes.

Then, you'll need to register this searcher via the search driver extender:

```php
use Flarum\Extend;
use Flarum\Search\Database\DatabaseSearchDriver;

return [
  // Other extenders..
  
    (new Extend\SearchDriver(DatabaseSearchDriver::class))
        ->addSearcher(Acme::class, AcmeSearcher::class)
        ->setFulltext(AcmeSearcher::class, AcmeFulltextFilter::class),
    
  // Other extenders..
];
```

## Creating a new search driver

If you want to create a new search driver, you'll need to:

1. First create a driver class that extends `Flarum\Search\AbstractDriver`.
2. Then for each model that your driver implements searching for, you'll need to create a model searcher class that implements `Flarum\Search\SearcherInterface`.
3. (_Optionally_) you can create a custom search state class that extends `Flarum\Search\SearchState` to store any additional state you need for your driver.
4. Refer to the section above for registering a filter and/or a fulltext filter for your model searcher.
5. Finally, you'll need to register your driver via the `SearchDriver` extender.

```php
namespace YourPackage\Search;

use Flarum\Search\AbstractDriver;

class AcmeSearchDriver extends AbstractDriver
{
    public static function name(): string
    {
        return 'your-package-driver-name';
    }
}
```

```php
use Flarum\Extend;

return [
    
    // Other extenders..
    
    (new Extend\SearchDriver(AcmeSearchDriver::class))
        ->addSearcher(Acme::class, AcmeSearcher::class)
        // Optionally, you can set a fulltext filter for your searcher, a filter and/or a mutator.
        ->setFulltext(AcmeSearcher::class, AcmeFulltextFilter::class)
        ->addFilter(AcmeSearcher::class, AcmeFilter::class)
        ->addMutator(AcmeSearcher::class, AcmeMutator::class),
    
    // Other extenders..
    
];
```

Your model searcher and fulltext filter implementations is where the specific logic for your search driver goes. You will want to create an abstract searcher class to reuse the logic for all your model searchers.

```php
namespace YourPackage\Search;

use Flarum\Search\Filter\FilterManager;
use Flarum\Search\SearchCriteria;
use Flarum\Search\SearcherInterface;
use Flarum\Search\SearchResults;
use Flarum\User\User;
use Illuminate\Database\Eloquent\Builder;

abstract class AbstractAcmeSearcher implements SearcherInterface
{
    public function __construct(
        protected FilterManager $filters,
        /** @var array<callable> */
        protected array $mutators
    ) {
    }

    abstract public function getQuery(User $actor): Builder;
    
    public function search(SearchCriteria $criteria): SearchResults
    {
        // Your searching logic here.
    }
}
```

:::info

You can check the [default database search driver implementation](https://github.com/flarum/framework/blob/2.x/framework/core/src/Search/Database) for an example of how to implement the searcher.

:::

## Indexing

Flarum simplifies the process of indexing models by taking care of listening to the events and running your indexer logic in an async job. All you need to do is implement the `Flarum\Search\IndexerInterface` interface and register it via the `SearchIndex` extender.

Indexers are not tied to any specific search drivers. You can add indexers for existing or new models. But the logic of your indexer will be specific to the desired driver.

```php
namespace YourPackage\Search;

use Flarum\Search\IndexerInterface;

class AcmeIndexer implements IndexerInterface
{
    public static function index(): string
    {
        return 'acmes';
    }

    public function save(array $models): void
    {
        // Save the models to the index.
    }

    public function delete(array $models): void
    {
        // Delete the models from the index.
    }

    public function build(): void
    {
        // Build the index.
    }

    public function flush(): void
    {
        // Flush the index.
    }
}
```

```php
use Flarum\Extend;

return [
    
    // Other extenders..
    
    (new Extend\SearchIndex())
        ->indexer(Acme::class, AcmeIndexer::class),
    
    // Other extenders..
    
];
```

:::info

Checkout this [proof of concept elastic search driver](https://github.com/SychO9/flarum-ext-search) for more examples.

:::

## Configuring the driver for a model

Admins choose which driver each search model uses under **Search Drivers** on the admin panel's [Advanced page](../admin.md#search-drivers). The page is hidden until it is turned on from the dashboard's **Tools** menu.

## Gambits

Gambits are a way of adding filters through the search input of the frontend. The concept of gambits is only relevant to the frontend as they are used to translate string queries into filters and filters back into their string format. For example, the `is:unread` gambit translates to a `filter[unread]` filter, and vice versa.

Gambits are applied any time you call `app.store.find()` and provide a `q` filter. Per esempio:

```ts
app.store.find('discussions', { q: 'is:unread' });
```

Gambits are automatically shown in the autocomplete options of the global search:

![Global search modal](/img/docs/global_search_modal.png)

### Basic gambits

To create a new gambit, determine if it is a `key:value` type of gambit, or a boolean `is:` type of gambit. If it is the former, you may create a class that extends `KeyValueGambit`. For example, the `country` column example we used earlier is a `key:value` gambit:

```ts
import app from 'flarum/common/app';
import { KeyValueGambit } from 'flarum/common/query/IGambit';

export default class CountryGambit extends KeyValueGambit {
  key(): string {
    return app.translator.trans('acme.lib.gambits.users.country.key', {}, true);
  }

  hint(): string {
    return app.translator.trans('acme.lib.gambits.users.country.hint', {}, true);
  }

  filterKey(): string {
    return 'country';
  }
}
```

The `key` is the localized gambit key, `country` would be the english word used, and other languages can appropriately translate. The key must have no spaces. The `hint` is used for the autocomplete in the global search modal. The implementation will produce a `filter[country]=value` filter. The filter key must not be localized.

If the gambit you are creating is a boolean `is:` type of gambit, you can extend the `BooleanGambit` class. Here is an example from a built-in gambit (The filter key must not be localized.):

```ts
import app from 'flarum/common/app';
import { BooleanGambit } from 'flarum/common/query/IGambit';

export default class UnreadGambit extends BooleanGambit {
  key(): string {
    return app.translator.trans('core.lib.gambits.discussions.unread.key', {}, true);
  }

  filterKey(): string {
    return 'unread';
  }
}
```

:::info No Spaces in Gambit Patterns!

Flarum splits the `filter[q]` string into tokens by splitting it at spaces.
This means that your custom gambits can NOT use spaces as part of their pattern.

:::

:::info Use the common frontend

Gambits may be used from both the forum and admin frontends.
So you want to make sure your gambit is added within the common frontend.

:::

### Suggesting values

From Flarum 2.1, a `key:value` gambit can suggest values. Once the user has typed the gambit's key and a colon (`country:`), or `-country:` to exclude, the autocomplete lists the values that match what they type after it. Override `values()` in your `KeyValueGambit` to return them, either as strings or as `{ value, label }` objects. The value is what is inserted into the query; the label is shown in the list, and is matched as well:

```ts
import app from 'flarum/common/app';
import { KeyValueGambit, type GambitValueOption } from 'flarum/common/query/IGambit';

export default class CountryGambit extends KeyValueGambit {
  // ...

  values(): GambitValueOption[] {
    return [
      { value: 'ch', label: app.translator.trans('acme.lib.countries.ch', {}, true) },
      { value: 'fr', label: app.translator.trans('acme.lib.countries.fr', {}, true) },
    ];
  }
}
```

`values()` is called as the user types, so return what is already loaded, such as models in the store, rather than making a request each time. When the gambit sets `predicates` to `true`, the user can pick several values separated by commas, and values already picked are not suggested again. Core's `group:` gambit suggests the forum's groups, and the Tags extension's `tag:` gambit its tags.

### Localizing gambit keywords

:::info Flarum 2.1

The English fallback described here was added in Flarum 2.1.

:::

Gambit keywords are fully localizable. English always works as a fallback, regardless of the active locale — so `is:hidden` or `author:behz` will always be accepted even when the site language is French, Chinese, or anything else.

#### How keyword localization works

The `key()` method drives the keyword that appears in the search bar and autocomplete. You should always return a translated string from `app.translator.trans()`:

```ts
key(): string {
  return app.translator.trans('acme.lib.gambits.users.country.key', {}, true);
}
```

When the locale is English, `key()` returns `'country'` — and everything works as before. When the locale is French and a language pack translates `country.key` to `'pays'`, the gambit responds to `pays:france` in the search bar.

#### The English fallback — `canonicalKey()`

`GambitManager` builds a second alias pattern from `canonicalKey()`. If the translated pattern doesn't match a token in the search query, the canonical English pattern is tried instead. This means `country:france` continues to work even when the locale is French.

By default `canonicalKey()` returns the same value as `key()`. For untranslated gambits (where `key()` already returns English) no override is needed — the alias path simply never fires.

`BooleanGambit` and `KeyValueGambit` build the alias pattern for you, through `canonicalPattern()`. If your gambit implements the `IGambit` interface directly instead of extending one of them, `canonicalPattern()` is optional: add it, returning the English pattern, if you want the fallback.

**If your gambit's `key()` returns a translated string, you must override `canonicalKey()` to return the hardcoded English keyword.** This is the only change required for localization support:

```ts
import app from 'flarum/common/app';
import { KeyValueGambit } from 'flarum/common/query/IGambit';

export default class CountryGambit extends KeyValueGambit {
  key(): string {
    // Translated — e.g. 'pays' in French, 'country' in English
    return app.translator.trans('acme.lib.gambits.users.country.key', {}, true);
  }

  // highlight-start
  canonicalKey(): string {
    // Hardcoded English — never translates, always accepted as an alias
    return 'country';
  }
  // highlight-end

  hint(): string {
    return app.translator.trans('acme.lib.gambits.users.country.hint', {}, true);
  }

  filterKey(): string {
    return 'country';
  }
}
```

For `BooleanGambit`, the pattern is identical. If `key()` can return an array (for gambits like `SubscriptionGambit` that match multiple keywords), `canonicalKey()` must return the same shape — an array of hardcoded English keywords:

```ts
import app from 'flarum/common/app';
import { BooleanGambit } from 'flarum/common/query/IGambit';

export default class SubscriptionGambit extends BooleanGambit {
  key(): string[] {
    return [
      app.translator.trans('flarum-subscriptions.lib.gambits.discussions.subscription.following_key', {}, true),
      app.translator.trans('flarum-subscriptions.lib.gambits.discussions.subscription.ignoring_key', {}, true),
    ];
  }

  // highlight-start
  canonicalKey(): string[] {
    return ['following', 'ignoring'];
  }
  // highlight-end

  filterKey(): string {
    return 'subscription';
  }
}
```

#### `toFilter()` must always produce canonical filter values

When a gambit matches via the canonical alias rather than the translated keyword, the `matches` array still contains what was typed in the search bar (e.g. `'following'`), in whatever case the user typed it. Your `toFilter()` implementation should map matched keywords to a stable, locale-independent filter value — never pass the raw matched string directly to the API if it might vary by locale:

```ts
toFilter(matches: string[], negate: boolean): Record<string, any> {
  const filterKey = (negate ? '-' : '') + this.filterKey();

  // Map the translated or English keyword, in any case, to the stable DB value.
  const keyword = matches[1].toLowerCase();
  const followKeys = [this.key()[0], this.canonicalKey()[0]].map((key) => key.toLowerCase());

  return { [filterKey]: followKeys.includes(keyword) ? 'follow' : 'ignore' };
}
```

Your backend filter then only needs to understand those stable values, never locale-specific keywords.

#### For language pack maintainers

To translate gambit keywords, find the translation keys ending in `_key` in the extension's locale file. For example, a `locale/en.yml` may contain:

```yaml
acme:
  lib:
    gambits:
      users:
        country:
          key: country
          hint: "country code (e.g. US, FR)"
```

Translate the `key` value to your language. The hint is shown in the autocomplete dropdown and should also be translated:

```yaml
acme:
  lib:
    gambits:
      users:
        country:
          key: pays
          hint: "code pays (p. ex. US, FR)"
```

Once translated, users can search with `pays:france` in French. The English `country:france` will continue to work as a fallback for any user — translated and English keywords are always accepted simultaneously.

:::info Extension authors must implement `canonicalKey()`

The English fallback only works if the extension author has overridden `canonicalKey()`. If you translate a gambit keyword and the English form stops working, the extension has not yet been updated. File an issue with the extension to request `canonicalKey()` support.

:::

### Advanced gambits

If neither of the above gambit classes are suitable for your needs, you may directly implement the `IGambit` interface. Your class must implement the following:

###### `type`

The type of gambit. It can be `key:value` or `grouped`. The `key:value` gambit is a single key with a single value. The `grouped` gambit is a key with multiple values. For example, boolean gambits are grouped, because they are all prefixed with `is:`.

###### `pattern`

The regular expression pattern that will be used to match the gambit. The pattern language can be localized. For example, the pattern for the author gambit is `author:(.+)` in English, but `auteur:(.+)` in French.

###### `toFilter`

The method to transform a gambit into a filter format. The returned POJO will be combined into the filter POJO. For example, the author gambit will return `{ author: 'username' }`.

###### `filterKey`

The server standardised filter key for this gambit. The filter key must not be localized.

###### `fromFilter`

The method to transform a filter into a gambit format. The gambit format can be localized.

###### `suggestion`

Returns information about how the gambit is structured for the UI. Use localized values. For example, the author gambit will return `{ key: 'author', hint: 'the username of the author' }`. A `key:value` gambit's suggestion can also have `values`: an array of strings or `{ value, label }` objects, or a function that returns one (see [Suggesting values](#suggesting-values)).

###### `predicates`

Whether this gambit can use logical operators. For example, the tag gambit can be used as such: `tag:foo,bar tag:baz` which translates to `(foo OR bar) AND baz`. The info allows generation of the correct filtering format, which would be:

```json
{
  "tag": [
    "foo,bar", // OR because of the comma.
    "baz" // AND because it's a separate item.
  ]
}
```

The backend filter must be able to handle this format. Checkout the `TagGambit` and `TagFilter` classes for an example.

###### `enabled`

Whether this gambit can be used by the actor. Some filters are protected and can only be used by certain actors. For example, the `is:suspended` gambit can only be used by actors with permission to suspend users.

```ts
enabled(): bool {
  return !!app.session.user && app.forum.attribute('canSuspendUsers');
}
```

### Registering gambits

Once you have created your gambit, you will need to register it. You can do so using the `Search` frontend extender:

```ts
import Extend from 'flarum/common/extenders';
import CountryGambit from './query/users/CountryGambit';

// prettier-ignore
export default [
  new Extend.Search()
    .gambit('users', CountryGambit),
];
```

From Flarum 2.1, the admin **Users** page shows every enabled `users` gambit as a chip under its search, so a gambit you register there appears without anything else. The chips are the `filters` item of `UserListPage`'s `headerItems()`, which you can change with `extend()` like any other `ItemList`. The page reads its search from the `q` parameter, so an admin page can link to a filtered list, such as `#/users?q=group:Mods`.

### Autocomplete for custom inputs

If you have a custom input for which you want to provide gambit autocompletion, you may use the `GambitAutocompleteDropdown` wrapper component. The built-in user list admin page uses this component. Here is an example:

```tsx
import GambitsAutocompleteDropdown from 'flarum/common/components/GambitsAutocompleteDropdown';
import Input from 'flarum/common/components/Input';

<GambitsAutocompleteDropdown resource="users" query={this.query} onchange={onchange}>
  <Input
    type="search"
    placeholder={app.translator.trans('core.admin.users.search_placeholder')}
    clearable={true}
    loading={this.isLoadingPage}
    value={this.query}
    onchange={onchange}
  />
</GambitsAutocompleteDropdown>
```

This will automatically produce an autocomplete dropdown with the appropriate gambits for the `users` resource. The `query` prop is the current search query, and the `onchange` prop is a callback that will be called when the query changes.

![Gambit autocomplete dropdown component](/img/docs/gambit_autocomplete_dropdown.png)
