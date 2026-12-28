# Design

Obwohl wir hart daran gearbeitet haben, Flarum so schön wie möglich zu machen, wird wahrscheinlich jede Community einige Optimierungen/Modifikationen vornehmen wollen, um sie ihrem gewünschten Stil anzupassen.

## Admin-Dashboard

The [admin dashboard](admin.md)'s Appearance page is a great first place to start customizing your forum. Hier kannst Du:

- Designfarben auswählen
- Choose the [color scheme](#color-schemes) and toggle a colored header
- Ein Logo und Favicon hochladen (Symbol wird in Browser-Tabs angezeigt)
- HTML für benutzerdefinierte Kopf- und Fußzeilen hinzufügen
- [custom LESS/CSS](#css-theming) hinzufügen, um zu ändern, wie Elemente angezeigt werden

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

## CSS-Design

CSS ist eine Stylesheet-Sprache, die Browsern mitteilt, wie Elemente einer Webseite angezeigt werden sollen.
Es ermöglicht uns, alles von Farben über Schriftarten bis hin zu Elementgröße und Positionierung bis hin zu Animationen zu ändern.
Das Hinzufügen von benutzerdefiniertem CSS kann eine großartige Möglichkeit sein, deine Flarum-Installation an ein Thema anzupassen.

Ein CSS-Tutorial würde den Rahmen dieser Dokumentation sprengen, aber es existieren viele großartige Online-Ressourcen, um die Grundlagen von CSS zu erlernen.

:::tip

Flarum verwendet tatsächlich LESS, was das Schreiben von CSS erleichtert, indem es Variablen, Bedingungen und Funktionen zulässt.

:::

## Erweiterungen

Das flexible [Erweiterungssystem](extensions.md) von Flarum ermöglicht es dir, praktisch jeden Teil von Flarum hinzuzufügen, zu entfernen oder zu modifizieren.
Wenn Du über das Ändern von Farben/Größen/Stilen hinaus erhebliche thematische Änderungen vornehmen möchtest, ist eine benutzerdefinierte Erweiterung definitiv der richtige Weg.
Um zu erfahren, wie man eine Erweiterung erstellt, lese unsere [Extension-Dokumentation](extend/README.md)!
