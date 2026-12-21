# Tradurre Flarum

:::info

Questa documentazione riguarda la struttura tecnica dei pacchetti di traduzione di Flarum. Leggi [questo articolo](../contributing-docs-translations.md) per informazioni su come iniziare/contribuire a un pacchetto di traduzione di Flarum.

:::

## Dichiarare un Language Pack

I Language Pack dovrebbero essere estensioni, senza nessun altro codice/logica inclusa.

The [`LanguagePack` extender](https://github.com/flarum/framework/blob/2.x/framework/core/src/Extend/LanguagePack.php) declares that your extension is a language pack. Give it the language's locale code and its name, written in that language. Here's the one from [Flarum English](https://github.com/flarum/lang-english/blob/2.x/extend.php):

```php
<?php

return (new Flarum\Extend\LanguagePack())
    ->code('en')
    ->title('English');
```

Put your translation files in the `locale` folder, and you're done!

| Method                         | Descrizione                                                                                                                                                                            |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `code(string $code)`           | The locale code, such as `en` or `pt-BR`. Required.                                                                                                    |
| `title(string $title)`         | The language's name, written in that language, such as `Español`. This is what the language selector shows. Required.                  |
| `direction(string $direction)` | `ltr` or `rtl`. Optional: a language pack that doesn't set it is left to right. See [Text Direction](#text-direction). |

If your translation files are somewhere other than `locale`, pass the folder to the constructor: `new Flarum\Extend\LanguagePack('/translations')`.

:::info Flarum 2.1

`code()`, `title()` and `direction()` were added in Flarum 2.1, so a language pack that uses them should require `"flarum/core": "^2.1"`. A language pack that still supports Flarum 2.0 should declare its code and title [in `composer.json`](#declaring-in-composerjson-deprecated) instead.

:::

Also give the extension the `language` category in `composer.json`, so that the admin dashboard lists it with the other languages:

```json
"extra": {
  "flarum-extension": {
    "title": "English",
    "category": "language"
  }
}
```

### Text Direction

A language written right to left, such as Arabic, Hebrew or Persian, should set its direction to `rtl`:

```php
<?php

return (new Flarum\Extend\LanguagePack())
    ->code('ar')
    ->title('العربية')
    ->direction('rtl');
```

While the language is in use, Flarum sets `dir="rtl"` on the `<html>` element of the forum and admin pages, of standalone pages such as error, log out and password reset pages, and of the HTML emails it sends in that language. The browser then lays out text right to left, and so does any styling written with CSS logical properties, such as `margin-inline-start` instead of `margin-left`.

Only `ltr` and `rtl` are accepted. Any other value throws an exception when the forum boots.

A regional variant that doesn't set a direction takes the one of its base language: a pack for `ar-EG` that doesn't call `direction()` is right to left when the `ar` pack is. When a variant is written differently from its base language, set its direction explicitly. For example, Punjabi in Gurmukhi script (`pa`) is left to right, but in Shahmukhi script (`pa-Arab`) it is right to left.

### Declaring in `composer.json` (deprecated)

Before Flarum 2.1, a language pack declared its code and title in a `flarum-locale` object inside `extra` in its `composer.json`, alongside `flarum-extension`:

```json
"flarum-locale": {
  "code": "ar",
  "title": "العربية",
  "direction": "rtl"
}
```

This still works throughout Flarum 2.x, but it is deprecated and will be removed in Flarum 3.0. Use the extender instead. If a value is set in both places, the extender's is used.

`direction` is only read from Flarum 2.1, and Flarum 2.0 ignores it. That makes it the way for a right-to-left language pack that supports both 2.0 and 2.1 to set its direction.

## File di traduzione

I file di traduzione devono trovarsi nella directory `locale`. Ogni file deve essere chiamato `EXTENSION_ID.yml`, dove EXTENSION_ID è l'ID [dell'estensione](admin.md#telling-the-api-about-your-extension).

Il contenuto del file dovrebbe corrispondere alle traduzioni in inglese dell'estensione, con i valori tradotti nella tua lingua. Vedi i nostri documenti di [internazionalizzazione](i18n.md) per maggiori informazioni.

## Gambit Keywords

Some extensions expose gambit keywords — the search tokens users type into the search bar, such as `is:following`, `author:admin`, or `country:US` — as translatable strings. These are typically found in the extension's locale file under keys ending in `_key`.

Translating a gambit keyword lets users search in their own language. For example, translating `country.key` from `country` to `pays` means French users can type `pays:france` into the search bar.

From Flarum 2.1, the English keyword works as a fallback: users can type either the translated keyword or the English original and get the same result. Core's and the bundled extensions' gambits all support it. An extension's gambit supports it once it implements [`canonicalKey()`](search.md), as it should; you don't need to document it for your users.

See [Localizing gambit keywords](./search.md#localizing-gambit-keywords) in the search documentation for the full technical details, including how to identify which translation keys control gambit keywords and what to do if the English fallback stops working.

## Traduzioni DayJS

Flarum usa la libreria [DayJS](https://day.js.org/) per formattare e internazionalizzare le date.

Puoi creare un file `config.js` nella directory `locale` per configurare l'internazionalizzazione delle date per la tua lingua.

Il file dovrebbe assomigliare a questo:

```js
dayjs.locale('xx');
```

dove il `xx` può essere copiato da https://unpkg.com/browse/dayjs@1.10.4/locale/ per la tua lingua.

In alternativa, invece di usare un oggetto locale compilato, è possibile crearne uno [secondo la documentazione di dayjs](https://day.js.org/docs/en/customization/customization). Tuttavia, questo risulta leggermente meno efficiente.
