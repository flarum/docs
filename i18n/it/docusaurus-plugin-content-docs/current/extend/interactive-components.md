# Componenti interattivi

Spesso, hai necessità di attivare componenti interattivi oltre a qualsiasi contenuto/animazione che hai su una determinata pagina.
A seconda della natura della tua estensione, potresti voler definire elementi interattivi personalizzati o riutilizzare o estendere quelli esistenti.

All [components](frontend.md#components) and [utilities](frontend.md#flarum-utils) from Flarum core and bundled extensions are exported, making them available for reuse in other extensions. A full list is available in our [API documentation](https://api.docs.flarum.org/js/2.x/modules/flarum.html).

## Avvisi

Alerts are managed by a global instance of [`AlertManagerState`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_states_alertmanagerstate.alertmanagerstate), which is accessible via `app.alerts` on both the `forum` and `admin` frontends. Its public methods are:

- `app.alerts.show` aggiungerà un nuovo avviso e restituirà una chiave che può essere utilizzata in seguito per ignorarlo. Ha 3 sovraccarichi:
  - `app.alerts.show(children)`
  - `app.alerts.show(attrs, children)`
  - `app.alerts.show(componentClass, attrs, children)`
- `app.alerts.dismiss(key)`ignorerà un avviso attivo con la chiave data, se presente.
- `app.alerts.clear()` ignorerà tutti gli avvisi.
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

In genere, non avrai bisogno di un componente personalizzato per gli avvisi; tuttavia, se lo desideri, puoi impostarne uno. Probabilmente vorrai che erediti `flarum/components/Alert`.

I seguenti attributi sono utili da tenere a mente:

- L'attributo `type` applicherà la classe css `Alert--{type}`. `success` produrrà un avviso verde, `error` un avviso rosso, ed uno vuoto `type` ne produrrà uno giallo.
- L'attributo `dismissible` determinerà se verrà visualizzato un pulsante di chiusura.
- L'attributo `ondismiss` attr può essere utilizzato per fornire un callback che verrà eseguito quando l'avviso viene ignorato.
- I componenti forniti nell'attributo `controls` verranno mostrati dopo l'avviso.

## Modali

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

Al contrario degli avvisi, la maggior parte delle modali utilizzerà una classe personalizzata, che eredita `flarum/components/Modal`. Per esempio:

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

:::info [Sviluppatori che spiegano il loro flusso di lavoro per lo sviluppo di estensioni](https://github.com/flarum/cli)

È possibile utilizzare la CLI per generare automaticamente un modale:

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

| Option        | Descrizione                                                                                                                                                                                         |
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

Poiché Flarum è un forum, abbiamo bisogno di strumenti per consentire agli utenti di creare e modificare post e discussioni. Flarum realizza questo attraverso il componente composer.

The composer is managed by a global instance of [`ComposerState`](https://api.docs.flarum.org/js/2.x/classes/flarum.forum_states_composerstate.composerstate), which is accessible via `app.composer` on the `forum` frontend. I suoi metodi pubblici più importanti sono:

- `app.composer.load(componentClass, attrs)` caricherà un nuovo tipo di compositore. Se un compositore è già attivo, verrà sostituito.
- `app.composer.show()` mostrerà il compositore se è attualmente nascosto.
- `app.composer.close()` will close and reset the composer, after confirming with the user if they would lose what they wrote. It returns a promise that resolves once the user has answered. When there is nothing to lose, the composer is closed by the time `close()` returns.
- `app.composer.hide()` chiuderà e ripristinerà il compositore senza confermare con l'utente.
- `app.composer.bodyMatches(componentClass, attrs)` controllerà se il compositore attualmente attivo è di un certo tipo, e se i suoi attributi corrispondono agli attributi forniti opzionalmente.

L'elenco completo dei metodi pubblici è documentato nei documenti API in alto.

A composer body says when closing it would lose something with `app.composer.preventClosingWhen(callback, message)`. When `callback()` returns `true`, `close()` and `load()` ask with [`app.confirm()`](#confirmation-dialogs), showing `message`, before going ahead. `ComposerBody` does this for you through its `confirmExit` attribute. To ask yourself, for example before leaving a page, call `app.composer.confirmExit()`: it resolves `true` if the composer may close, asking first only when there is something to lose.

Extensions can change when and how the composer asks by extending these `ComposerState` methods (for example with `override()` from `flarum/common/extend`):

- `hasUnsavedChanges()`: whether closing would lose the user's content. By default, what the `preventClosingWhen()` callback returns. An extension that keeps the content elsewhere, such as in a saved draft, can return only what is still unsaved. `ComposerBody` also asks it before the browser leaves the page.
- `needsExitConfirmation()`: whether to ask at all. By default, when the composer is visible and `hasUnsavedChanges()` is true. `close()`, `load()` and `confirmExit()` all check it.
- `exitConfirmationMessage()`: what the dialog says. By default, the `preventClosingWhen()` message.
- `confirmExit()`: asks the user and resolves whether the composer may close. Override it to ask something different or extra.

`app.composer.isConfirmingExit()` is `true` while the dialog `confirmExit()` opened is waiting for an answer. Unlike the browser's `confirm()`, `app.confirm()` doesn't pause timers, so work running on a timer, such as autosaving, can check it to wait until the user has answered.

Poiché il compositore può essere utilizzato per varie azioni (avviare una discussione, modificare un post, rispondere a una discussione, ecc.), I suoi campi possono variare a seconda dell'utilizzo.
Questo viene fatto suddividendo il codice per ogni utilizzo in una sottoclasse di `flarum/components/ComposerBody`. Questa classe di componenti deve essere fornita durante il caricamento di un compositore.

### Composer Editor

The actual editor is yet another component, [`flarum/common/components/TextEditor`](https://api.docs.flarum.org/js/2.x/classes/flarum.common_components_texteditor.texteditor).
Its state can be programatically accessed via an "editor driver", which implements [`EditorDriverInterface`](https://github.com/flarum/framework/blob/main/framework/core/js/src/common/utils/EditorDriverInterface.ts).
Questo è accessibile tramite `app.composer.editor`. Ha una varietà di [metodi pubblici](https://api.docs.flarum.org/js/master/class/src/common/utils/supertextarea.js~supertextarea) che consentono alle estensioni di inserire e modificare programmaticamente i contenuti, le selezioni e la posizione del cursore correnti dell'editor di testo del compositore attivo.
