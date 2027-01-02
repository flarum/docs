# Formatting

Flarum utiliza la potente biblioteca [s9e TextFormatter](https://github.com/s9e/TextFormatter) para dar formato a los mensajes desde el marcado simple hasta el HTML. Deberías familiarizarte con [cómo funciona TextFormatter](https://s9etextformatter.readthedocs.io/Getting_started/How_it_works/) antes de intentar extenderlo.

En Flarum, el contenido de las entradas se formatea con una configuración mínima de TextFormatter por defecto. Las extensiones **Markdown** y **BBCode** incluidas simplemente habilitan los respectivos plugins en esta configuración de TextFormatter.

## Configuración

Puedes configurar la instancia del `Configurador` de TextFormatter, así como ejecutar una lógica personalizada durante el análisis sintáctico y la renderización, utilizando el extensor `Formatter`:

```php
use Flarum\Extend;
use Flarum\User\User;
use Psr\Http\Message\ServerRequestInterface as Request;
use s9e\TextFormatter\Configurator;
use s9e\TextFormatter\Parser;
use s9e\TextFormatter\Renderer;

return [
    (new Extend\Formatter)
        // Add custom text formatter configuration
        ->configure(function (Configurator $config) {
            $config->BBCodes->addFromRepository('B');
        })
        // Modify raw text before it is parsed.
        // This callback should return the modified text.
        ->parse(function (Parser $parser, $context, $text) {
            // custom logic here
            return $newText;
        })
        // Modify the XML to be rendered before rendering.
        // This callback should return the new XML.
        // For example, in the mentions extension, this is used to
        // provide the username and display name of the user being mentioned.
        // Make sure that the last $request argument is nullable (or omitted entirely).
        ->render(function (Renderer $renderer, $context, $xml, Request $request = null) {
            // custom logic here
            return $newXml;
        })
        // Modify the XML before it is turned back into the text the user wrote.
        // This callback should return the new XML.
        // From Flarum 2.1, $viewer is the user the text will be shown to, such as
        // the recipient of a plain text email, so you can leave out what they can't
        // see. It is null when the text is going to be edited: leave it complete.
        // Make sure that the last $viewer argument is nullable (or omitted entirely).
        ->unparse(function ($context, $xml, ?User $viewer = null) {
            // custom logic here
            return $newXml;
        })
];
```

Con una buena comprensión de TextFormatter, esto le permitirá lograr cualquier cosa, desde simples adiciones de etiquetas BBCode hasta tareas de formato más complejas como la extensión **Mentions** de Flarum.

## Links Shown as Something Else

An extension can show an address the writer pasted as something richer, such as a card or a title with an icon. Give the link the `data-bare-url` attribute, so that Flarum knows that its content stands in for the address:

```html
<a href="https://example.com/packages/1" data-bare-url>
  <img src="…" alt=""> A package <span>1,234 downloads</span>
</a>
```

When a reader quotes the post with the **Mentions** extension, the quote then holds the address, and the reply can show it as a card again. Without the attribute, the quote holds a link with all the text of the card.

- The attribute goes on the `<a>` itself, and needs no value. The address quoted is the link's `href`, exactly as it is written.
- Use it only where the writer gave the address alone. When they wrote the link's text themselves, leave it out, so that the quote keeps their words.
- Use only inline elements, such as `<span>`, inside the link: a block element in a paragraph makes the browser split the link in two, and the address is quoted twice.
- A reader who selects only some of the text inside the link still quotes the words they selected.

The attribute needs `flarum/mentions` 2.1.3 or later. Earlier versions ignore it.

## Changing post HTML in the browser

Formatting on the backend is the right place for most changes, as the HTML is rendered once and cached. When you must change a post's HTML in the browser instead, for example to wrap its images for a lightbox, from Flarum 2.1 you can override the `contentHtml()` method of `flarum/forum/components/Comment`. It returns the HTML that the post body renders, so [`override`](frontend.md#extend-and-override) it and transform the original; `extend` can't change a return value:

```js
import { override } from 'flarum/common/extend';
import Comment from 'flarum/forum/components/Comment';

override(Comment.prototype, 'contentHtml', function (original) {
  return original().replace(/<img /g, '<img loading="lazy" ');
});
```

`this.attrs.post` is the model being rendered: the `Post` in a discussion, or the message in the [Messages](../extensions/messages.md) extension. It may be missing when another extension renders a `Comment` without it.

Keep the override fast and return the same HTML for the same input, as posts rebuild their HTML when their state changes. The result is rendered as trusted HTML, so it must be safe. If the override throws, the original HTML is shown. Search highlighting is applied after it, and it isn't called while the post is being edited. Scripts in the HTML, such as TextFormatter's syntax highlighting, run again whenever the rendered HTML changes.

It doesn't affect the composer's preview, plain-text excerpts, or the HTML that the server renders for visitors without JavaScript.
