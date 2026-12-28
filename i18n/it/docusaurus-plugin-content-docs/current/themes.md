# Aspetto e Temi

Anche se abbiamo lavorato duramente per rendere Flarum il più bello possibile, ogni comunità probabilmente vorrà apportare alcune modifiche grafiche o di stile per adattarlo alle proprie esigenze.

## Pannello di amministrazione

The [admin dashboard](admin.md)'s Appearance page is a great first place to start customizing your forum. Da qui infatti si può:

- Scegliere i colori principali del forum
- Choose the [color scheme](#color-schemes) and toggle a colored header
- Caricare il tuo logo e favicon (l'icona visualizzata ai browser)
- Aggiungere html per personalizare header e footer
- Aggiungere [LESS/CSS](#css-theming) per cambiare la visualizzazione degli elementi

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

## Il CSS nei temi

CSS è un linguaggio per fogli di stile che indica ai browser come visualizzare gli elementi di una pagina web.
Ci consente di modificare qualsiasi cosa, dai colori ai caratteri, alla dimensione degli elementi e al posizionamento delle animazioni.
L'aggiunta di CSS personalizzati può essere un ottimo modo per modificare l'aspetto di Flarum in modo che corrisponda al tema del tuo sito.

Un tutorial CSS va oltre lo scopo di questa documentazione, ma ci sono molte ottime risorse online per apprendere le basi dei fogli di stile.

:::tip

Flarum utilizza LESS, il che rende più facile scrivere CSS consentendo variabili, condizionali e funzioni.

:::

## Estensioni

La flessibilità di Flarum nel [sistema di estensioni](extensions.md) ti consente di aggiungere, rimuovere o modificare praticamente ogni parte di Flarum.
Se si desidera apportare modifiche sostanziali ai temi oltre a cambiare colori / dimensioni / stili, un'estensione personalizzata è sicuramente la strada da percorrere.
Per sapere come creare un'estensione, dai un'occhiata alla [documentazione sulle estensioni](extend/README.md)!
