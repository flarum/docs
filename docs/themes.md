# Theming

While we've worked hard to make Flarum as beautiful as we can, each community will probably want to make some tweaks/modifications to fit their desired style.

## Admin Dashboard

The [admin dashboard](admin.md)'s Appearance page is a great first place to start customizing your forum. Here, you can:

- Select theme colors
- Choose the [color scheme](#color-schemes) and toggle a colored header
- Upload a logo and favicon (icon shown in browser tabs)
- Add HTML for custom headers and footers
- Add [custom LESS/CSS](#css-theming) to change how elements are displayed

## Color Schemes

Flarum comes with light and dark color schemes, each with a high contrast version. **System preference** follows the light or dark setting of the visitor's device. Extensions can add more.

On the Appearance page, you decide:

- **Default Color Scheme**: what everyone sees until they choose for themselves.
- **Allow users to choose their own color scheme**: turn this off to give everyone the default.
- **Color schemes users can choose**: untick the ones you don't want to offer. The default is always available, and System preference needs both Light Mode and Dark Mode. Anyone using a scheme you turn off gets the default.
- **Show theme selector**: whether the header has a control for switching. Without it, members can still choose in their settings, and guests get the default.

Some people need a high contrast scheme to read your forum, so consider leaving those available.

:::info

Before Flarum 2.1.1, choosing any default other than System preference also stopped users from choosing. Forums set up that way stay locked after updating, until you turn on **Allow users to choose their own color scheme**.

:::

## FontAwesome

Flarum uses FontAwesome 7 for icons throughout the interface. By default the Free icon set is bundled and served locally, but this can be switched to a CDN or a FontAwesome Kit (which unlocks Pro icons and custom icons) via the [advanced settings](admin.md) in the admin dashboard, or directly in [config.php](config.md).

See the [FontAwesome](fontawesome.md) page for full details on configuration options and available icon styles.

## CSS Theming

CSS is a style sheet language that tells browsers how to display elements of a webpage.
It allows us to modify everything from colors to fonts to element size and positioning to animations.
Adding custom CSS can be a great way to modify your Flarum installation to match a theme.

A CSS tutorial is beyond the scope of this documentation, but there are plenty of great online resources to learn the basics of CSS.

:::tip

Flarum actually uses LESS, which makes it easier to write CSS by allowing for variables, conditionals, and functions.

:::

## Extensions

Flarum's flexible [extension system](extensions.md) allows you to add, remove, or modify practically any part of Flarum.
If you want to make substantial theming modifications beyond changing colors/sizes/styles, a custom extension is definitely the way to go.
To learn how to make an extension, check out our [extension documentation](extend/README.md)!
