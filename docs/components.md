## Front-end Components

The project uses Vue (registered in `resources/js/app.js`). Components are mounted under a Vue app bound to `#app`.

### `<example-component>`

Source: `resources/js/components/ExampleComponent.vue`

Public API
- Props: None
- Events: None
- Slots: None

Lifecycle
- `mounted()`: Logs `Component mounted.` to the console.

Registration
- The component is globally registered in `resources/js/app.js` as `example-component`.

Usage example (Blade)

1) Ensure your layout includes an element with id `app` and the compiled JS assets.
2) Place the component tag inside the `#app` container.

```html
<div id="app">
    <example-component></example-component>
</div>
<script src="{{ mix('js/app.js') }}" defer></script>
```

Development notes
- If you add new components under `resources/js/components`, register them in `resources/js/app.js` via `Vue.component('my-component', require('./components/MyComponent.vue').default)` or enable the auto-registration block.

