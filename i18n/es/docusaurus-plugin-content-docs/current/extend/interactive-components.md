# Componentes Interactivos

A menudo, querrá activar componentes interactivos además de cualquier contenido/animación que tenga en una página determinada.
Dependiendo de la naturaleza de su extensión, puede querer definir elementos interactivos personalizados o reutilizar o extender los existentes.

All [components](frontend.md#components) and [utilities](frontend.md#flarum-utils) from Flarum core and bundled extensions are exported, making them available for reuse in other extensions. A full list is available in our [API documentation](https://api.docs.flarum.org/js/2.x/modules/flarum.html).

## Alertas

Alerts are managed by a global instance of [`AlertManagerState`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_states_alertmanagerstate.alertmanagerstate), which is accessible via `app.alerts` on both the `forum` and `admin` frontends. Its public methods are:

- La aplicación `app.alerts.show` añadirá una nueva alerta, y devolverá una clave que puede ser utilizada posteriormente para descartar esa alerta. Tiene 3 sobrecargas:
  - `app.alerts.show(children)`
  - `app.alerts.show(attrs, children)`
  - `app.alerts.show(componentClass, attrs, children)`
- `app.alerts.dismiss(key)` desechará una alerta activa con la clave dada, si es que existe.
- `app.alerts.clear()` descartará todas las alertas.
- `app.alerts.getActiveAlerts()` returns the alerts currently being shown.
- `app.alerts.showLoading()` and `app.alerts.clearLoading()` bracket a slow operation, showing a shared loading alert while it runs. See below.

### Loading Indicator

`showLoading()` and `clearLoading()` are a pair: call the first when a slow operation starts and the second when it finishes, including when it fails.

They are reference counted, so concurrent operations share one indicator rather than stacking up several, and the indicator only appears after a short delay. An operation that finishes quickly never shows one at all, which avoids a flicker on every fast request.

```js
app.alerts.showLoading();

try {
  await doSomethingSlow();
} finally {
  app.alerts.clearLoading();
}
```

Always clear in a `finally`, or an early return leaves the count raised and the indicator stuck on screen for the rest of the page's life.

Normalmente, no necesitará un componente personalizado para las alertas; sin embargo, si lo desea, puede proporcionar uno. Probablemente querrá que herede de `flarum/components/Alert`.

Los siguientes atrs son útiles para tener en cuenta:

- El attr `type` aplicará la clase css `Alert--{type}`. Si la alerta es `success`, la alerta será verde, si es `error`, roja, y si está vacía `type`, amarilla.
- El attr `dismiss` dictará si se mostrará un botón de desestimación.
- El attr `ondismiss` se puede utilizar para proporcionar una llamada de retorno que se ejecutará cuando la alerta sea descartada.
- Los componentes proporcionados en el attr `controls` se mostrarán después de los hijos de la alerta.

## Modales

Modals are managed by a global instance of [`ModalManagerState`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_states_modalmanagerstate.modalmanagerstate), which is accessible via `app.modal` on both the `forum` and `admin` frontends. Its public methods are:

- `app.modal.show(componentClass, attrs, stackModal)` will show a modal using the given component class and attrs. By default, showing a modal while another is open replaces it. Pass `true` as the third argument to stack the new modal on top of the current one instead.
- `app.modal.close()` will close the topmost open modal. With stacked modals, this reveals the one underneath rather than closing everything.
- `app.modal.isModalOpen()` returns whether any modal is currently open.

`show()` is asynchronous, and accepts either a modal component class or a function returning a promise of one. The second form is how a modal is [code split](code-splitting.md) out of your main bundle, with the manager showing a loading state while the chunk arrives:

```js
app.modal.show(() => import('./components/MyCoolModal'), { attr: 'value' });
```

:::caution Showing a modal from a lifecycle method

Calling `app.modal.show()` directly inside `oncreate`, `view` or another lifecycle method does not work reliably, because of how Mithril handles a redraw triggered during a redraw. Defer it by a tick:

```js
setTimeout(() => app.modal.show(MyCoolModal, { attr: 'value' }), 0);
```

:::

A diferencia de las alertas, la mayoría de los modales utilizarán una clase personalizada, heredando `flarum/components/Modal`. Por ejemplo:

```jsx
import Modal from 'flarum/common/components/Modal';

export default class CustomModal extends Modal {
  // All true by default. These control whether the modal can be dismissed via the close button, the Esc key, and clicking the backdrop, respectively.
  static isDismissibleViaCloseButton = true;
  static isDismissibleViaEscKey = true;
  static isDismissibleViaBackdropClick = true;

  className() {
    // Custom CSS classes to apply to the modal
    return 'custom-modal-class';
  }

  title() {
    // Content to show in the modal's title bar
    return <p>Custom Modal</p>;
  }

  content() {
    // Content to show in the modal's body
    return <p>Hello World!</p>;
  }
}
```

Modals with forms inherit `flarum/common/components/FormModal`. This class provides a `onsubmit` method which is called when the submit button is clicked:

```jsx
import FormModal from 'flarum/common/components/FormModal';

export default class CustomFormModal extends FormModal {
  // All true by default. These control whether the modal can be dismissed via the close button, the Esc key, and clicking the backdrop, respectively.
  static isDismissibleViaCloseButton = true;
  static isDismissibleViaEscKey = true;
  static isDismissibleViaBackdropClick = true;

  className() {
    // Custom CSS classes to apply to the modal
    return 'custom-modal-class';
  }

  title() {
    // Content to show in the modal's title bar
    return <p>Custom Modal</p>;
  }

  content() {
    // Content to show in the modal's body
    return <p>Hello World!</p>;
  }

  onsubmit() {
    // If your modal contains a form, you can add form processing logic here.
  }
}
```

Screen readers announce a modal by its title. From Flarum 2.1.1, override `labelElement()` to name it by another element, such as a heading in the modal's content:

```js
labelElement() {
  return this.element.querySelector('.CustomModal-heading');
}
```

The method runs again on every redraw, so the name follows content that changes or loads later. Return `null` if no element names the modal and you set an `aria-label` on the dialog yourself.

More information about methods available to override is available in our [API documentation](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_modal.modal).

:::info [Desarrolladores explicando su flujo de trabajo para el desarrollo de extensiones](https://github.com/flarum/cli)

You can use the CLI to automatically generate a modal:

```bash
$ flarum-cli make frontend modal
```

:::

### Focus

When a modal opens, focus moves into it and stays there until it closes, then goes back to whatever had it before. By default the first focusable element gets it, which is usually the close button. To start somewhere else, mark that element with `data-autofocus`:

```jsx
<Button className="Button" data-autofocus onclick={() => this.hide()}>
  {app.translator.trans('acme.forum.cancel_button')}
</Button>
```

Don't move focus yourself in `oncreate` or `onready`: focus would then go back to that element when the modal closes, rather than to what opened it.

### Confirmation dialogs

To ask the user to confirm an action, use `app.confirm()` rather than the browser's `confirm()`. It shows a themed dialog and returns a promise that resolves with the answer:

```js
const confirmed = await app.confirm({
  title: app.translator.trans('acme.forum.delete_confirmation_title'), // Delete this item?
  message: app.translator.trans('acme.forum.delete_confirmation'), // This action cannot be undone.
  confirmText: app.translator.trans('acme.forum.delete_button'),
  danger: true,
});

if (!confirmed) return;
```

Ask a short question in `title` and say what will happen in `message`. When there is nothing to explain, leave out `title` and ask the question in `message`, for example "Delete this post?".

It takes these options:

| Option        | Descripción                                                                                                                                                                                         |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `message`     | What will happen if the user confirms, or the question itself when there is no `title`. Required.                                                                   |
| `title`       | The question, kept short. Without one, the dialog shows only the message.                                                                                           |
| `details`     | Anything to show under the message, such as a list of what will change.                                                                                                             |
| `confirmText` | The confirm button's label. Use just the verb ("Delete", "Revoke"), not "OK" or the whole question again. Defaults to "Confirm". |
| `cancelText`  | The cancel button's label. Defaults to "Cancel".                                                                                                                    |
| `danger`      | Styles the confirm button as destructive.                                                                                                                                           |

All of them accept Mithril children, so pass a translation directly, without `extractText()`.

A few things to know:

- The promise resolves `true` only when the user presses the confirm button. Cancel, Escape, a click on the backdrop, the close button, or anything else that closes the dialog (such as a page change) resolves `false`.
- It opens on top of any modal that is already open, so you can confirm from inside your own modal. It resolves only once it has closed, so your modal can call `this.hide()` straight after.
- Cancel has the first focus, so pressing Enter doesn't confirm by accident.
- On phones, it shows as a sheet at the bottom of the screen, with the confirm button above Cancel.
- Its component, `flarum/common/components/ConfirmModal`, is [code split](code-splitting.md). Use `app.confirm()` rather than showing the component yourself.

## Composer

Como Flarum es un foro, necesitamos herramientas para que los usuarios puedan crear y editar mensajes y discusiones. Flarum logra esto a través del componente compositor flotante.

The composer is managed by a global instance of [`ComposerState`](https://api.docs.flarum.org/js/2.x/classes/flarum.forum_states_composerstate.composerstate), which is accessible via `app.composer` on the `forum` frontend. Sus métodos públicos más importantes son:

- `app.composer.load(componentClass, attrs)` cargará un nuevo tipo de compositor. Si un compositor ya está activo, será reemplazado.
- `app.composer.show()` mostrará el compositor si está actualmente oculto.
- `app.composer.close()` will close and reset the composer, after confirming with the user if they would lose what they wrote. It returns a promise that resolves once the user has answered. When there is nothing to lose, the composer is closed by the time `close()` returns.
- `app.composer.hide()` cerrará y reiniciará el compositor sin confirmar con el usuario.
- `app.composer.bodyMatches(componentClass, attrs)` comprobará si el compositor actualmente activo es de un tipo determinado, y si sus atts coinciden con los attrs proporcionados opcionalmente.

The full list of public methods is documented in the API docs linked above.

A composer body says when closing it would lose something with `app.composer.preventClosingWhen(callback, message)`. When `callback()` returns `true`, `close()` and `load()` ask with [`app.confirm()`](#confirmation-dialogs), showing `message`, before going ahead. `ComposerBody` does this for you through its `confirmExit` attribute. To ask yourself, for example before leaving a page, call `app.composer.confirmExit()`: it resolves `true` if the composer may close, asking first only when there is something to lose.

Extensions can change when and how the composer asks by extending these `ComposerState` methods (for example with `override()` from `flarum/common/extend`):

- `hasUnsavedChanges()`: whether closing would lose the user's content. By default, what the `preventClosingWhen()` callback returns. An extension that keeps the content elsewhere, such as in a saved draft, can return only what is still unsaved. `ComposerBody` also asks it before the browser leaves the page.
- `needsExitConfirmation()`: whether to ask at all. By default, when the composer is visible and `hasUnsavedChanges()` is true. `close()`, `load()` and `confirmExit()` all check it.
- `exitConfirmationMessage()`: what the dialog says. By default, the `preventClosingWhen()` message.
- `confirmExit()`: asks the user and resolves whether the composer may close. Override it to ask something different or extra.

`app.composer.isConfirmingExit()` is `true` while the dialog `confirmExit()` opened is waiting for an answer. Unlike the browser's `confirm()`, `app.confirm()` doesn't pause timers, so work running on a timer, such as autosaving, can check it to wait until the user has answered.

Debido a que el compositor puede ser utilizado para varias acciones diferentes (iniciar una discusión, editar un mensaje, responder a una discusión, etc.), sus campos pueden variar dependiendo del uso.
Esto se hace dividiendo el código para cada uso en una subclase de `flarum/components/ComposerBody`. Esta clase de componente debe ser proporcionada cuando se carga un compositor.

### Editor del Composer

The actual editor is yet another component, [`flarum/common/components/TextEditor`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_texteditor.texteditor).
Its state can be programatically accessed via an "editor driver", which implements [`EditorDriverInterface`](https://github.com/flarum/framework/blob/main/framework/core/js/src/common/utils/EditorDriverInterface.ts).
Está disponible globalmente para el compositor actual a través de `app.composer.editor`. Tiene una variedad de [métodos públicos](https://api.docs.flarum.org/js/master/class/src/common/utils/supertextarea.js~supertextarea) que permiten a las extensiones insertar y modificar mediante programación el contenido actual, las selecciones y la posición del cursor del editor de texto del compositor activo.
