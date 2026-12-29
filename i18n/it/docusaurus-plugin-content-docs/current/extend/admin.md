# Pannello di amministrazione

Every extension has a unique page containing information, settings, and the extension's own permissions. By default the page has a **General** tab for the settings and a **Permissions** tab for the permissions; you can [group settings into sections and tabs](#sections-and-tabs) of your own.

You can register settings, permissions, or use an entirely custom page based off of the [`ExtensionPage`](https://api.docs.flarum.org/js/2.x/classes/flarum.admin_components_extensionpage.extensionpage) component.

## Admin Extender

The admin frontend allows you to add settings and permissions to your extension with very few lines of code, using the `Admin` frontend extender.

Register your settings, permissions, and admin page in a declarative `admin/extend.ts` file rather than imperatively inside the `admin/index.ts` initializer. The extender approach is the recommended pattern: it's less code, and — importantly — it lets Flarum automatically index your settings and permissions for the [admin search](#admin-search). Reserve the `index.ts` initializer for logic that genuinely has to run imperatively (e.g. extending core components).

To get started, create an `admin/extend.ts` file:

```ts
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  //
];
```

:::warning Don't forget the import

For your extenders to take effect, your entry `admin/index.ts` file **must** re-export the `extend` module:

```ts
// admin/index.ts
export { default as extend } from './extend';

app.initializers.add('acme-interstellar', () => {
  // Imperative-only logic goes here. Keep your settings, permissions,
  // and page registration in extend.ts.
});
```

Without this `export` line, none of your extenders run.

:::

A complete `extend.ts` registering a custom admin page alongside settings and a permission looks like this:

```ts
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';
import SettingsPage from './components/SettingsPage';

export default [
  new Extend.Admin()
    .page(SettingsPage)
    .setting(() => ({
      setting: 'acme-interstellar.coordinates',
      label: app.translator.trans('acme-interstellar.admin.coordinates_label', {}, true),
      type: 'boolean',
    }))
    .permission(
      () => ({
        icon: 'fas fa-rocket',
        label: app.translator.trans('acme-interstellar.admin.permissions.launch_label'),
        permission: 'acme-interstellar.launch',
      }),
      'moderate',
      90
    ),
];
```

### Registrazione delle impostazioni

L'aggiunta di campi delle impostazioni in questo modo è consigliata per elementi semplici. Come regola generale, se hai solo bisogno di memorizzare le cose nella tabella delle impostazioni, questi consigli ti saranno utili.

To add a field, call the `setting` method of the `Admin` extender and pass a callback that returns a 'setting object' as the first argument. Behind the scenes, the app turns your settings into an [`ItemList`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_utils_itemlist.itemlist), you can pass a priority number as the second argument which will determine the order of the settings on the page.

Ecco un esempio con un elemento switch (booleano):

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .setting(
      () => ({
        setting: 'acme-interstellar.coordinates', // This is the key the settings will be saved under in the settings table in the database.
        label: app.translator.trans('acme-interstellar.admin.coordinates_label', {}, true), // The label to be shown letting the admin know what the setting does.
        help: app.translator.trans('acme-interstellar.admin.coordinates_help', {}, true), // Optional help text where a longer explanation of the setting can go.
        type: 'boolean', // What type of setting this is, valid options are: boolean, text (or any other <input> tag type), and select. 
      }),
      30 // Optional: Priority
    )
];
```

Se utilizzi `type: 'select'` l'oggetto ha un aspetto leggermente diverso:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .setting(
      () => ({
        setting: 'acme-interstellar.fuel_type',
        label: app.translator.trans('acme-interstellar.admin.fuel_type_label', {}, true),
        type: 'select',
        options: {
          'LOH': 'Liquid Fuel', // The key in this object is what the setting will be stored as in the database, the value is the label the admin will see (remember to use translations if they make sense in your context).
          'RDX': 'Solid Fuel',
        },
        default: 'LOH',
      }),
    )
];
```

Inoltre, notare che ulteriori elementi nelle impostazioni saranno utilizzati come attributi del componente. Questo può essere utilizzato come testo di esempio (placeholder), restrizioni min/max, ecc:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .setting(
      () => ({
        setting: 'acme-interstellar.crew_count',
        label: app.translator.trans('acme-interstellar.admin.crew_count_label', {}, true),
        type: 'number',
        min: 1,
        max: 10
      }),
    )
];
```

#### Showing a Setting Only When It Applies

From Flarum 2.1.1, a setting object can take `visibleWhen`, a function that's given the page and returns whether to show the setting. It can read other settings' current values, including ones the admin has changed but not saved yet, with `page.setting(key)()`:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .setting(() => ({
      setting: 'acme-interstellar.fuel_type',
      label: app.translator.trans('acme-interstellar.admin.fuel_type_label', {}, true),
      type: 'select',
      options: { LOH: 'Liquid Fuel', RDX: 'Solid Fuel' },
      default: 'LOH',
    }))
    .setting(() => ({
      setting: 'acme-interstellar.booster_count',
      label: app.translator.trans('acme-interstellar.admin.booster_count_label', {}, true),
      type: 'number',
      // Only solid fuel uses boosters.
      visibleWhen: (page) => page.setting('acme-interstellar.fuel_type')() === 'RDX',
    })),
];
```

A hidden setting is still listed in [Reset settings](#reset-settings-button) and found by [admin search](#admin-search). A [section](#sections-and-tabs) whose settings are all hidden is left out, and comes back when one of them is shown. `replaceSetting()` keeps the original setting's `visibleWhen` unless the replacement gives its own.

Prefer `visibleWhen` to a custom setting callback that returns nothing: a callback's setting isn't reset or found by search.

Se vuoi aggiungere qualcosa alle impostazioni come del testo extra o un input più complicato, puoi anche passare un callback come primo argomento che restituisce JSX. This callback will be executed in the context of [`ExtensionPage`](https://api.docs.flarum.org/js/2.x/classes/flarum.admin_components_extensionpage.extensionpage) and setting values will not be automatically serialized.

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .setting(
      () => function () {
        if (app.session.user.username() === 'RocketMan') {
          return (
            <div className="Form-group">
              <h1> {app.translator.trans('acme-interstellar.admin.you_are_rocket_man_label')} </h1>
              <label className="checkbox">
                <input type="checkbox" bidi={this.setting('acme-interstellar.rocket_man_setting')}/>
                {app.translator.trans('acme-interstellar.admin.rocket_man_setting_label')}
              </label>
            </div>
          );
        }
      },
    )
];
```

To put a custom setting like this in a [section](#sections-and-tabs), register it with `customSetting()` instead and pass the section id as the third argument:

```js
new Extend.Admin()
  .customSetting(
    () => <div className="Form-group">{/* ... */}</div>,
    0, // Priority
    'launch' // Section id
  )
```

### Available Setting Types

This is a list of setting types available by default:

**Toggle:** `bool` or `checkbox` or `switch` or `boolean`

**Textarea:** `textarea`

**Color Picker:** `color-preview`

**Icon Picker:** `icon`

From Flarum 2.1, a field for a Font Awesome icon class, which opens an [icon picker](../fontawesome.md#choosing-an-icon) listing every icon and style the forum can draw. A class the picker doesn't list, such as one from a Font Awesome Kit, can still be typed, so store the setting as the full class string, for example `fas fa-rocket`.

```ts
{
  setting: 'acme-interstellar.rocket_icon',
  label: app.translator.trans('acme-interstellar.admin.settings.rocket_icon', {}, true),
  type: 'icon',
}
```

**Text Input**: `text` or any HTML input types such as `tel` or `number`

```ts
{
  setting: 'setting_unique_key',
  label: app.translator.trans('acme-interstellar.admin.settings.setting_unique_key', {}, true),
  type: 'bool' // Any of the mentioned values above
}
```

**Selection:** `select` or `dropdown` or `selectdropdown`

```ts
{
  setting: 'setting_unique_key',
  label: app.translator.trans('acme-interstellar.admin.settings.setting_unique_key', {}, true),
  type: 'select', // Any of the mentioned values above
  options: {
    'option_key': 'Option Label',
    'option_key_2': 'Option Label 2',
    'option_key_3': 'Option Label 3',
  },
  default: 'option_key'
}
```

**Image Upload Button:** `image-upload`

```ts
{
  setting: 'setting_unique_key',
  label: app.translator.trans('acme-interstellar.admin.settings.setting_unique_key', {}, true),
  type: 'image-upload',
  name: 'my_image_name', // The name of the image, this will be used for the request to the backend.
  routePath: '/upload-my-image', // The route to upload the image to.
  url: () => app.forum.attribute('myImageUrl'), // The URL of the image, this will be used to preview the image.
}
```

### Sections and Tabs

An extension with more than a handful of settings should group them, so admins can tell at a glance what each one is about. The `Admin` extender has two levels of grouping:

- **Sections** are titled groups of settings, with an optional icon and description shown above the settings.
- **Tabs** split the page. Each section is shown on one tab.

#### Grouping Settings into Sections

Register a section with the `section` method, then give each setting a `section` key with the section's id:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .section(
      () => ({
        id: 'launch', // Unique within your extension. Settings refer to it with `section: 'launch'`.
        label: app.translator.trans('acme-interstellar.admin.sections.launch.label'),
        description: app.translator.trans('acme-interstellar.admin.sections.launch.description'), // Optional
        icon: 'fas fa-rocket', // Optional
      }),
      20 // Optional: Priority
    )
    .section(
      () => ({
        id: 'crew',
        label: app.translator.trans('acme-interstellar.admin.sections.crew.label'),
        icon: 'fas fa-user-astronaut',
      }),
      10
    )
    .setting(() => ({
      setting: 'acme-interstellar.fuel_type',
      section: 'launch',
      label: app.translator.trans('acme-interstellar.admin.fuel_type_label', {}, true),
      type: 'select',
      options: { LOH: 'Liquid Fuel', RDX: 'Solid Fuel' },
      default: 'LOH',
    }))
    .setting(() => ({
      setting: 'acme-interstellar.crew_count',
      section: 'crew',
      label: app.translator.trans('acme-interstellar.admin.crew_count_label', {}, true),
      type: 'number',
      min: 1,
      max: 10,
    })),
];
```

```yaml
acme-interstellar:
  admin:
    sections:
      launch:
        label: Launch
        description: How and when rockets leave the pad.
      crew:
        label: Crew
```

Sections are shown in order of their priority, highest first. Within a section, settings keep the order of their own priorities. A section with no settings in it is not shown.

A setting that doesn't name a section, or names one that isn't registered, joins the section of the setting shown before it. This keeps settings that other extensions add to your page next to the setting they were placed after before your page had sections. Settings shown before the first sectioned one appear at the top of the page without a heading. To keep your own layout predictable, give every setting a `section`.

`replaceSetting()` keeps a setting in its section, unless the replacement names another one.

#### Splitting Settings into Tabs

Register a tab with the `tab` method, and give each section a `tab` key with the tab's id:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .tab(
      () => ({
        id: 'flight',
        label: app.translator.trans('acme-interstellar.admin.tabs.flight'),
        icon: 'fas fa-rocket', // Optional
      }),
      20 // Optional: Priority
    )
    .tab(
      () => ({
        id: 'advanced',
        label: app.translator.trans('acme-interstellar.admin.tabs.advanced'),
        icon: 'fas fa-cogs',
      }),
      10
    )
    .section(() => ({ id: 'launch', tab: 'flight', label: '...' }), 20)
    .section(() => ({ id: 'crew', tab: 'flight', label: '...' }), 10)
    .section(() => ({ id: 'telemetry', tab: 'advanced', label: '...' }))
    .setting(() => ({ setting: 'acme-interstellar.fuel_type', section: 'launch' /* ... */ }))
    .setting(() => ({ setting: 'acme-interstellar.telemetry_url', section: 'telemetry' /* ... */ })),
];
```

Settings are placed on tabs through their sections:

- Tabs are shown in order of their priority, highest first.
- A section without a `tab`, or with a `tab` that isn't registered, is shown on the first tab. So are settings shown before the first section.
- A tab with no settings on it is not shown.
- Once you register a tab of your own, the default **General** tab is no longer added.
- If your extension registers permissions, a **Permissions** tab is always added last.
- When the page ends up with a single tab, it is shown without the tab bar.

The open tab is kept in the URL as a `tab` query parameter, so reloading the page or sharing the link opens the same tab, and you can link to a tab directly:

```js
app.route('extension', { id: 'acme-interstellar', tab: 'advanced' });
// The default tabs are `general` and `permissions`.
```

Switching tabs keeps unsaved changes, and a dot on a tab marks the one that has them. The save and reset buttons are shown under the settings of every tab, and apply to the whole page.

Changes inside a [custom setting](#registering-settings) mark the tab it is shown on too, as long as it keeps its values with `this.setting(key)`, as in the example above. This works for keys you don't register as settings of their own, such as fields generated from a list of drivers.

### Registrazione delle autorizzazioni

Permissions can be found in 2 places. You can view each extension's individual permissions on their dedicated page, or you can view all permissions in the main permissions page.

In order for that to happen, permissions must be registered using the `permission` method of the `Admin` extender, similar to how settings are registered.

Argomenti:

- Permessi Oggetto
- What type of permission - see [`PermissionGrid`](https://api.docs.flarum.org/js/2.x/classes/flarum.admin_components_permissiongrid.permissiongrid)'s functions for types (remove items from the name)
- Priorità di `ItemList`

Tornando alla nostra estensione "rocket" preferita:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .permission(
      () => ({
        icon: 'fas fa-rocket', // Font-Awesome Icon
        label: app.translator.trans('acme-interstellar.admin.permissions.fly_rockets_label', {}, true), // Permission Label
        permission: 'discussion.rocket_fly', // Actual permission name stored in database (and used when checking permission).
        tagScoped: true, // Whether it be possible to apply this permission on tags, not just globally. Explained in the next paragraph.
      }),
      'start', // Category permission will be added to on the grid
      95 // Optional: Priority
    )
];
```

Se la tua estensione interagisce con l'estensione [tag](https://github.com/flarum/tags) (che è abbastanza comune), si potrebbe desiderare un permesso per essere "tag scopable" (... applicato a livello del tag, non solo globalmente). Puoi farlo includendo un attributo `tagScoped`, come abbiamo visto sopra. Permessi che iniziano con la discussione `.` saranno automaticamente "tag scoped" a meno che `tagScoped: false` non sia indicato.

To learn more about Flarum permissions, see [the relevant docs](permissions.md).

### Promemoria concatenamento

Ricorda che queste funzioni possono essere tutte concatenate come:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .setting(...)
    .permission(...)
    .permission(...)
    .permission(...)
    .setting(...)
    .setting(...)
];
```

### Estensione/sovrascrittura della pagina predefinita

Sometimes you may have more complicated settings, or just want the page to look completely different. In this case, you will need to tell the `Admin` extender that you want to provide your own page. Nota che `buildSettingComponent`, l'util utilizzato per registrare le impostazioni fornendo un oggetto descrittivo, è disponibile come metodo su `ExtensionPage` (estensione da `AdminPage`, che è una base generica per tutte le pagine di amministrazione con alcuni metodi aggiuntivi).

Crea una nuova classe che estenda il componente `Page` o`ExtensionPage`

```js
import ExtensionPage from 'flarum/components/ExtensionPage';

export default class StarPage extends ExtensionPage {
  content() {
    return (
      <h1>Ciao dalla sezione impostazioni!</h1>
    )
  }
}

```

Then, simply use the `page` method of the extender:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

import StarPage from './components/StarPage';

export default [
  new Extend.Admin()
    .page(StarPage)
];
```

Questa pagina verrà visualizzata al posto di quella predefinita.

You can extend the [`ExtensionPage`](https://api.docs.flarum.org/js/2.x/classes/flarum.admin_components_extensionpage.extensionpage) or extend the base `Page` and design your own!

#### Tabs on a Custom Page

A custom page that overrides `content()` keeps the stacked layout it was written for: your `content()`, then the permissions below it, with no tabs. To lay it out in tabs instead, override `pageTabItems()` and `pageTabContent()`:

```tsx
import app from 'flarum/admin/app';
import ExtensionPage, { type ExtensionPageAttrs } from 'flarum/admin/components/ExtensionPage';
import type { TabItem } from 'flarum/common/components/Tabs';
import type ItemList from 'flarum/common/utils/ItemList';
import type Mithril from 'mithril';
import StarMap from './StarMap';

export default class StarPage extends ExtensionPage {
  pageTabItems(): ItemList<TabItem> {
    const items = super.pageTabItems();

    items.add('stars', { id: 'stars', label: app.translator.trans('acme-interstellar.admin.tabs.stars'), icon: 'fas fa-star' }, 100);

    return items;
  }

  pageTabContent(tab: string, vnode: Mithril.VnodeDOM<ExtensionPageAttrs, this>): Mithril.Children {
    if (tab === 'stars') return this.content();

    return super.pageTabContent(tab, vnode);
  }

  content() {
    return <StarMap />;
  }
}
```

`super.pageTabItems()` holds the settings tabs (the ones you registered, or **General**), each only when it has settings in it, followed by **Permissions** with a priority of `-100`. The settings tabs have small positive priorities (`10`, `20`, …), so a priority of `100` puts your own tab first. For those tabs, `super.pageTabContent()` renders the registered settings or the permission grid.

A tab item accepts these properties:

| Property         | Descrizione                                                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | The tab's id, also used in the `?tab=` query parameter.                                                                 |
| `label`          | The tab's label.                                                                                                        |
| `icon`           | Optional: a Font Awesome icon class.                                                                    |
| `badge`          | Optional: a short count or label shown after the tab's label.                                           |
| `indicator`      | Optional: `true` shows a dot after the label, e.g. for unsaved changes. |
| `indicatorLabel` | Optional: accessible text for the dot.                                                                  |
| `disabled`       | Optional: `true` makes the tab unselectable.                                                            |

To render the registered settings of one tab inside a tab of your own, call `this.settingsForm(tabId)`. It renders the settings in their sections, followed by the buttons from `settingsFormControls()`, an `ItemList` holding `submit` (priority 100) and, on extension pages, `reset` (priority 90). Extend it to add buttons of your own.

#### Changing Every Extension Page

Extensions that change `ExtensionPage` for every extension keep working:

- Changes made to `ExtensionPage.prototype.content` with `extend()` or `override()` show in the **General** tab of pages that don't register tabs of their own.
- `sections()` still holds a `content` item and a `permissions` item. Replacing `content` brings back the stacked layout, with the permissions below your replacement. Removing or replacing `permissions` removes the **Permissions** tab.

### Reset Settings Button

`AdminPage` provides a `resetButton()` method that renders a **Reset Settings** button. When clicked, it opens a confirmation modal listing the setting keys that will be deleted from the database, reverting them to their PHP-side defaults (as registered via `Extend\Settings()->default(...)`).

On default extension pages (those that use `Admin.setting()`), the reset button is rendered automatically alongside the save button. On custom pages, you must call `resetButton()` yourself.

The simplest approach is to pass a label as the third argument to `this.setting()` when reading each setting. The reset button will then pick up those labels automatically when called with no arguments:

```js
content() {
  const myValue = this.setting('acme.my_key', '', app.translator.trans('acme.admin.my_key_label'));

  return (
    <Form>
      {/* ... your form fields ... */}
      <div className="Form-group Form-controls">
        {this.submitButton()}
        {this.resetButton()}
      </div>
    </Form>
  );
}
```

If you need more control, you can pass the settings list explicitly:

```js
this.resetButton(
  [
    { key: 'acme.setting_one', label: app.translator.trans('acme.admin.setting_one_label') },
    { key: 'acme.setting_two', label: app.translator.trans('acme.admin.setting_two_label') },
  ],
  app.translator.trans('acme.admin.reset_title', {}, true), // optional modal title
  'acme-extension' // optional extension ID, included in the Reset event payload
)
```

When a reset is confirmed, a `Flarum\Settings\Event\Reset` event is dispatched on the backend with the `$actor`, `$extensionId`, and `$keys` that were deleted. Extensions can listen to this event to perform any necessary cleanup.

### Admin Search

The admin dashboard has a search bar that allows you to quickly find settings and permissions. If you have used the `Admin.setting` and `Admin.permission` extender methods, your settings and permissions will be automatically indexed and searchable. A setting's search result shows the tab and section it is in, and opens the extension page on that tab; a permission's result opens the **Permissions** tab. However, if you have a custom setting, or custom page that structures its content differently, then you must manually add index entries that reference your custom settings.

To do this, you can use the `Admin.generalIndexItems` extender method. This method takes an index type (`'settings'` or `'permissions'`) and a callback that returns an array of index items. Each index item is an object with the following properties:

```ts
export type GeneralIndexItem = {
  /**
   * The unique identifier for this index item.
   */
  id: string;
  /**
   * Optional: The tree path to this item, used for grouping in the search results.
   */
  tree?: string[];
  /**
   * The label to display in the search results.
   */
  label: string;
  /**
   * Optional: The description to display in the search results.
   */
  help?: string;
  /**
   * Optional: The URL to navigate to when this item is selected.
   * The default is to navigate to the extension page.
   */
  link?: string;
  /**
   * Optional: A callback that returns a boolean indicating whether this item should be visible in the search results.
   */
  visible?: () => boolean;
};
```

Here is an example of how to add an index item:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin()
    .generalIndexItems('settings', () => [
      {
        id: 'acme-interstellar',
        label: app.translator.trans('acme-interstellar.admin.acme_interstellar_label', {}, true),
        help: app.translator.trans('acme-interstellar.admin.acme_interstellar_help', {}, true),
      },
    ])
];
```

Settings and permissions registered with `Admin.setting` and `Admin.permission` take an optional `link` as well, for when the setting or permission is shown somewhere other than where search would open by default. `link` is only used by search: it isn't passed on to the setting's field component.

### Adding Settings to Core Pages

The core **Basics**, **Appearance**, **Email** and **Advanced** pages are split into sections too.

The settings on the Basics page are registered under the `core-basics` key. Pass that key to the `Admin` extender to add a setting to one of its sections:

```js
import Extend from 'flarum/common/extenders';
import app from 'flarum/admin/app';

export default [
  new Extend.Admin('core-basics')
    .setting(() => ({
      setting: 'acme-interstellar.home_planet',
      section: 'forum',
      label: app.translator.trans('acme-interstellar.admin.home_planet_label', {}, true),
      type: 'text',
    })),
];
```

| Section id   | Label      |
| ------------ | ---------- |
| `forum`      | Forum      |
| `language`   | Language   |
| `home`       | Home Page  |
| `members`    | Members    |
| `urls`       | Links      |
| `extensions` | Estensioni |

The same works for another extension's page: pass that extension's id to the `Admin` extender and use one of its section ids.

The Appearance, Email and Advanced pages are still built from the same `ItemList`s (`brandingItems()`, `mailSettingItems()`, `sectionItems()` and so on). An item you add to one of them, without anything else, joins the section of the item shown before it, so choose its priority to place it next to the items it belongs with. On the Advanced page, every item of `sectionItems()` is a section of its own: add a `FormSection` to it to add a section.

### Section and Tab Components

The components behind the settings layout can be used on pages of your own:

- **`flarum/admin/components/SettingsSection`** renders a titled section. It takes `label`, and optionally `description`, `icon` and `id`, and shows its children as the section's body. Inside a `Form` with the `AdminPage-settingsForm AdminPage-settingsForm--sectioned` classes, sections get the same spacing as core's, and the save buttons stay in reach at the bottom of the screen.

  ```tsx
  <Form className="AdminPage-settingsForm AdminPage-settingsForm--sectioned">
    <SettingsSection id="acme-launch" icon="fas fa-rocket" label={app.translator.trans('acme-interstellar.admin.sections.launch.label')}>
      {this.buildSettingComponent({ setting: 'acme-interstellar.crew_count', type: 'number', label: app.translator.trans('acme-interstellar.admin.crew_count_label') })}
    </SettingsSection>
    <div className="Form-group Form-controls">{this.submitButton()}</div>
  </Form>
  ```

- **`flarum/admin/components/FormSection`** now renders as a `SettingsSection`, keeping its `FormSection` class. `FormSectionGroup` stacks its sections instead of laying them out side by side as cards.

- **`AdminPage.itemSections(items, sections)`** renders an `ItemList` as sections. Each section lists the keys of the items it holds in an `items` array; an item none of them lists joins the section of the item before it. This is how the Appearance and Email pages build their sections:

  ```tsx
  this.itemSections(this.launchItems(), [
    { id: 'acme-launch', label: app.translator.trans('acme-interstellar.admin.sections.launch.label'), items: ['fuel', 'countdown'] },
    { id: 'acme-crew', label: app.translator.trans('acme-interstellar.admin.sections.crew.label'), items: ['crew-count'] },
  ]).toArray()
  ```

- **`AdminPage.settingsForm()`** renders the settings registered under a key in their sections, with the save buttons. An `AdminPage` subclass returns the key from `settingsRegistryKey()`, as the Basics page does with `core-basics`.

- **`flarum/common/components/Tabs`** is an accessible tab bar, available in both the forum and the admin frontend. It is controlled: you keep track of the active tab and render its content as the children.

  ```tsx
  <Tabs
    tabs={[
      { id: 'flight', label: app.translator.trans('acme-interstellar.admin.tabs.flight') },
      { id: 'crew', label: app.translator.trans('acme-interstellar.admin.tabs.crew'), badge: 3 },
    ]}
    active={this.activeTab}
    onchange={(tab) => (this.activeTab = tab)}
    idPrefix="acme-interstellar"
  >
    {this.activeTab === 'flight' ? <FlightSettings /> : <CrewList />}
  </Tabs>
  ```

  `idPrefix` is used for the element ids of the tabs and their panel, so it must be unique on the page.

## Extension Categories

The admin sidebar groups extensions into collapsible categories. Each category has an icon, a count badge, and can be expanded or collapsed independently. When searching, categories with matching results expand automatically.

### Declaring a Category

Declare your extension's category in `composer.json` under `extra.flarum-extension.category`:

```json
{
  "extra": {
    "flarum-extension": {
      "title": "My Extension",
      "category": "moderation",
      "icon": {
        "name": "fas fa-shield-alt",
        "backgroundColor": "#dc3626",
        "color": "#fff"
      }
    }
  }
}
```

If no category is declared, or the declared category is not recognised, the extension is placed in the **feature** category.

Language packs should declare the **language** category. An extension that still has the deprecated `extra.flarum-locale` key is placed in the **language** category regardless of any declared category. See [Translating Flarum](language-packs.md#declaring-a-language-pack).

### Available Categories

| Key            | Label         |
| -------------- | ------------- |
| `feature`      | Features      |
| `theme`        | Guida rapida  |
| `forum-widget` | Forum Widgets |
| `language`     | Lingue        |

Any other declared category that is not registered falls back to the **feature** category. You can register additional categories yourself — see [Registering a Custom Category](#registering-a-custom-category) below.

### Registering a Custom Category

Third-party extensions can register additional categories by extending `app.extensionCategories` in an admin initializer. The value is the sort priority — higher numbers appear first in the sidebar:

```js
import app from 'flarum/admin/app';

app.initializers.add('acme-interstellar', () => {
  app.extensionCategories['space'] = 45;
});
```

Then declare `"category": "space"` in your `composer.json`, and add a translation key `core.admin.nav.categories.space` (or provide your own translation via your extension's locale files — the sidebar will fall back to the raw key if no translation exists).

## Extension Health Widget

The admin dashboard includes an **Extension Health Widget** that gives forum administrators an at-a-glance view of the health of their installed extensions. It replaces the old categorised extension grid that duplicated the sidebar.

The widget has three sections:

### Abandoned Extensions

Extensions whose Composer package has been marked as abandoned on Packagist will appear here. Flarum reads the `abandoned` field from the extension's payload and surfaces it prominently so administrators know to take action.

- If the package specifies a **replacement** (e.g. `"abandoned": "vendor/new-package"`), the item is shown in **red** with an exclamation circle and the replacement package name.
- If there is **no replacement** (e.g. `"abandoned": true`), the item is shown in **orange** with a warning triangle.

The same warning badge is duplicated on the extension's entry in the admin sidebar so it is visible even when the dashboard widget is not in view.

#### Marking your package as abandoned

This is a Packagist/Composer concept, not a Flarum-specific one. If your extension has been superseded by another package, update your `composer.json`:

```json
{
  "abandoned": "vendor/replacement-package"
}
```

Or if there is no replacement:

```json
{
  "abandoned": true
}
```

Packagist will then mark the package abandoned, and Flarum will surface the warning to administrators.

:::info Abandoned status is determined at install time

Flarum reads the `abandoned` field from `vendor/composer/installed.json`, which is populated by Composer when packages are installed or updated. This means:

- The status reflects what was current when `composer install` or `composer update` was last run.
- If a package is marked abandoned after that point, the warning will not appear until Composer is run again.
- **Private Packagist, Satis, Toran Proxy, and other custom Composer repositories are fully supported** — Composer writes the `abandoned` field from whatever repository served the package, so the data is repository-agnostic.

Flarum also refreshes abandoned-extension data periodically via a scheduled task. The `extensions:sync-abandoned` console command — registered in `flarum.console.scheduled` with a weekly schedule — fetches the [community-maintained abandoned-extensions list](https://raw.githubusercontent.com/flarum/abandoned-extensions/main/abandoned.json), filters it to your installed packages, and stores the result in the `flarum-core.abandoned_extensions_map` setting. When the `flarum-core.notify_admins_on_abandoned` setting is enabled, scheduled runs email admins about newly flagged extensions. You can also trigger it manually:

```bash
php flarum extensions:sync-abandoned
```

The extension manager uses the whole list, not only the installed packages, so that it can flag search results and refuse to install an abandoned extension that has a replacement. That copy is kept under `storage/abandoned-extensions`, where clearing the cache doesn't remove it, and the same task refreshes it.

:::

### Suggested Extensions

If your extension has optional integrations with other packages, you can advertise them via the standard Composer `suggest` field in `composer.json`:

```json
{
  "suggest": {
    "vendor/package-name": "Adds support for XYZ feature"
  }
}
```

Flarum reads the `suggest` map from every **enabled** extension and surfaces any `vendor/package` entries that are not already installed. The widget links directly to the package on Packagist. PHP extension requirements (e.g. `ext-gd`) are ignored.

Only suggestions from **enabled** extensions are shown, so administrators are not overwhelmed by suggestions from extensions they haven't activated.

### Disabled Extensions

All installed-but-disabled extensions are shown as a compact icon grid so administrators can quickly spot extensions they may have forgotten about. Each icon links to the extension's settings page.

## Metadati Composer.json

Extension pages make room for extra info which is pulled from extensions' composer.json.

Per maggiori informationi, guarda [composer.json schema](https://getcomposer.org/doc/04-schema.md).

| Descrizione                                                              | dovein composer.json                                                                    |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| discuss.flarum.org link alla discussione | "forum" all'interno del tag "support"                                                                   |
| Documentazione                                                           | "docs" all'interno del tag "support"                                                                    |
| Supporto (email)                                      | "email" all'interno del tag "support"                                                                   |
| Sito Web                                                                 | "homepage" chiave                                                                                       |
| Donazioni                                                                | chiave "funding" (Nota: verrà utilizzato solo il primo collegamento) |
| Sorgente                                                                 | "source" all'interno del tag "support"                                                                  |
