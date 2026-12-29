# Theming

While we've worked hard to make Flarum as beautiful as we can, each community will probably want to make some tweaks/modifications to fit their desired style.

## Panel de Administración

The [admin dashboard](admin.md)'s Appearance page is a great first place to start customizing your forum. Here, you can:

- Select theme colors
- Choose the [color scheme](#color-schemes) and toggle a colored header
- Upload a logo and favicon (icon shown in browser tabs)
- Add HTML for custom headers and footers
- Add [custom LESS/CSS](#css-theming) to change how elements are displayed

## Color Schemes

Flarum comes with light and dark color schemes, each with a high contrast version. **System preference** follows the light or dark setting of the visitor's device. Extensions can add more.

On the Appearance page, you decide:

- **The default**: select a preview to choose what everyone sees until they pick for themselves.
- **Which schemes to offer**: use the **Offer** switch under each preview. The default is always offered, and System preference needs both Light Mode and Dark Mode. Anyone using a scheme you turn off gets the default.
- **Allow users to choose their own color scheme**: turn this off to give everyone the default.
- **Show color scheme selector in the header**: guests can only switch from here. Members can also switch in their settings.

Some people need a high contrast scheme to read your forum, so consider leaving those available.

:::info

Before Flarum 2.1.1, choosing any default other than System preference also stopped users from choosing. Forums set up that way stay locked after updating, until you turn on **Allow users to choose their own color scheme**.

:::

## FontAwesome

Flarum uses FontAwesome 7 for icons throughout the interface. By default the Free icon set is bundled and served locally, but this can be switched to a CDN or a FontAwesome Kit (which unlocks Pro icons and custom icons) via the [advanced settings](admin.md) in the admin dashboard, or directly in [config.php](config.md).

See the [FontAwesome](fontawesome.md) page for full details on configuration options and available icon styles.

## CSS Theming

El CSS es un lenguaje de hojas de estilo que indica a los navegadores cómo mostrar los elementos de una página web.
Nos permite modificar todo, desde los colores hasta las fuentes, el tamaño de los elementos y su posicionamiento, y las animaciones.
Añadir CSS personalizado puede ser una gran manera de modificar su instalación de Flarum para que coincida con un tema.

Un tutorial de CSS está más allá del alcance de esta documentación, pero hay muchos recursos en línea para aprender los fundamentos de CSS.

:::tip

Flarum utiliza LESS, que facilita la escritura de CSS al permitir variables, condicionales y funciones.

:::

## Extensiones

El flexible [sistema de extensiones](extensions.md) de Flarum te permite añadir, eliminar o modificar prácticamente cualquier parte de Flarum.
Si quieres hacer modificaciones temáticas sustanciales más allá de cambiar colores/tamaños/estilos, una extensión personalizada es definitivamente el camino a seguir.
Si quieres hacer modificaciones temáticas sustanciales más allá de cambiar colores/tamaños/estilos, una extensión personalizada es definitivamente el camino a seguir.
