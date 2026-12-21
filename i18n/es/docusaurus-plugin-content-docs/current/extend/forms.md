# Formularios y peticiones

En este artículo, repasaremos algunas herramientas de frontend que tenemos a nuestra disposición para construir y gestionar formularios, así como la forma de enviar peticiones HTTP a través de Flarum.

## Componentes de los formularios

Como en cualquier sitio interactivo, es probable que quiera incluir formularios en algunas páginas y modales.
Flarum proporciona algunos componentes para facilitar la construcción (¡y el estilo!) de estos formularios.
Por favor, consulte la documentación de la API vinculada para cada uno de ellos para obtener más información sobre sus atributos aceptados.

- The [`flarum/common/components/FieldSet` component](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_fieldset.fieldset) wraps its children in a HTML fieldset tag, with a legend.
- The [`flarum/common/components/Select` component](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_select.select) is a stylized select input.
- The [`flarum/common/components/Switch`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_switch.switch) and [`flarum/common/components/Checkbox` components](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_checkbox.checkbox) are stylized checkbox input components. Su attr `loading` puede establecerse en `true` para mostrar un indicador de carga.
- The `flarum/common/components/IconInput` component (from Flarum 2.1) is a field for a Font Awesome icon class that opens an icon picker. Use it as you would an `<input>`, with `value` and `onchange`, or with `bidi`. `FormGroup` renders it for `type: 'icon'`. See [Icon picker](#icon-picker).
- The [`flarum/common/components/Button` component](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_button.button) is a stylized button, and is used frequently throughout Flarum.

Normalmente querrás asignar la lógica para reaccionar a los cambios de entrada a través de los attrs `on*` de Mithril, no de los listeners externos (como es común con jQuery o JS simple). Por ejemplo:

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

¡No olvides utilizar [traducciones](translate.md)!

## Streams, bidi, y withAttr

Flarum provides [Mithril's Stream](https://mithril.js.org/stream.html) as `flarum/common/utils/Stream`.
Esta es una estructura de datos reactiva muy poderosa, pero es más comúnmente usada en Flarum como una envoltura para datos de formularios.
Su uso básico es:

```js
import Stream from 'flarum/utils/Stream';


const value = Stream("hello!");
value() === "hello!"; // verdadero
value("world!");
value() === "world!"; // verdadero
```

En los formularios de Flarum, los flujos se utilizan frecuentemente junto con el attr bidi.
Bidi significa unión bidireccional, y es un patrón común en los frameworks de frontend. En los formularios de Flarum, los flujos se utilizan frecuentemente junto con el attr bidi.
Esto abstrae el procesamiento de la entrada en Mithril. Por ejemplo:

```jsx
import Stream from 'flarum/utils/Stream';

const value = Stream();

// Sin bidi
<input type="text" value={value()} oninput={e => value(e.target.value)}></input>

// Con bidi
<input type="text" bidi={value}></input>
```

También puedes utilizar la utilidad `flarum/utils/withAttr` para simplificar el procesamiento de formularios. `withAttr` llama a un callable, proporcionando como argumento algún attr del elemento DOM ligado al componente en cuestión:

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

## Haciendo peticiones

En nuestra documentación de [modelos y datos](data.md), aprendiste a trabajar con modelos, y a guardar la creación, los cambios y la eliminación de modelos en la base de datos a través de la utilidad Store, que no es más que una envoltura del sistema de peticiones de Flarum, que a su vez no es más que una envoltura del sistema de peticiones de [Mithril](https://mithril.js.org/request.html).

El sistema de peticiones de Flarum está disponible globalmente a través de `app.request(options)`, y tiene las siguientes diferencias con respecto a `m.request(options)` de Mithril:

- Adjuntará automáticamente las cabeceras `X-CSRF-Token`.
- Convertirá las peticiones `PATCH` y `DELETE` en peticiones `POST`, y adjuntará una cabecera `X-HTTP-Method-Override`.
- Si la petición da error, mostrará una alerta que, si está en modo de depuración, puede ser pulsada para mostrar un modal de error completo.
- Puede proporcionar la opción `background: false`, que ejecutará la petición de forma sincronizada. Sin embargo, esto no debería hacerse casi nunca.

Por lo demás, la API para utilizar `app.request` es la misma que la de `m.request`.
