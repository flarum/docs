# Moduli e richieste

In questo articolo, esamineremo alcuni strumenti di frontend che sono a nostra disposizione per la creazione e la gestione di moduli, nonché come inviare richieste HTTP tramite Flarum.

## Componenti Form

Come con qualsiasi sito interattivo, probabilmente vorrai includere moduli in alcune pagine.
Flarum fornisce alcuni componenti per rendere più facile la costruzione (e lo styling!) these forms easier.
Si prega di consultare la documentazione API collegata per per saperne di più sugli attributi accettati.

- The [`flarum/common/components/FieldSet` component](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_fieldset.fieldset) wraps its children in a HTML fieldset tag, with a legend.
- The [`flarum/common/components/Select` component](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_select.select) is a stylized select input.
- The [`flarum/common/components/Switch`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_switch.switch) and [`flarum/common/components/Checkbox` components](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_checkbox.checkbox) are stylized checkbox input components. Il loro attributo `loading` può essere impostato su `true` per mostrare un indicatore di caricamento.
- The `flarum/common/components/IconInput` component (from Flarum 2.1) is a field for a Font Awesome icon class that opens an icon picker. Use it as you would an `<input>`, with `value` and `onchange`, or with `bidi`. `FormGroup` renders it for `type: 'icon'`. See [Icon picker](#icon-picker).
- The [`flarum/common/components/Button` component](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_button.button) is a stylized button, and is used frequently throughout Flarum.

In genere vorrai assegnare la logica per reagire ai cambiamenti di input tramite Mithril e l'attributo `on*`, non listener esterni (come è comune con jQuery o semplice JS). Per esempio:

```jsx
import Component from 'flarum/common/Component';
import Form from 'flarum/common/components/Form';
import FieldSet from 'flarum/common/components/FieldSet';
import Button from 'flarum/common/components/Button';
import Switch from 'flarum/common/components/Switch';

class FormComponent extends Component {
  oninit(vnode) {
    this.textInput = "";
    this.booleanInput = false;
  }

  view() {
    return (
      <form onsubmit={this.onsubmit.bind(this)}>
        <Form>
          <FieldSet label={app.translator.trans('fake-extension.form.fieldset_label')}>
            <input className="FormControl" value={this.textInput} oninput={e => this.textInput = e.target.value}>
            </input>
            <Switch state={this.booleanInput} onchange={val => this.booleanInput = val}>
            </Switch>
          </FieldSet>
          <Button type="submit">{app.translator.trans('core.admin.basics.submit_button')}</Button>
        </Form>
      </form>
    )
  }

  onsubmit() {
    // Some form handling logic here
  }
}
```

Don't forget to use [translations](translate.md)!

## Streams, bidi, e withAttr

Flarum provides [Mithril's Stream](https://mithril.js.org/stream.html) as `flarum/common/utils/Stream`.
Questa è una struttura di dati molto potente, ma è più comunemente usata in Flarum come wrapper per i dati dei moduli form.
Il suo utilizzo di base è:

```js
import Stream from 'flarum/utils/Stream';


const value = Stream("hello!");
value() === "hello!"; // true
value("world!");
value() === "world!"; // true
```

Nei form di Flarum, i flussi sono spesso usati insieme all'attributo bidi.
Bidi sta per associazione bidirezionale ed è un modello comune nei framework di frontend. Nei form di Flarum, i flussi sono spesso usati insieme all'attributo bidi.
Questo astrae l'elaborazione degli input in Mithril. Per esempio:

```jsx
import Stream from 'flarum/utils/Stream';

const value = Stream();

// Without bidi
<input type="text" value={value()} oninput={e => value(e.target.value)}></input>

// With bidi
<input type="text" bidi={value}></input>
```

You can also use the `flarum/utils/withAttr` util for simplified form processing. `withAttr` chiama un callable, fornendo come argomento qualche attr dell'elemento DOM legato al componente in questione:

```jsx
import Stream from 'flarum/utils/Stream';
import withAttr from 'flarum/utils/withAttr';

const value = Stream();

// With a stream
<input type="text" value={value()} oninput={withAttr('value', value)}></input>

// With any callable
<input type="text" value={value()} oninput={withAttr('value', (currValue) => {
  // Some custom logic here
})}></input>
```

## `FormGroup` component

The `FormGroup` component provides the same flexibility you get when [registering admin settings](http://localhost:3000/extend/admin#registering-settings). It allows you to pass an input type, with other information such as the label and help text, then uses the appropriate component to render the input.

```jsx
import Component from 'flarum/common/Component';
import FormGroup from 'flarum/common/components/FormGroup';
import Stream from 'flarum/common/utils/Stream';

export default class MyComponent extends Component {
  oninit(vnode) {
    this.value = Stream(false);
  }

  view() {
    return (
      <div>
        <FormGroup
          key="acme.checkbox"
          stream={this.value}
          label={app.translator.trans('acme.forum.my_component.my_value')}
          type="bool"
          help={app.translator.trans('acme.forum.my_component.my_value')}
          className="Setting-item"
        />
      </div>
    );
  }
}
```

## Icon picker

From Flarum 2.1, `IconInput` gives your forms the same icon field as core's group and tag settings: it shows the chosen Font Awesome class and opens a picker listing every icon and style the forum can draw. A class the picker doesn't list can still be typed, so store the full class string. In admin settings, use [`type: 'icon'`](admin.md#available-setting-types) instead.

Bind it to a `Stream` with `bidi`, as you would an `<input>`:

```jsx
import app from 'flarum/forum/app';
import Component from 'flarum/common/Component';
import IconInput from 'flarum/common/components/IconInput';
import Stream from 'flarum/common/utils/Stream';

export default class LaunchpadIconField extends Component {
  oninit(vnode) {
    super.oninit(vnode);

    this.icon = Stream(this.attrs.launchpad.icon() || '');
  }

  view() {
    return (
      <div className="Form-group">
        <label for="acme-launchpad-icon">{app.translator.trans('acme-interstellar.forum.launchpad.icon_label')}</label>
        <IconInput id="acme-launchpad-icon" bidi={this.icon} placeholder="fas fa-rocket" />
      </div>
    );
  }
}
```

To use the picker on its own, without the field, import `IconPicker` when it's needed. It's a [split module](code-splitting.md#importing-split-modules-from-core-or-other-extensions), so it's only downloaded the first time:

```jsx
import Component from 'flarum/common/Component';
import Button from 'flarum/common/components/Button';

export default class MissionPatch extends Component {
  oninit(vnode) {
    super.oninit(vnode);

    this.icon = 'fas fa-rocket';
    this.IconPicker = null;
  }

  view() {
    const IconPicker = this.IconPicker;

    return (
      <div className="MissionPatch">
        <Button className="Button" icon={this.icon} onclick={() => this.openPicker()}>
          {this.icon}
        </Button>

        {IconPicker && (
          <IconPicker
            value={this.icon}
            // Called with the full class picked, such as `fasl fa-rocket`, or an empty string when the icon is removed.
            onpick={(icon) => {
              this.icon = icon;
              this.IconPicker = null;
            }}
            // Called on Escape or a click outside the picker, which happens outside Mithril's event handling.
            onclose={() => {
              this.IconPicker = null;
              m.redraw();
            }}
          />
        )}
      </div>
    );
  }

  async openPicker() {
    const { default: IconPicker } = await import('flarum/common/components/IconPicker');

    this.IconPicker = IconPicker;
    m.redraw();
  }
}
```

## Effettuare richieste

Nella nostra [documentazione di modelli e dati](data.md), hai imparato come lavorare con i modelli e salvare la creazione del modello, le modifiche e l'eliminazione nel database tramite l'utilità Store, che è solo un wrapper attorno al sistema di richiesta di Flarum, che a sua volta è un altro wrapper [Sistema di richieste Mithril](https://mithril.js.org/request.html).

Il sistema di richiesta di Flarum è disponibile a livello globale tramite `app.request(options)`, e presenta le seguenti differenze rispetto a Mithril `m.request(options)`:

- Si legherà automaticamente all'header `X-CSRF-Token`.
- Convertirà richieste `PATCH` e `DELETE` in richieste `POST`, e si legherà all'heder `X-HTTP-Method-Override`.
- In caso di errore della richiesta, verrà visualizzato un avviso che, se in modalità debug, può essere cliccato per mostrare un modale di errore completo.
- Puoi fornire anche l'opzione `background: false`, che eseguirà la richiesta in modo sincrono. Tuttavia, questo non dovrebbe quasi mai essere fatto.

Altrimenti, l'API per l'utilizzo `app.request` è la medesima di `m.request`.
